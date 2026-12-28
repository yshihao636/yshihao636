# 余时豪 (Shihao Yu)

2026 AI Agent 产品经理实习生候选人｜关注 **Agent 执行权限、预算审批、失败回退与证据校验**。

---

## 代表作品与开源协作

### 1. [ScholarAgent](https://github.com/yshihao636/ScholarAgent) — 多智能体论文复现与数据评测工作台

> 面向研究者的论文复现与自有数据评测工作台：明确区分“代码跑通”与“结论成立”，通过预算控制、人工审批与三泳道证据图保证每一步可追溯、可核对。

- **推荐 2 分钟体验**：[公网只读 Demo](https://scholar.velox26.eu.cc/) · [源码仓库](https://github.com/yshihao636/ScholarAgent) · [产品设计与案例复盘](https://github.com/yshihao636/ScholarAgent/blob/main/docs/product_design.md) · [6 模型对抗评测报告](https://github.com/yshihao636/ScholarAgent/blob/main/docs/evals/2026-12-25_step2a_model_eval.md)
- **预算控制与人工审批**：完整复现引入人工审批流，受限 ToT 消融规划按组数、时长与 GPU 上限从 5 个候选中筛选保留 2 个，依据可查。
- **三泳道证据图与复核纠偏**：先冻结 Rubric 再关联运行记录校验主张，如实暴露录制幻觉字段并按人工复核修正展示态，区分“自评置信度”与确定性证据。
- **6 模型对抗评测**：在 46 道合成题中分组评测 6 款模型，10 道对抗题里 `qwen-plus` 与 `qwen-flash` 共 4 次误判通过均被证据校验拦截（`2/10 → 0/10`）。

### 2. oh-my-pi 开源协作 — 会话容错与可靠性改进

- 按社区评审意见拆分原提案，其中**会话恢复（大会话流式加载截断计数与自动修复）**与**旧记忆库可靠性** 2 项改进已合入。
- 查看已合入记录：[已合入 PR](https://github.com/can1357/oh-my-pi/pulls/yshihao636?q=is:merged)
