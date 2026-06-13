# 合法替代项目方向

如果目标是研究或构建 Claude Code 类工具，建议从合法开源项目和公开架构入手。

## 1. Coding Agent

可关注方向：

- OpenHands / OpenDevin 类项目；
- Aider；
- Continue；
- Cline / Roo Code；
- OpenCode；
- 自研 TUI Agent。

评估维度：

- License 是否清晰；
- 是否支持本地模型或第三方模型；
- 工具权限是否可控；
- 是否有完整测试；
- 是否支持项目隔离；
- 是否能审计工具调用。

## 2. TUI 框架

如果要自己实现终端 Agent，可研究：

- Ink：React 风格终端 UI；
- Blessed / neo-blessed；
- Textual：Python TUI；
- Bubble Tea：Go TUI；
- Ratatui：Rust TUI。

## 3. Tool Calling / MCP

Claude Code 类 Agent 的核心不是 UI，而是工具系统。可以研究：

- Model Context Protocol；
- OpenAI tools/function calling；
- Anthropic tool use；
- LangGraph / LangChain agent loop；
- 自定义工具权限网关。

## 4. 自研最小版本建议

一个最小合法实现可以包含：

1. 终端输入/输出；
2. 模型调用；
3. 文件只读工具；
4. 文件 patch 工具；
5. Shell 工具；
6. 危险操作确认；
7. 会话日志；
8. 项目级配置。

不要一开始就做多 Agent、Computer Use、IM 通道。先把权限、日志和回滚做好。
