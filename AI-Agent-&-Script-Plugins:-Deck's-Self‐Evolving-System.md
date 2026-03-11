# AI Agent 与脚本插件：Deck 的自我进化系统

# AI Agent & Script Plugins: Deck's Self-Evolving System

> **Deck 如何将 AI 深度融入剪贴板管理**
> **How Deck deeply integrates AI into clipboard management**

---

## 一个真实的例子 / A Real Example

你在终端里复制了一段 JSON 响应，想把它格式化成可读的样子。打开 Deck，输入一句话：

You copy a raw JSON response from a terminal and want it pretty-printed. Open Deck and type:

> "帮我把最近复制的那段 JSON 格式化一下。"
>
> "Format the JSON I just copied."

Deck 的 AI Agent 随即完成了这些事：

Deck's AI Agent then does the following:

1. 搜索剪贴板历史，找到 30 秒前复制的 JSON
2. 发现没有现成的格式化插件，于是自己写了一个
3. 将插件存入 `~/.deck/scripts/json-formatter/`
4. 执行插件，将 JSON 格式化为缩进整齐的格式
5. 结果写入剪贴板历史，等你使用

1. Searched clipboard history, located the JSON copied 30 seconds ago
2. No existing formatter plugin found, so it wrote one in JavaScript
3. Saved it to `~/.deck/scripts/json-formatter/`
4. Ran the plugin, formatted the JSON with proper indentation
5. Result is ready in your clipboard history

这不是一个对话框套了层皮。Deck 的 AI 有自己的工具集、权限边界、执行循环，还能通过创建插件来扩展自身能力。

This isn't a chat UI bolted onto an LLM. Deck's AI has its own tool set, permission boundaries, execution loop, and the ability to extend itself by creating plugins.

---

## 一、多 Provider 抽象：连接一切大模型 / Multi-Provider Abstraction: Connecting Any LLM

大多数 AI 应用被锁定在单一供应商上。Deck 从第一天起就采用了多 Provider 架构，你可以自由切换 OpenAI、Anthropic、Ollama 本地模型，甚至通过 ChatGPT macOS 客户端免费使用。

Most AI apps lock you into a single vendor. Deck adopted a multi-provider architecture from day one. You can freely switch between OpenAI, Anthropic, Ollama local models, or even use the ChatGPT macOS client for free.

### Provider 枚举 / Provider Enumeration

```swift
enum AIProviderType {
    case chatgpt     // ChatGPT (Web/App)
    case openaiAPI   // OpenAI API (direct)
    case anthropic   // Anthropic Claude
    case ollama      // Ollama local models
}
```

### 统一协议 / Unified Protocol

所有 Provider 遵循同一个协议 `AIProviderProtocol`，暴露统一接口：

All providers conform to a single `AIProviderProtocol` with a unified interface:

- `sendMessage(messages:tools:stream:)` — 发送消息，支持流式输出和工具调用定义 / Send messages with streaming and tool definitions
- `isConfigured` — 是否已完成配置 / Whether the provider is configured
- `currentModel` — 当前模型标识 / Current model identifier
- `cancelCurrentRequest()` — 取消进行中的请求 / Cancel the in-flight request

`AIService` 作为编排中心，维护一个 `providerCache` 避免重复初始化，并通过 switch 路由到正确的 Provider：

`AIService` acts as the orchestrator, maintaining a `providerCache` to avoid redundant initialization, and routes to the correct provider with a simple switch:

```swift
func configuredProvider() -> AIProviderProtocol {
    switch config.providerType {
    case .chatgpt:   return ChatGPTProvider.shared
    case .openaiAPI: return OpenAIAPIProvider.shared
    case .anthropic: return AnthropicProvider.shared
    case .ollama:    return OllamaProvider.shared
    }
}
```

整个 Agent 系统（工具调用、插件执行、Smart Rule）对底层模型完全无感。换一个 Provider，一切照常工作。

The entire Agent system, including tool calls, plugin execution, and Smart Rules, is completely agnostic to the underlying model. Swap a provider, and everything keeps working.

---

## 二、12 个工具：AI 的能力边界 / 12 Tools: The AI's Capability Boundary

一个 Agent 的能力由它可以使用的工具决定。Deck 为 AI 定义了 12 个工具，覆盖了剪贴板管理的完整生命周期：

An agent's capability is defined by its available tools. Deck defines 12 tools for its AI, covering the full clipboard management lifecycle:

| # | 工具 / Tool | 功能 / Function | 需授权 / Auth |
|---|-------------|-----------------|:---:|
| 1 | `search_clipboard` | 搜索剪贴板历史（auto/exact/fuzzy/regex/mixed/semantic 六种模式）/ Search clipboard history (6 modes) | - |
| 2 | `write_clipboard` | 写入新记录到剪贴板历史 / Write new entry to clipboard history | [Y] |
| 3 | `delete_clipboard` | 按 ID 删除记录 / Delete entry by ID | [Y] |
| 4 | `list_script_plugins` | 列出所有插件元数据 / List all plugin manifests | - |
| 5 | `read_script_plugin` | 读取插件源码 / Read plugin source code | - |
| 6 | `read_skill_detail` | 读取技能描述 / Read skill description | - |
| 7 | `record_memory` | 持久化长期记忆（≤30 字符，可设 TTL）/ Persist long-term memory (≤30 chars, optional TTL) | - |
| 8 | `delete_memory` | 删除已保存的记忆 / Delete saved memory | - |
| 9 | `run_script_transform` | 执行插件 `transform(input)` / Run plugin's `transform(input)` | [!] |
| 10 | `generate_script_plugin` | AI 生成新插件 / AI generates a new plugin | [Y] |
| 11 | `modify_script_plugin` | 增量修改现有插件 / Incrementally patch an existing plugin | [Y] |
| 12 | `delete_script_plugin` | 删除插件 / Delete a plugin | [Y] |

### 授权机制 / Authorization Mechanism

注意表中 [Y] 标记的工具：所有写入、删除、创建类操作都需要用户明确授权。授权逻辑由 UI 层注入，缺失时默认拒绝。AI 能做很多事，但关键操作永远需要你点头。

Note the [Y] marks: all write, delete, and create operations require explicit user authorization. The auth logic is injected by the UI layer and defaults to rejection when absent. The AI can do a lot, but critical operations always need your approval.

另一个细节：工具结果存在截断机制（`maxToolSnippetCharacters = 2500`），防止超长输出耗尽 context window。

Another detail: tool results are truncated at `maxToolSnippetCharacters = 2500` to prevent oversized outputs from exhausting the context window.

---

## 三、Agent 循环：思考、执行、观察 / Agent Loop: Think, Act, Observe

Deck 的 AI 不是一问一答的聊天机器人，而是一个循环执行的 Agent。System Prompt 中明确定义了行为模式：

Deck's AI is not a simple Q&A chatbot. It is a loop-driven Agent with an explicitly defined behavior pattern in the System Prompt:

```
<agent_loop>
You are a capable agent. Act, don't just describe.

For each request, follow this cycle:
1. Understand the user's intent.
2. Plan internally...
3. Execute: call the necessary tool(s)...
4. Observe and verify each tool result before proceeding.
5. Respond to the user with the final result.

When issuing a tool call, output ONLY the tool call — no surrounding narration.
</agent_loop>
```

**Act, don't just describe** 是这段指令的核心。当你说"帮我搜索最近复制的链接"时，AI 不会回复"你可以使用搜索功能来查找链接"。它直接调用 `search_clipboard`，拿到结果，告诉你找到了什么。

**Act, don't just describe** sums up the whole approach. When you say "find the links I recently copied," the AI won't respond with "you can use the search feature to look for links." It calls `search_clipboard` directly, gets results, and tells you what it found.

### 流式执行 / Streaming Execution

整个过程通过 `AsyncThrowingStream<AIStreamEvent, Error>` 实现流式处理，事件类型包括：

The entire process is streamed via `AsyncThrowingStream<AIStreamEvent, Error>` with these event types:

- `textDelta` — 文本片段 / Text fragment
- `toolCall` — 工具调用请求 / Tool call request
- `done` — 完成 / Completion
- `error` — 错误 / Error

工具调用的完整流程：

The full tool call flow:

```mermaid
sequenceDiagram
    participant U as 用户 / User
    participant AI as AIService
    participant P as Provider
    participant T as AIToolService

    U->>AI: "格式化最近的 JSON"
    AI->>P: sendMessage(messages, tools)
    P-->>AI: toolCall(search_clipboard)
    AI->>T: execute(search_clipboard)
    T-->>AI: [找到 JSON 记录]
    AI->>P: 继续生成（含工具结果）
    P-->>AI: toolCall(run_script_transform)
    AI->>T: execute(run_script_transform)
    T-->>AI: [格式化结果]
    AI->>P: 继续生成
    P-->>AI: textDelta("已格式化完成...")
    AI-->>U: 最终响应 + 格式化结果
```

每次工具调用的结果以 `AIMessage.tool(toolCallId:text:)` 追加到消息历史，Provider 基于这些结果生成下一步响应。Agent 循环可以连续调用多个工具，直到完成任务。

Each tool result is appended to message history as `AIMessage.tool(toolCallId:text:)`. The provider generates the next response based on these results. The Agent loop can chain multiple tool calls until the task is complete.

---

## 四、JavaScriptCore 沙箱：安全的插件执行环境 / JavaScriptCore Sandbox: A Secure Plugin Runtime

插件系统是 Deck 的核心特性之一。每个插件本质上是一个 JavaScript 文件，运行在 JavaScriptCore 沙箱中。

The plugin system is one of Deck's core features. Each plugin is essentially a JavaScript file running inside a JavaScriptCore sandbox.

### 插件结构 / Plugin Structure

```
~/.deck/scripts/
└── my-plugin/
    ├── manifest.json    # 元数据 / Metadata
    └── main.js          # 必须导出 transform(input) / Must export transform(input)
```

`plugin_id` 命名遵循 `^[a-z0-9._-]{1,64}$`，manifest 最大 64KB，脚本最大 1MB。

Plugin IDs follow `^[a-z0-9._-]{1,64}$`, manifests are capped at 64KB, and scripts at 1MB.

一个 AI 生成的 JSON 格式化插件长这样：

Here's what an AI-generated JSON formatter plugin looks like:

```javascript
// main.js
function transform(input) {
    try {
        var obj = JSON.parse(input);
        return JSON.stringify(obj, null, 2);
    } catch (e) {
        return "Invalid JSON: " + e.message;
    }
}
```

### 沙箱安全约束 / Sandbox Security Constraints

Deck 对插件的运行环境施加了严格限制：

Deck imposes strict constraints on the plugin runtime:

| 约束 / Constraint | 状态 / Status |
|---|:---:|
| 文件系统访问 / File system access | [N] 禁止 / Blocked |
| Shell 执行 / Shell execution | [N] 禁止 / Blocked |
| `eval` / `Function` 构造 / `eval` / `Function` constructor | [N] 禁止 / Blocked |
| 网络访问 / Network access | [N] 默认禁止（需 manifest 声明 + 用户确认）/ Blocked by default (requires manifest declaration + user confirmation) |
| 输入/输出大小 / I/O size limit | [Y] 各 100KB / 100KB each |
| 执行时限 / Execution timeout | [Y] 5 秒 / 5 seconds |
| 中断检查 / Interrupt checking | [Y] `__deckCheckInterrupt()` |

### 5 秒时限的实现 / How the 5-Second Timeout Works

JavaScriptCore 本身不提供公共的执行时限 API，Deck 通过私有 API 实现了这一功能：

JavaScriptCore doesn't expose a public execution timeout API. Deck achieves this through private APIs:

```swift
static let scriptExecutionTimeout: TimeInterval = 5.0
```

具体做法是通过 `dlopen` 加载 JavaScriptCore 框架，用 `dlsym` 获取 `JSGlobalContextGetGroup` 和 `JSContextGroupSetExecutionTimeLimit` 两个符号，封装为 `JSExecutionTimeLimiter` 类。在创建 JS 执行上下文时调用 `setLimit(group, timeLimit, callback, nil)`，确保任何脚本最多运行 5 秒。

The approach uses `dlopen` to load the JavaScriptCore framework, `dlsym` to resolve `JSGlobalContextGetGroup` and `JSContextGroupSetExecutionTimeLimit`, wrapped in a `JSExecutionTimeLimiter` class. When creating a JS context, it calls `setLimit(group, timeLimit, callback, nil)`, ensuring no script can run longer than 5 seconds.

需要网络权限的插件必须在 manifest 中声明 `requiresNetwork: true`，运行时使用独立的 ephemeral `URLSession`，不会泄露主应用的 cookies 或缓存。

Plugins requiring network access must declare `requiresNetwork: true` in the manifest. Runtime uses an isolated ephemeral `URLSession`, so no cookies or caches from the main app are leaked.

---

## 五、AI 创建插件：自我扩展的系统 / AI-Generated Plugins: A Self-Extending System

这是 Deck Agent 系统最有趣的部分。AI 不仅可以*使用*插件，还可以*创建*和*修改*插件。

This is the most interesting part of Deck's Agent system. The AI can not only *use* plugins, it can *create* and *modify* them.

### 生成新插件 / Generating a New Plugin

`generate_script_plugin`（工具 10）让 AI 从零创建插件：

`generate_script_plugin` (Tool #10) lets the AI create a plugin from scratch:

1. `prepareDraft(parameters:)` — 校验 manifest 和源码 / Validate manifest and source code
2. 安全校验 / Security validation:
   - 必须包含 `transform(input)` 函数 / Must contain a `transform(input)` function
   - 禁止危险 API：`fs`、`child_process`、`eval`、`Function` / Dangerous APIs blocked: `fs`, `child_process`, `eval`, `Function`
   - `plugin_id` 符合命名规范 / `plugin_id` must match naming rules
3. 生成 `AIPluginInstallDraft` / Generate `AIPluginInstallDraft`
4. `install(_ draft)` — 写入磁盘 / Write to disk at `~/.deck/scripts/{plugin-id}/`

### 增量修改 / Incremental Patching

`modify_script_plugin`（工具 11）使用 `apply_patch` 风格的增量修改，AI 不需要重写整个文件，只需描述变更部分：

`modify_script_plugin` (Tool #11) uses `apply_patch`-style incremental patching. The AI doesn't need to rewrite the entire file, just describe the changes:

- `preparePatchDraft` → `applyPatch`
- 支持多处修改 / Supports multiple edits in one operation

### 插件的积累效应 / Cumulative Plugin Effect

回到开头的例子：

Back to the opening example:

1. 用户说："帮我格式化 JSON" / User says: "Format my JSON"
2. AI 搜索历史，找到 JSON / AI searches history, finds the JSON
3. AI 检查现有插件，没有 JSON 格式化器 / AI checks existing plugins, no JSON formatter
4. AI 编写一个，通过安全校验后安装 / AI writes one, passes security checks, installs it
5. AI 立即用新插件格式化 JSON / AI immediately uses the new plugin to format the JSON
6. 下次再需要格式化 JSON？插件已经在那里了 / Next time you need JSON formatted? The plugin is already there.

AI 每解决一个新问题，就会留下一个可复用的插件。随着使用时间增长，积累的插件越来越多，系统能做的事也越来越多。

Every time the AI solves a new problem, it leaves behind a reusable plugin. As you use Deck over time, more plugins accumulate, and the system becomes increasingly capable.

---

## 六、Smart Rule 引擎：当条件遇上 AI / Smart Rule Engine: When Conditions Meet AI

到目前为止都是"用户主动触发"的场景。Smart Rule 引擎让 AI 变成了一个后台自动化系统，**在你复制的那一刻，规则就开始运转**。

Everything so far has been user-initiated. The Smart Rule engine turns the AI into a background automation system. **The moment you copy something, rules start firing.**

### 条件类型 / Condition Types

```swift
enum RuleCondition {
    case contentContains(String)           // 内容包含 / Content contains
    case contentMatches(String)            // 正则匹配 / Regex match
    case contentType(String)              // 类型匹配 / Type match (text/image/file/url/code/color)
    case sourceApp(String)                // 来源应用 / Source application
    case contentLength(CompareOp, Int)    // 长度比较 / Length comparison
    case hasCustomTitle                   // 有自定义标题 / Has custom title
}
```

条件可以用 `.all`（AND）或 `.any`（OR）组合。

Conditions can be combined with `.all` (AND) or `.any` (OR).

### 动作类型 / Action Types

```swift
enum RuleAction {
    case addTag(String)          // 添加标签 / Add tag
    case markSensitive           // 标记敏感 / Mark as sensitive
    case autoDelete(Int)         // N 分钟后自动删除 / Auto-delete after N minutes
    case transform(String)       // 文本转换 / Text transform (built-in or plugin)
    case aiPrompt(String)        // 触发 AI 处理 / Trigger AI processing
    case ignore                  // 不保存 / Don't save to history
}
```

### 执行流程 / Execution Flow

```mermaid
flowchart TD
    A[ClipboardService 检测到复制<br/>Copy detected] --> B[processParsedItemWithRules]
    B --> C[SmartRuleService.processItem]
    C --> D{条件求值<br/>Evaluate conditions}
    D -->|命中 ignore| E[丢弃，不入库<br/>Discard]
    D -->|命中 transform| F[先转换再入库<br/>Transform then save]
    D -->|其他动作| G[入库<br/>Save to store]
    F --> G
    G --> H[applyActions]
    H --> I[addTag / markSensitive / autoDelete]
    H --> J[aiPrompt → AI 自动化处理<br/>AI automation]
```

### AI 动作链 / AI Action Chain

当规则触发 `aiPrompt(prompt)` 时，AI 自动介入处理：

When a rule triggers `aiPrompt(prompt)`, the AI takes over automatically:

1. 构造 `SmartRuleSourceSnapshot`，包含触发 item 的完整上下文（ID、类型、来源应用、内容、时间戳）

   Construct a `SmartRuleSourceSnapshot` with full context of the triggering item (ID, type, source app, content, timestamp)

2. 调用 `AIService.shared.runSmartRuleAutomation(prompt:source:)`

   Call `AIService.shared.runSmartRuleAutomation(prompt:source:)`

3. 在 `smartRule(source:)` 上下文中执行，自动授权（`autoApprove: true`）

   Execute in `smartRule(source:)` context with auto-approval (`autoApprove: true`)

4. 工具作用域限定为当前触发的 item

   Tool scope is restricted to the triggering item only

5. AI 使用受限工具集（工具 1-7），不能在 Smart Rule 上下文中创建或修改插件

   The AI uses a restricted tool set (Tools 1–7), with no plugin creation or modification allowed

### 实际场景 / Real-World Scenarios

- **Slack 链接提取 / Slack link extraction**：来源是 Slack + 内容包含 URL → AI 自动提取链接摘要并打标签 / Source is Slack + content contains URL → AI extracts link summary and adds tags
- **代码格式化 / Code formatting**：内容类型是 code + 长度 > 100 字符 → 自动用插件格式化 / Content type is code + length > 100 chars → auto-format via plugin
- **密码保护 / Password protection**：来源是密码管理器 → 标记敏感 + 5 分钟后自动删除 / Source is a password manager → mark sensitive + auto-delete after 5 minutes

---

## 系统架构总览 / System Architecture Overview

```mermaid
graph TB
    subgraph Orchestration["编排层 / Orchestration"]
        AIS[AIService<br/>编排中心 / Orchestrator]
    end

    subgraph Providers["模型层 / Model Layer"]
        PP[AIProviderProtocol]
        PP --> CGP[ChatGPTProvider]
        PP --> OAP[OpenAIAPIProvider]
        PP --> ANP[AnthropicProvider]
        PP --> OLP[OllamaProvider]
    end

    subgraph Tools["工具层 / Tool Layer"]
        ATS[AIToolService<br/>12 个工具 / 12 Tools]
    end

    subgraph Plugins["插件层 / Plugin Layer"]
        SPS[ScriptPluginService<br/>JS 沙箱 / JS Sandbox]
        APGS[AIPluginGeneratorService<br/>生成·修改·删除 / Generate·Patch·Delete]
    end

    subgraph Automation["自动化层 / Automation"]
        SRS[SmartRuleService<br/>条件匹配 + 动作 / Conditions + Actions]
    end

    subgraph Storage["数据层 / Data Layer"]
        DDS[DeckDataStore<br/>存储与规则入口 / Storage & Rule Entry]
    end

    AIS <--> PP
    AIS <--> ATS
    ATS --> SPS
    ATS --> APGS
    APGS --> SPS
    SRS --> AIS
    DDS --> SRS
    ATS --> DDS
```

---

## 能力与约束：怎么划线 / Power and Constraints: Where to Draw the Line

Deck 的 Agent 设计始终在平衡一件事：给 AI 足够的能力去解决问题，同时确保它不会做出用户不想要的事。

Deck's Agent design constantly balances one thing: giving the AI enough power to solve problems while ensuring it doesn't do anything the user didn't ask for.

**AI 能做什么：**

**What the AI can do:**

- 12 个工具覆盖完整的剪贴板操作生命周期 / 12 tools covering the full clipboard lifecycle
- 自己编写和安装插件来扩展能力 / Write and install plugins to extend its own capabilities
- 流式 Agent 循环支持多步推理和工具链式调用 / Streaming Agent loop for multi-step reasoning and chained tool calls
- 通过 Smart Rule 在后台自动运行 / Run autonomously in the background via Smart Rules

**什么被限制了：**

**What's constrained:**

- 写入和删除操作需要用户授权 / Write and delete operations require user authorization
- 插件在严格的沙箱中执行，无文件系统、无 Shell、5 秒超时 / Plugins run in a strict sandbox (no filesystem, no shell, 5s timeout)
- Smart Rule 上下文中 AI 不能创建新插件，只能用现有工具 / In Smart Rule context, the AI cannot create new plugins, only use existing tools
- 工具结果截断防止 context 爆炸 / Tool result truncation prevents context window exhaustion
- 网络权限需要显式声明和用户确认 / Network permissions require explicit declaration and user confirmation

这些限制不是因为不信任 AI。实际情况是：AI 可以自由创建插件，但需要你点确认；它可以在后台自动运行，但只有读取和搜索权限，没法自己装新插件。该放权的地方放权，该收紧的地方收紧。

These constraints aren't about distrusting the AI. In practice, the AI can freely create plugins, but you have to confirm. It can run autonomously in the background, but only with read and search permissions; it can't install new plugins on its own. Power where it matters, limits where they're needed.

这就是 Deck 的 AI Agent 系统：一套让 AI 真正参与产品工作流的架构，而不只是在旁边聊天。

That's Deck's AI Agent system: an architecture where AI genuinely participates in the product workflow, rather than just chatting on the side.
