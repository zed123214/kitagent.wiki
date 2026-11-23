KitAgent 是面向算子开发与性能优化的 Coding Agent。你可以把算子规格和测试要求交给它，在工作台查看它读取了哪些文件、准备执行什么命令，并从运行报告中核对测试结果。

## 跟着 Equal 跑一次开发任务

**[打开 Equal 实战手册](https://github.com/zed123214/kitagent/wiki/Equal-实战手册)** · 启动离线工作台，走过三次审批，对照 75 个用例和三组 CPU 计时。

Equal 对两个输入逐元素比较。如果其中一个输入是标量，输出的每个位置都要和这个标量比较。项目用这个例子演示怎样把一句需求变成可验证的实现。

1. **看演示。** 从读取规格开始，跟踪 Agent 如何修改广播逻辑、运行正确性测试，再比较候选实现与基线的耗时。[Equal 开发演示](https://github.com/zed123214/kitagent#demo)
2. **在本机运行。** 按指南启动 Core 和 Web 工作台。也可以选用内置离线演示，在没有模型 API Key 的情况下，用脚本化模型响应体验真实工具执行。[快速开始](https://github.com/zed123214/kitagent#quick-start) · [工作台与离线演示](https://github.com/zed123214/kitagent/blob/main/docs/web-workbench.md)
3. **核对结果。** 在审批卡查看待执行的命令，在工具时间线找到测试输出，再导出本次运行报告。[工具权限与审批](https://github.com/zed123214/kitagent/blob/main/docs/tool-permissions.md)

## 按问题阅读实现

| 想了解什么 | 从哪里读起 |
| --- | --- |
| 模型请求调用工具后，谁执行它？结果怎样进入下一轮对话？ | [Agent 运行循环](https://github.com/zed123214/kitagent/blob/main/docs/agent-loop.md) |
| 长对话怎样保留工具记录、笔记和压缩摘要？进程中断后怎样恢复任务？ | [会话记忆](https://github.com/zed123214/kitagent/blob/main/docs/session-memory.md) · [任务恢复](https://github.com/zed123214/kitagent/blob/main/docs/durable-recovery.md) |
| 算子候选怎样经过精度检查、性能对比和人工审核？ | [算子优化工作流](https://github.com/zed123214/kitagent/blob/main/examples/operator_workflow_demo.py) · [Graph 执行引擎](https://github.com/zed123214/kitagent/blob/main/docs/graph-engine.md) |
| 怎样添加工具、复用操作步骤或把子任务交给另一个 Agent？ | [Skills、Subagents 与 MCP](https://github.com/zed123214/kitagent/blob/main/docs/skills-subagents-mcp.md) |
| 工具可以在哪里运行？沙箱由谁创建和回收？ | [系统架构](https://github.com/zed123214/kitagent/blob/main/docs/architecture.md) · [Kubernetes 沙箱](https://github.com/zed123214/kitagent/blob/main/docs/kubernetes-sandbox.md) |