# N49 同期重生成与重试（第一百一十四份外审 S07）——计算前冻结

冻结时间：2026-12-07，在任何 N49 调用之前写定。脚本 `analysis/n49_same_window_run.py`（生成）与 `analysis/n49_same_window_analyze.py`（分析）运行时核对本文件 sha256。本项为事后分析，作者 2026-12-07 授权只用 Google 赠金，不用现金。

## 问题
原重试臂（RETRY_ARM_20261129）的第一次尝试生成于 2026-10-18，重试晚五到六周，服务商不返回带日期的模型版本。两轮可能来自不同模型快照。若第一次尝试与重试在同一时间窗内重新生成，P 是否仍在两种分数上胜过 W 加三次重试，Pro 与 Flash 的计数排序又随策略如何变化？

## 范围
- 系统：Gemini 2.5 Pro 与 Gemini 2.5 Flash，Vertex AI 项目 REDACTED，location global，只用赠金。
- Command A 不做：Cohere 密钥按现金计费，作者只授权赠金。稿内照写。
- 输入：前瞻测试集 696 篇（`prospective_validation/manifest_test.json`），四个合同。

## 生成
- 设置与保存的第一次尝试完全相同：temperature 0.2，maxOutputTokens 8000，thinkingBudget 2048，responseJsonSchema 为 `news_study.schema(arm)`，请求为 `news_study.messages(u, arm)`，传输为 `native_api.call`（vertex_oauth）。
- 每个（系统，合同，输入）新生成第一次尝试 a1。若 a1 在 W 下不被准入（状态不是 valid_empty 或 valid_nonempty），立即按原重试臂的规则重试，最多三次（a2–a4），反馈文本与原协议逐字相同。
- 同一槽位的全部尝试在同一进程内连续发出，记录每次的时间戳与返回的 modelVersion。
- 被服务商拦截的响应记为 service_failure，留在 $U$ 中。

## 报告量（照报，不论方向）
1. 每个系统与合同：W、W+retry(1..3)、P 下的准入数、精确 F1、count MAE；调用数、token 与估计费用；a1 与 2026-10-18 保存的 a1 在 W 下准入数之差。
2. 主要量：在 W+retry(3) 对 P 的八个系统–合同条件中，P 的 F1 更高的个数与 count MAE 更低的个数，以及 P 减 W+retry(3) 的配对 bootstrap 95% 区间（输入重抽样 10,000 次，种子 20261207）。
3. 次要量：各合同下 Pro 减 Flash 的 count MAE 与 F1 差在 $U$ 上的符号，分别在 W、W+retry(3)、P 下给出，并与原重试臂比较。
4. 两轮生成之间的漂移：各条件 a1 的 W 准入率之差，F1 与 count MAE（P 下）之差。

## 运行规则
- 费用保护：按 Pro（每百万输入 1.25、输出 10.00 美元）与 Flash（0.30、2.50）估计，合计超过 600 美元即停止。
- HTTP 401、403、404 或连续五次传输失败即停止，续跑时不重发已完成的尝试。
- 正式运行前，至多四次冒烟调用（开发集文档）检查请求格式，冒烟输出单独存放，不入结果。

## 解释规则
- 结果写入补充材料 B.7（重试臂）一段，正文 Exp. 6 至多一句。
- 若同期结果与原重试臂方向一致，正文写"同期重生成得到同样方向"；若不一致，照报不一致之处。
