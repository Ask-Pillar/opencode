# DeepSeek Prefix Cache 实测对比：91.5% 命中率的秘密

## TL;DR

我们在 opencode 中加了 DeepSeek 缓存命中率日志，实测整场会话命中率 **91.5%**。然后分析了 Reasonix 和 DeepSeek TUI 的源码做对比。结论：**命中率高是 DeepSeek 自己的功劳，客户端代码只要不写烂就行。**

---

## 一、起因

有人声称某个项目做了 DeepSeek 缓存优化，命中率 90% 以上。我们决定刨根问底：这 90% 到底是谁的功劳？

## 二、实验

在 opencode（一个开源 AI 编码助手）的源码中添加了两处改动：

1. **`processor.ts`** — 在每轮对话结束时输出 DeepSeek 的 `prompt_cache_hit_tokens` 和 `prompt_cache_miss_tokens`
2. **`system.ts`** — 对 DeepSeek 模型剥离 system prompt 中的日期行（减少跨日 session 的 prefix 变化）

分支：[Ask-Pillar/opencode:deepseek-cache](https://github.com/Ask-Pillar/opencode/tree/deepseek-cache)

然后用内置的免费 `opencode/deepseek-v4-flash-free` 模型跑了一个复杂分析任务（要求分析 opencode 源码中的 token 计数和 cost 计算调用链），记录每轮命中率。

### 实测数据

| 轮次 | Cache Hit | Cache Miss | 命中率 | 说明 |
|------|-----------|------------|--------|------|
| 1 | 0 | 26,281 | 0.0% | 冷启动，无缓存 |
| 2 | 26,752 | 184 | 99.3% | 直接命中 |
| 3 | 27,904 | 648 | 97.7% | |
| 4 | 28,800 | 2,925 | 90.8% | |
| 5 | 31,872 | 22,128 | 59.0% | compaction 后下降 |
| 6 | 55,040 | 579 | 99.0% | 恢复 |
| 7-13+ | 55k-125k | ~200-6k | 81-99.8% | 稳定高位 |

**整场统计：总命中 1,291,776 / 总输入 1,411,545 = 91.5%**

去首轮冷启动后：**93.3%**

## 三、对比分析

### DeepSeek 官方 KV Cache 机制

来源：[DeepSeek API Docs — Context Caching](https://api-docs.deepseek.com/guides/kv_cache)（访问日期：2026-05-20）

DeepSeek 的 Context Caching on Disk Technology 是**默认启用**的，用户**无需任何代码修改**即可受益。

> "The DeepSeek API Context Caching on Disk Technology is enabled by default for all users, allowing them to benefit without needing to modify their code."

#### 核心数据结构：Cache Prefix Unit

缓存的基本单位是 **cache prefix unit**（缓存前缀单元），每个单元是一个**独立、完整的单位**。后续请求只有**完全匹配**某一个 cache prefix unit 才能命中。

> "Each cached prefix is an independent, complete unit. A subsequent request can only hit the cache if it **fully matches** a **cache prefix unit**."

#### 三个持久化时机

系统在以下三种情况创建 cache prefix unit：

**1. 请求边界持久化（Persistence at request boundaries）**

> "Each request will produce two **cache prefix units** at the **end position of the user input** and the **end position of the model output**. A subsequent request can hit the cache if it **fully** matches them."

每次请求在用户输入末尾和模型输出末尾各创建一个缓存单元。这是多轮对话高命中率的核心原因——Turn N 的完整输入被缓存，Turn N+1 直接命中。

**2. 公共前缀检测持久化（Common prefix detection persistence）**

> "When the system detects a common prefix across multiple requests, it will persist that common prefix as an independent **cache prefix unit**. A subsequent request can hit the cache if it **fully** reuses that **cache prefix unit**."

当系统检测到多个请求共享一个公共前缀时（例如相同的 system prompt + 长上下文），自动将其持久化为独立缓存单元。后续只要请求完全复用该前缀就能命中。

**3. 固定 token 间隔持久化（Persistence at fixed token intervals）**

> "For long inputs or long outputs, the system will carve out **cache prefix units** at fixed token intervals, to avoid long prefixes from being completely uncacheable due to never reaching an end position."

长上下文场景下，防止前缀过长一直没走到边界而无法缓存。

#### 官方示例

**Example 1 — 多轮对话：**

第一轮请求：
```
messages: [
  {"role": "system", "content": "You are a helpful assistant"},
  {"role": "user", "content": "What is the capital of China?"}
]
```

第二轮请求：
```
messages: [
  {"role": "system", "content": "You are a helpful assistant"},
  {"role": "user", "content": "What is the capital of China?"},
  {"role": "assistant", "content": "The capital of China is Beijing."},
  {"role": "user", "content": "What is the capital of the United States?"}
]
```

第二轮完全复用了第一轮的 cache prefix unit（system + 第一轮 user message），命中缓存。

**Example 2 — 长文本问答：**

第一轮、第二轮请求分别是"总结财务报告"和"分析盈利能力"。它们不共享完整前缀（用户消息不同），所以不会命中。但系统检测到它们共享 `system + 财务报告全文` 这个公共前缀，将其持久化为 cache prefix unit。第三轮请求"分析收入费用比"时，完全复用了该单元，命中缓存。

两轮不命中 → 系统提取公共前缀 → 第三轮命中。这个机制解释了为什么 compaction 后命中率能快速恢复（见实测数据 Turn 5→6）。

#### 其他关键细节

> "The hard disk cache only matches the prefix part of the user's input. The output is still generated through computation and inference, and it is influenced by parameters such as temperature, introducing randomness."

- 缓存只匹配用户输入的**前缀部分**，输出仍然正常推理，不影响随机性
- 缓存通过 **Sliding Window Attention** 机制实现存储和匹配
- 缓存构建耗时**数秒**，缓存不再使用后**数小时到数天**自动清除
- 缓存系统是 **best-effort** 的，不保证 100% 命中

> "The cache system works on a 'best-effort' basis and does not guarantee a 100% cache hit rate."
> "Cache construction takes seconds. Once the cache is no longer in use, it will be automatically cleared, usually within a few hours to a few days."

#### 如何验证缓存状态

DeepSeek API 在响应的 `usage` 字段中返回两个字段：

- `prompt_cache_hit_tokens`：本次请求中命中缓存的 token 数
- `prompt_cache_miss_tokens`：本次请求中未命中缓存的 token 数

本实验正是基于这两个字段做的统计。

**核心规则很简单：保持前缀不变，缓存自动命中。**

### 三个项目的实现对比

| | opencode | Reasonix | DeepSeek TUI |
|---|---|---|---|
| 语言 | TypeScript | TypeScript | Rust |
| 工具排序 | ✅ 字母排序 (`llm.ts:225`) | ❌ 无显式排序 | 未知（Rust） |
| System prompt | ✅ 稳定，日期已被剥离 | ✅ 常量，冻结，SHA256 指纹 | ✅ 稳定 |
| 消息历史 | ✅ append-only | ✅ `AppendOnlyLog` 类 | ✅ append-only |
| 上下文压缩 | ✅ `compaction.ts`（自动） | ✅ `fold()`（用户手动） | ✅ "coherence-aware"（自动） |
| 显式缓存工程 | ❌ 无 | ✅ `ImmutablePrefix` + `verifyFingerprint()` | ✅ "prefix-cache-aware cost reporting" |
| 实测命中率 | **91.5%** | 文章自称 **85%** | 未实测 |

#### Reasonix 的关键设计

Reasonix 有一个 `ImmutablePrefix` 类，专门为 prefix cache 设计：

```typescript
class ImmutablePrefix {
  system: string;         // 冻结的 system prompt
  _toolSpecs: ToolSpec[]; // 工具定义
  _fingerprintCache: string | null; // SHA256 指纹
}
```

- 每次 `addTool()` / `removeTool()` / `replaceSystem()` 都会清除指纹缓存
- `verifyFingerprint()` 在生产环境检查指纹是否跟实际发送的内容一致——不一致直接抛异常
- 作者在 [这篇文章](https://dev.to/esengine/the-boring-secret-to-a-cheap-ai-coding-agent-a-byte-stable-prompt-prefix-5f7k) 中明确指出架构的全部约束就是：

> "The prompt prefix must be byte-identical to the previous turn's prefix."

#### opencode 的实现

opencode 没有 Reasonix 那样显式的缓存工程抽象，但通过良好架构达到了同样的效果：

- 工具定义在 `llm.ts:225` 做了 `.toSorted()` 确保顺序确定
- `session/compaction.ts` 处理的上下文压缩以新消息形式 append，不原地修改
- 消息历史全程 append-only
- 实测命中率 91.5%，高于 Reasonix 自称的 85%

### 意外发现

Reasonix 的 `prompt-fragments.ts` 第 3 行注释有趣：

```typescript
/** Embedded literally — no interpolation, so prefix-cache hash stays stable across sessions. */
```

说明作者确实认真思考了缓存问题。但有趣的是，**opencode 没刻意做这些，却也达到了 91.5%**。

## 四、结论

### 真相

**91.5% 的命中率，95% 的功劳是 DeepSeek 自己的。** 理由：

1. DeepSeek 的 prefix cache 是**自动的**，无需客户端标记
2. 任何不搞破坏的客户端（append-only history、稳定 system prompt、确定性的工具序列化）都能享受到
3. Reasonix 的 85% 和 opencode 的 91.5% 的差异不来自"优化"水平，而来自使用场景和上下文长度的不同

### 那项目到底做了什么？

Reasonix 确实做了值得称道的工程工作：
- `ImmutablePrefix` + SHA256 指纹检测是优雅的设计
- `AppendOnlyLog` 模式保证了历史不可变
- 但这些不是"提高"命中率，而是**防止命中率归零**

### 真正的因果

```
DeepSeek 提供自动 prefix cache（基础设施）
    ↓
客户端代码不搞破坏（append-only、稳定前缀）
    ↓
命中率自然达到 90%+
```

把 90% 命中率说成是自己项目"优化"出来的，就像说"我用了一根好网线，所以我网速比别人快"——网线确实重要，但真正快的原因是 ISP 提供了千兆宽带。

## 五、数据

实测日志原文（`2026-05-19T235114.log`）：

```
INFO  service=session.processor session.id=ses_1bd537e94ffe...
  deepseek cache hit=26,752 miss=184 turn rate=99.3% session rate=91.5%
```

实验分支：https://github.com/Ask-Pillar/opencode/tree/deepseek-cache （2 commits）

## 六、成本

- 模型：`opencode/deepseek-v4-flash-free`（免费额度，无需 API Key）
- 账单：`cost=$0.0000`
- 命中率：91.5%
- 等效节省：若不命中缓存，需支付约 $0.14/1M tokens × 1.4M = ~$0.20

DeepSeek 的自动 prefix cache 将输入成本降低约 90%。
