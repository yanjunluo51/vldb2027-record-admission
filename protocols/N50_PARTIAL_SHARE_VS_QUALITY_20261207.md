# N50 W/P 差距与部分回答比例、系统质量的关系——计算前冻结

冻结时间：2026-12-07 11:47（+08），在任何 N50 计算之前写定，写完即算 sha256 存入同名 .sha256 文件。本项为事后分析，不调用模型，不联网。脚本 `analysis/n50_partial_share_vs_quality.py` 只按本文件执行，运行时核对本文件 sha256，不符即停止。

写协议前已知情况（如实记录）：为定位数据来源，写协议前已打开过下列文件并看到过部分单元的状态计数和 W/P 的 F1、count MAE（新闻前瞻测试四个托管系统、Qwen3-32B、新闻初始批、LitBank、REDEWIEDERGABE、Re-DocRED、BC5CDR、CUAD、N49）。没有计算过任何相关系数，也没有把差距与部分回答比例或 F1 并排排序。

## 问题
审稿人问：W 与 P 的差距是否只在弱管线（F1 低）上存在？W 与 P 只在部分回答（partial）上不同。本项检验：在同一工作负载内，各单元的 W/P 差距更随部分回答比例变化，还是更随系统质量（P 下的 F1）变化。

## 单元与数据来源
一个单元 = 一个系统 × 一个合同（或条件），在该工作负载的全工作负载 U（全部尝试输入）上计。下文 ORIG = `W/reproducibility/private_staging/original/vldbj_repo`，F = `W/复现后的完整版`。

主分析（16 个单元）：
- A 新闻前瞻测试（696 篇）：Gemini 2.5 Pro（google）、Command A（cohere）、Gemini 2.5 Flash（gemini_flash）、Command A+（cohere_plus）× copy_local、copy_context、pointer_local、pointer_context。来源：`ORIG/prospective_validation/analysis_test/TEST_RESULTS.json`、`ORIG/revision_vldbj/google_extensions/third_system_flash/analysis_test/TEST_RESULTS.json`、`ORIG/revision_vldbj/third_system_command_a_plus/analysis_test/TEST_RESULTS.json`，字段 `states["系统/合同"]` 与 `wp_full_U[]` 的 W/P `f1`、`mae`。另从原始响应文件（`runs/test/...` 内保存的 `validation.state` 与 `validation.records`）重数 partial 数、重算 W/P count MAE，与上述 JSON 逐格比对，须完全一致。

描述性工作负载（不作主分析）：
- B 新闻前瞻测试 Qwen3-32B × 4 合同：`ORIG/revision_vldbj/open_weight_system/analysis_test/TEST_RESULTS.json`。
- C 新闻前瞻测试同窗重生成（N49，Gemini 2.5 Pro/Flash × 4 合同，attempt 1）：`W/results/n49_same_window.json` 的 `systems.*.conditions[].W/P`。该文件无状态计数时，partial 数取 P 准入数减 W 准入数（W 准入 valid_empty、valid_nonempty，P 另准入 partial，二者之差恒等于 partial 数）；主分析 16 单元上用原始文件核对这一恒等式。
- D 新闻初始批（148 篇）Gemini 2.5 Pro、Command A × 4 合同：`ORIG/public_workload_replay/formal/analysis.json` 的 `summary`（whole_call=W，per_record=P；`delivered_scores.quote.f1`、`mean_absolute_count_error`、`states`）。
- E 新闻初始批重复 R1、R2、R3（各 8 单元，各为一个工作负载）：`ORIG/public_workload_replay/followup/expected/R1.json` 等，字段 `summary[].states`、`scores.quote.f1`、`count_mae`。
- F DocETL 原生批（148 篇，8 单元）：`ORIG/public_workload_replay/followup/expected/DocETL.json`，字段同 E。
- G LitBank R1、R2、R3（各 100 篇、8 单元，各为一个工作负载）：`ORIG/public_workload_replay/literary_repeats/literary_terminal_states.csv`（状态计数）与 `literary_policies.csv`（W_F1、P_F1、W_MAE、P_MAE）。R1 另与 `ORIG/public_workload_replay/litbank/expected_analysis.json` 核对。
- H REDEWIEDERGABE 历史测试（343 篇）Gemini 2.5 Pro、Qwen3-32B × 4 合同：`ORIG/revision_vldbj/independent_corpus/analysis_test/TEST_RESULTS.json`。
- I Re-DocRED 实体引导（500 篇）Gemini 2.5 Pro、Command A × local、context：W/P 分数取 `ORIG/relation_extension/expected/METRICS.json` 中 target=U 行的 `micro_f1`、`count_mae`；状态取 `ORIG/relation_extension/formal/<系统>/<合同>/<编号>/terminal.json` 的 `stage1.state`。两阶段流程中 partial 定义为第一阶段回答状态为 partial；另报告 W 与 P 准入不同的输入数（`eligible` 字段）。
- J Re-DocRED 无实体（500 篇）Gemini 2.5 Pro、Claude Opus 5.5 × local、context：`ORIG/revision_vldbj/full_relation/RESULTS.json` 的 `wp_full_U`（分数以分数字符串存，按精确分数换算）。
- K BC5CDR（500 篇）四个本地模型 M1–M4：`F/BC5CDR_GoogleCloud执行_20261120/BC5CDR_v41_ACTUAL_ANALYSIS.json` 的 `selection.all_model_test_scores`（W/P 的 f1、mae）与 `selection.diagnostics.P.validation_states`（若路径不同，按同名字段定位并在输出中写明）。
- L CUAD DocETL 计划（N48，测试 158 份合同，4 个计划）：`W/results/n48_docetl_cuad.json` 的 `test.plans.*.first_attempt_states` 与 `scores.W/P.U`。W、P 均按第一次回答计，不含 DocETL 重试（W+D 不纳入）。
- M 专门抽取器：德语专门抽取器（新闻初始批 148 篇 × 4 合同）状态取 `ORIG/german_specialist/expected/GERMAN_DOCUMENT_ROWS.json`，分数取 `GERMAN_ESTIMATES.json` 中 target=U 的行；ModernBookNLP（LitBank 100 篇，一次推理，四个合同输出相同）取 `ORIG/anonymous_delivery/artifact/encoder-calibration/expected_metrics.csv` 中 target=U100、policy="W=P" 的行，其 partial 数无逐输入状态文件，依该包 README "All four adapted contracts pass" 记为 0，并在输出中注明来源为说明文字。

只有取整后表格的量不使用；上述来源均为未取整值。

## 三个量的定义
1. 部分回答比例 partial share = 状态为 partial 的输入数 / U 中全部尝试输入数（分母含服务失败、不完整回答、信封失败、全拒等一切状态）。
2. 差距：ΔF1 = F1_P(U) − F1_W(U)；ΔMAE = MAE_W(U) − MAE_P(U)。两者为正都表示 P 更好。F1 为各工作负载论文所用的合并（micro）F1：引语任务为精确引语 F1，关系任务为三元组 micro F1。
3. 系统质量 = F1_P(U)。

## 主分析
在 A 的 16 个单元上计算：
- ρ1 = Spearman(ΔF1, partial share)，ρ2 = Spearman(ΔF1, F1_P)；
- ρ3 = Spearman(ΔMAE, partial share)，ρ4 = Spearman(ΔMAE, F1_P)；
- 另报 Spearman(partial share, F1_P)，说明两个解释变量的共线程度。
Spearman 用平均秩处理并列，即秩上的 Pearson 系数；某变量全并列时记为无定义。每个系数附双侧置换 p 值：10 万次随机置换，种子 20261207，p =（|置换系数| ≥ |观测系数| − 1e-12 的次数 + 1）/（100000 + 1）。

敏感性（同样 16 单元）：质量改用 F1_W(U)，重算 ρ2、ρ4。理由：ΔF1 = F1_P − F1_W 含 F1_P 本身，与 F1_P 有机械关联。

高质量半区检查：按 F1_P 把 16 单元分为高、低各 8 个（并列按单元顺序拆开不影响时照拆，若影响分组则在输出中注明），报告两半中 ΔF1>0、ΔMAE>0 的单元数，以及两半 ΔF1、ΔMAE 的中位数。

## 描述性分析
- B–L 每个工作负载分别报告各单元三个量；单元数 ≥5 的工作负载另报 ρ1–ρ4（不报 p 值）。
- 跨工作负载合并（B–L 全部 LLM 单元，不含 M 与 A）：只报 Spearman(ΔF1, partial share) 与 Spearman(ΔF1, F1_P)，以及 Spearman(相对 ΔMAE, ·)，相对 ΔMAE = ΔMAE / MAE_W。ΔMAE 绝对值随参考密度变化，不跨工作负载合并。
- M 的专门抽取器 partial share 为 0 时 W 与 P 交付相同记录，差距按定义为 0；单独报告，不进任何相关系数。若其 partial share 不为 0，照实报告。

## 判读规则
对 ΔF1、ΔMAE 分别判：
1. 若 |ρ(差距, partial share)| − |ρ(差距, F1_P)| ≥ 0.10，写"差距随部分回答比例变化，强于随系统质量变化"；若 ≤ −0.10，写"差距随系统质量变化，强于随部分回答比例变化"；介于两者之间，写"两者区分不开"。
2. 审稿人"差距只在弱管线存在"的说法：ρ(差距, F1_P) 为负（质量越低差距越大）算支持方向，为正算相反方向；高质量半区中 ΔF1>0 与 ΔMAE>0 的单元数照报。高质量半区 8 个单元全部 ΔF1>0 且 ΔMAE>0 时写"高质量一半的单元差距仍存在"；否则写出差距消失或反向的单元。
3. 敏感性（质量用 F1_W）若改变规则 1 的判读，照实写出两种结果。
4. 不论方向，全部结果都报告；对论文不利的方向（如差距在高质量单元消失、差距更随质量变化、任何 ΔMAE<0 或 ΔF1<0 的单元）在报告中单列。
5. 描述性工作负载只描述，不作判读；与主分析方向不一致处单列。

## 输出
`W/results/n50_partial_share_vs_quality.json`：每单元（工作负载、系统、合同、U 大小、partial 数、partial share、F1_W、F1_P、MAE_W、MAE_P、ΔF1、ΔMAE、数据来源路径），主分析各系数与 p 值、敏感性、半区检查、描述性系数、核对结果、本协议 sha256。

## 偏离
冻结后不改本文件。必须偏离时另写 `N50_PARTIAL_SHARE_VS_QUALITY_20261207_DEVIATION<n>.md` 并算 sha256。
