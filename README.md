# caixiao

我在合肥工业大学卓越工程师学院攻读人工智能硕士学位。曾参与多智能体系统开发，主要负责子任务调度、中断恢复和执行轨迹记录。

## 获奖经历

- **2026 腾讯犀牛鸟开源人才培养计划**｜两项 Hy3 开源实战任务获奖，分别是 [智能体轨迹复盘工具 ReplayLab](https://github.com/Tencent-Hunyuan/Hy3/issues/4#issuecomment-5190479547) 和 [API 快速入门与示例](https://github.com/Tencent-Hunyuan/Hy3/issues/1#issuecomment-5190464842)。
- 研究生期间获合肥工业大学二等奖学金。本科期间多次获校一等奖学金，并在大学生数学竞赛和英语竞赛中获省级奖项。

## Agent 失败后，什么时候值得重试？

**[Hy3 ReplayLab](https://github.com/Tencent-Hunyuan/Hy3/pull/117) · 找到第一次走错的那一步**

在一个编程案例中，测试已经给出了新线索，Agent 却在第 6 步重复了上一次失败的修改。我做了一个复盘工具，把每一步决策和当时可见的证据对齐，找出最早偏离目标的位置，再列出需要重跑的步骤和验证条件。

在一组 [12 条公开的人工标注样例](https://github.com/cai-56/Hy3/blob/8b5fd1a3478b3191667e55bf9c183471ead5f699/projects/hy3-replay-lab/evals/results/stage1-2026-08-05/broad/live-hy3-2026-08-05T020713Z.md)中，10 条的定位与标注一致，另 2 条未通过输出格式校验。

**[Avernet「谁是卧底」玩家](https://github.com/inclusionAI/Avernet/pull/4526) · 避免断线后重复投票**

我用 Python 和 OpenAI Agents SDK 在原版六人牌桌上接入了一名玩家。投票时如果连接中断，主持人可能已经收到了选票。玩家会记录发送进度，只有确认选票尚未发出、任务仍然匹配时才会重试。对局结束后，可以用[原裁判和对局存档](https://github.com/cai-56/Avernet/blob/08504e964489e09e9a1e45214c690675587ff04a/singlebox/agents/6bots_undercover_game_profile/openai-agents-player/VALIDATION.zh-CN.md)离线复核结果。

**行远 · 研究计划**

如果 Agent 在牌桌上学会了重试前先检查发送记录，换成上传文件超时，它会先检查服务器上有没有这份文件吗？

我计划固定模型和调用预算，比较三种做法——不保留历史、只检索旧记录、根据复盘调整策略。我会统计新任务中的重复错误，也会重测旧任务，检查 Agent 能否发现策略退化并自动回退。

## 开发者工具

- [Hy3 API 快速入门](https://github.com/Tencent-Hunyuan/Hy3/pull/87) 和 [接入体检台](https://github.com/cai-56/hy3-integration-doctor)提供可运行的示例，帮助排查模型配置、流式输出和工具调用问题。
- [开源项目 PR 周报](https://github.com/cai-56/ava-pr-follow-up-report)按周追踪新提交的合并请求，区分当周合入、后续合入和仍待处理的请求，附原帖和离线核验记录。
