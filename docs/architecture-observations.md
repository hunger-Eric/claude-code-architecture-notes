# 架构观察

> 这些是从公开视频描述、公开 README 信息和常见 AI Coding Agent 架构中抽象出的观察，不依赖泄露源码。

## 1. 典型 Claude Code 类 Agent 架构

一个终端 AI Coding Agent 通常包含以下层：

```text
User / Terminal
   ↓
TUI Layer
   ↓
Session & State Manager
   ↓
Agent Loop / Planner
   ↓
Tool Router / Permission Gate
   ↓
Tools: shell, file, search, browser, git, MCP, computer-use...
   ↓
Project Files / External APIs / Model Providers
```

## 2. Agent Loop

核心通常是一个循环：

1. 接收用户输入或任务；
2. 构造上下文；
3. 调用模型；
4. 解析模型输出中的工具调用；
5. 执行工具并收集结果；
6. 将结果追加回上下文；
7. 判断是否继续或结束。

关键设计点：

- 上下文压缩；
- 工具调用权限；
- 错误恢复；
- 多轮状态保持；
- 防止无限循环；
- 读写操作隔离。

## 3. TUI 层

Claude Code 类工具通常使用终端 UI 承载复杂交互，可能包含：

- 输入框；
- 流式输出；
- 工具执行状态；
- 权限确认；
- 文件 diff 预览；
- 快捷键；
- 多 session / 多项目切换。

TUI 的常见风险是：事件处理、键盘输入、终端兼容性和异步任务状态容易互相影响。

## 4. Tool System

工具系统是 Coding Agent 的核心能力层，通常包含：

- 文件读取、搜索、补丁；
- Shell 命令；
- Git 操作；
- 浏览器或网页检索；
- MCP 外部工具；
- Computer Use 桌面自动化；
- 子 Agent/多 Agent 编排。

关键不是“工具越多越好”，而是：

- 权限边界是否清晰；
- 读操作和写操作是否区分；
- 是否有审计记录；
- 是否能回滚；
- 是否能处理失败和超时。

## 5. 多 Agent

多 Agent 通常用于并行执行子任务，例如：

- 一个 Agent 读代码；
- 一个 Agent 写实现；
- 一个 Agent 做测试；
- 一个 Agent 审查安全风险。

风险在于：

- 子 Agent 上下文不完整；
- 子 Agent 可能重复或冲突修改；
- 结果需要父 Agent 验证；
- 外部副作用不能只相信自报完成。

## 6. 权限与安全

Coding Agent 直接接触本地文件、Shell 和 API Key，所以权限设计比模型能力更重要。

建议边界：

- 默认只读；
- 写文件前说明范围；
- 危险命令必须确认；
- 密钥不进入日志；
- 项目级隔离；
- 外部网络请求可审计；
- 生产数据库默认禁止自动操作。

## 7. Source Map 泄露教训

发布 npm 包时，应避免把这些内容带入产物：

- `.map` 文件；
- 原始 TypeScript 源码；
- 内部注释；
- 测试 fixture；
- 本地配置；
- 调试信息；
- 构建缓存；
- 内部路径。

推荐措施：

- 发布前检查 tarball：`npm pack --dry-run`；
- 使用 `files` 白名单；
- CI 中扫描 `.map`、密钥、内部路径；
- 对发布包做人工或自动审计；
- 不依赖 `.npmignore` 兜底。
