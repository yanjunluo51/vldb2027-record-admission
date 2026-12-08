# N51 新一代 Gemini Pro 的部分回答与 W/P 差距（第一百一十六份外审第 5 项）——计算前冻结

冻结时间：2026-12-08，在任何 N51 正式调用之前写定。脚本 `analysis/n51_newer_pro_run.py`（生成）与 `analysis/n51_newer_pro_analyze.py`（分析）运行时核对本文件 sha256。本项为事后分析，作者 2026-12-08 授权只用 Google 赠金，不用现金。

## 问题
外审质疑 W/P 差距只出现在弱抽取器上。N50 显示新闻条件中差距随 P F1 与部分回答比例一同增大，但最高 P F1 只有 0.338。换成更强的新一代模型后，部分回答是否仍然出现，P 是否仍在 F1 与 count MAE 上胜过 W？

## 范围
- 系统：gemini-3.1-pro-preview（2026-12-08 在 Vertex AI 项目 REDACTED、location global 可用的最新 Gemini Pro；同日探测 gemini-3.5-pro、gemini-3-pro、gemini-3.1-pro 均返回 404）。只用赠金。
- 输入：前瞻测试集 696 篇（`prospective_validation/manifest_test.json`），四个合同。
- 只生成第一次尝试，不做重试。

## 生成
- 除模型名外，设置与保存的 Gemini 2.5 Pro 第一次尝试完全相同：temperature 0.2，maxOutputTokens 8000，thinkingBudget 2048，responseJsonSchema 为 `news_study.schema(arm)`，请求为 `news_study.messages(u, arm)`，传输为 `native_api.call`（vertex_oauth），校验为 `news_study.validate`。
- 记录每次调用的时间戳与返回的 modelVersion。
- 被服务商拦截或未完成的响应按原规则记为 service_failure 或 incomplete_response，留在 $U$ 中，不交付记录。
- 冒烟：正式运行前至多四次调用（开发集前两篇，copy_local），只检查请求格式，单独存放，不入结果。若冒烟显示服务商拒收该设置（HTTP 400），停止并报告，不改设置续跑。

## 报告量（照报，不论方向）
1. 主要量：四个合同各自在 $U$（696 篇）上 P 减 W 的精确 F1 差与 count MAE 差，配对 bootstrap 95% 区间（输入重抽样 10,000 次，种子 20261208）；P 的 F1 更高的合同数与 count MAE 更低的合同数。
2. 各合同的状态分布（valid_nonempty、valid_empty、partial、all_candidates_rejected、parse_failure、envelope_failure、incomplete_response、service_failure），部分回答比例（partial 占 696 的比例），W 与 P 下的准入数、F1、count MAE。
3. 与 Gemini 2.5 Pro 比较：同一合同下 N49 同期第一次尝试（2026-12-06 生成）的部分回答比例、P F1、P 减 W 的 F1 差与 count MAE 差。
4. 与 N50 的关系：四个新条件的 P F1、部分回答比例与 W/P 差距，并列于 N50 的 16 个新闻测试条件；报告新条件的 P F1 是否超过 N50 的最高值 0.338，以及差距是否仍为正（F1）或负（count MAE）。不重新计算 N50 的相关系数。
5. 与 Command A（2026-10-18 保存的第一次尝试）在 $U$ 上的 count MAE 与 F1 差的符号，W 与 P 各一。
6. 调用数、token 与估计费用（按每百万输入 2.00、输出 12.00 美元估计）。

## 运行规则
- 费用保护：估计费用超过 400 美元即停止。
- HTTP 401、403、404 或连续五次传输失败即停止；续跑时不重发已完成的调用。

## 解释规则
- 结果写入补充材料 B.4（Gap size and system quality）一段，正文 Exp. 4 至多一句，标 post hoc。
- 若四个合同中 P 仍在两种分数上胜过 W，正文写更强模型仍有此差距；若有合同不成立，照报不成立之处与原因（如部分回答比例）。
