# Claude Code Architecture Notes

> 合规研究笔记：基于公开视频内容、公开仓库 README/搜索结果和通用 Agent 工程知识整理。  
> 本仓库**不包含、不镜像、不分发**任何 Claude Code 泄露源码或疑似未授权代码。

## 背景

2026-04-01，抖音作者「程序员阿江-Relakkes」发布视频：

- 标题：第16集｜Claude Code 源码泄露，本地直接跑起来！
- 原视频链接：<https://www.douyin.com/video/7623501595321339177>
- 作者：程序员阿江-Relakkes

视频大意：Claude Code 的 npm 发布包疑似携带 Source Map，导致源码结构被还原。原始泄露源码不能直接运行，作者使用 Claude/Claude Code 辅助修复多个启动和交互阻塞问题，使其能在本地运行，并进一步让修复版分析自身架构。

## 本仓库目的

本仓库只做三件事：

1. 保存公开视频内容的研究笔记；
2. 总结 AI Coding Agent / TUI Agent 的架构观察；
3. 记录合规、安全、工程风险。

## 不做什么

本仓库明确不做：

- 不上传泄露源码；
- 不提供泄露包下载地址；
- 不提供规避版权或授权限制的方法；
- 不保存第三方商业软件的未授权代码；
- 不鼓励将疑似未授权项目用于生产环境。

## 文档目录

- [视频内容摘录](docs/video-notes.md)
- [架构观察](docs/architecture-observations.md)
- [风险与合规说明](docs/risk-and-compliance.md)
- [合法替代项目方向](docs/legal-alternatives.md)

## 适合谁看

- 想理解 Claude Code 类 Agent 的工程结构；
- 想研究 TUI + Agent Loop + Tool Calling 的实现模式；
- 想评估泄露源码类项目的合规和安全风险；
- 想寻找合法可替代的开源 Agent 项目方向。

## License

本仓库内容为原创研究笔记，使用 MIT License。注意：这不代表任何第三方代码或 Claude Code 相关源码被授权。
