# InvisibleZero

**AI 应用工程 · 让大模型在真实约束下稳定工作。**

做过两件从 0 到 1 的事：把开源语音数字人改造成有观测、有评估、有训练闭环的工程系统；给 AI 干活的过程加上「状态机 + 程序级门禁」。两件事共同点是：**不靠提示词自觉，用程序判定「能不能做、做完了没有」。**

---

## 精选项目

### 1. [Open-LLM-VTuber 增量改造](https://github.com/InvisibleZero/Open-LLM-VTuber) — 本地实时语音数字人

基于 Open-LLM-VTuber 的二次开发：语音接入、可视化控制台、训练闭环，以及观测 / 检索 / 提示词分层 / 工具治理 / 评估门禁。

- **改了什么**：IndexTTS 语音接入 + 切句器首音优化；45 个服务模块的控制台；章级注入 RAG 与多用户记忆；9 层提示词出包；工具六道闸与垫话池；判据库 + 六道门禁 + 棘轮基线。
- **实测**：干净克隆 `pytest` 1,828 passed / 1 skipped（28.82 秒）；门禁六步 57~70 秒；章级注入让答案被注入率 80% → 95%、事实使用率 0.621 → 0.917、污染率 0；首音估算峰值 4.21 → 2.55 秒。
- **已知边界**：上游 MIT 骨架之上的增量改造；「流式首音」仍在实现、打断挂起；没有真实开播数据，不宣称生产级。
- 细节：[README](https://github.com/InvisibleZero/Open-LLM-VTuber#readme) · [演进记录](https://github.com/InvisibleZero/Open-LLM-VTuber/blob/main/HISTORY.md)

### 2. [dsh-gated-workflow](https://github.com/InvisibleZero/dsh-gated-workflow) — 带程序级门禁的 Agent 工作流

给 DeepSeek Harness 的桌面插件：会话 = 一个 workflow 单元，四态状态机（讨论 / 实现 / 验收 / 已完结）；讨论中写不了文件、推进必须人同意、勾选必须带证据；沉淀两层项目手册。

- **做过的判断**：先做树形多 Agent，再做出来亲手拆掉（把拆解交给约定、把纪律写进程序）；门禁与验收靠程序判定而不是模型自觉。
- **已知边界**：在 DSH `0.2.2-rc.1`（Windows 桌面版）验证；产品对话链路未接；验证以插件侧测试与压测为主。
- 细节：[README](https://github.com/InvisibleZero/dsh-gated-workflow#readme) · [项目历程](https://github.com/InvisibleZero/dsh-gated-workflow/blob/main/JOURNEY.md)

---

## 我怎么做事

- **先建尺子，再优化**：没有可复现的度量不动主链路。
- **每个取舍写代价**：只讲好处的不是取舍，是宣传。
- **对 AI 用程序级约束**：门禁、状态、证据，不靠模型自觉。
- **边界先讲清**：上游自带与我做的分开写，没做过就说没做过。

## 求职方向

AI 应用工程：LLM 应用落地 / 评估体系 / RAG / Agent 工作流。
