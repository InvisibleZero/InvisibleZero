# InvisibleZero

## 项目

### 1. [Open-LLM-VTuber 增量改造](https://github.com/InvisibleZero/Open-LLM-VTuber) — 本地实时语音数字人

基于 Open-LLM-VTuber 的二次开发：语音接入、可视化控制台、训练闭环，以及观测 / 检索 / 提示词分层 / 工具治理 / 评估门禁。

- **内容**：IndexTTS 语音接入 + 切句器首音优化；45 个服务模块的控制台；章级注入 RAG 与多用户记忆；9 层提示词出包；工具六道闸与垫话池；判据库 + 六道门禁 + 棘轮基线。
- **实测**：干净克隆 `pytest` 1,828 passed / 1 skipped（28.82 秒）；门禁六步 57~70 秒；章级注入让答案被注入率 80% → 95%、事实使用率 0.621 → 0.917、污染率 0；首音估算峰值 4.21 → 2.55 秒。
- **已知边界**：上游 MIT 骨架之上的增量改造；「流式首音」仍在实现、打断挂起；没有真实开播数据，不宣称生产级。
- 细节：[README](https://github.com/InvisibleZero/Open-LLM-VTuber#readme) · [演进记录](https://github.com/InvisibleZero/Open-LLM-VTuber/blob/main/HISTORY.md)

### 2. [dsh-gated-workflow](https://github.com/InvisibleZero/dsh-gated-workflow) — 带程序级门禁的 Agent 工作流

给 DeepSeek Harness 的桌面插件：会话 = 一个 workflow 单元，四态状态机（讨论 / 实现 / 验收 / 已完结）；讨论中写不了文件、推进必须人同意、勾选必须带证据；沉淀两层项目手册。

- **设计取舍**：先做树形多 Agent，后改为单会话四态——拆解交给约定，纪律写进程序；门禁与验收靠程序判定而不是模型自觉。
- **已知边界**：在 DSH `0.2.2-rc.1`（Windows 桌面版）验证；产品对话链路未接；验证以插件侧测试与压测为主。
- 细节：[README](https://github.com/InvisibleZero/dsh-gated-workflow#readme) · [项目历程](https://github.com/InvisibleZero/dsh-gated-workflow/blob/main/JOURNEY.md)
