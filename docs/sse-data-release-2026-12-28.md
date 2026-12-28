# 2026-12-28 17:00 实测数据发布及核验说明

## 结果（与工作簿覆盖指标分账）

本次发布 Dot 独立核验、自主搜集的 **238 条来源明确的实测数据记录**，其中 Li 24、Na 66、K 125、载流归属未确定（unknown）23。新增 6 种独立核心材料，均为 Na；12 条 core 测量行，其余 226 条 supporting。今天有 156 个明确原图实测标记经过数字化（均为近似值），其余 82 条为作者实测数值的表、正文、摘要或专利实例；不把图中拟合线、重复温度、成型工艺、计算势垒或结构代理当作独立材料。

| 指标 | 昨日 | 今日新增 | 累计 |
|---|---:|---:|---:|
| Li 测量记录 | 260 | 24 | 284 |
| Na 测量记录 | 540 | 66 | 606 |
| K 测量记录 | 298 | 125 | 423 |
| unknown supporting | 140 | 23 | 163 |
| 全部实测来源记录 | 1238 | 238 | 1476 |
| Li 独立核心 | 45 | 0 | 45/3000 |
| Na 独立核心 | 28 | 6 | 34/3000 |
| K 独立核心 | 16 | 0 | 16/3000 |
| 独立核心总数 | 89 | 6 | 95/9000 |
| 同试样配对原始实验 CIF | 0 | 0 | 0 |

累计 119 条 core 行、1357 条 supporting 行。数据文件： [conductivity-2026-12-28.csv](../data/verified/conductivity-2026-12-28.csv)。为使核验可复核，30 字段包含材料、试样、测点、分量、原始温度口径、测试条件、DOI、页/表/图定位、结构证据和限制。空值不是零，也不补填缺失条件。 [156个原图标记数字化复核附件](sse-digitization-audit-2026-12-28.md)。本批所有 CIF 均为 not_released，不宣称结构与电导测量已配对。

## 新增核心材料（6 种，12 条测量）
| 材料与相 | 来源与实测证据 | 代表值 S/cm |
|---|---|---:|
| Na2.88Sb0.88W0.12S3.7O0.3, cubic I-43m | [Takayanagi 2022](https://doi.org/10.2109/jcersj2.22017) Fig.5, Fig.2/Table1, nominal O substitution x=0.3; 7 measured markers | ~1.9e-3 at ~20°C |
| Na3.5ZrTi0.5Lu0.5Si2PO12, C2/c | [Zuo 2026](https://doi.org/10.1039/d5ee06594a) ME1 Fig.3/5 | 1.30e-3 RT |
| Na3.5Zr0.5Ti0.5Hf0.5Lu0.5Si2PO12, C2/c | same, ME2 | 9.4e-4 RT |
| Na3.6Zr0.5Ti0.5Hf0.4Lu0.5Ga0.1Si2PO12, C2/c | same, HE1 | 4.8e-4 RT |
| Na3.6Zr0.5Ti0.5Hf0.4Lu0.5Sc0.1Si2PO12, C2/c | same, HE2 | 4.2e-4 RT |
| Na5Y0.5Gd0.5Si4O12, N5 | [Nakashima 2026](https://doi.org/10.2109/jcersj2.26059) Table1 p785 / Fig.8b sintered disc single N5 | 1.7e-3 at 30°C |

Zuo 四种由原文 XRD/Rietveld 与元素分布支持单一可识别相（未见杂相）；名义组成不等于直接测得每个位点占据，RT 没补写 25°C，SI 下载返回 HTML，故具体成型压力/电极/频率/振幅仍空；核心接受是因为原文直接报告相、名义组成及总测量值，不意味着所有测试参数已经证实。Nakashima 的混合稀土 N5 单相与样品明确对应，表 1 未明确区分体相、晶界或总分量，按 unspecified；已有 Y 组成不再计数，Gd 正文接近单相且图 7 有残留 N9，全部 supporting。未见同核心组成重复。无相或只有玻璃/杂相迹象的样品不晋升。

## 批次构成与可复核要点
- **21 条初批**：He [2019](https://doi.org/10.1039/c9ra08900d) 10 个 Na3VS4 / P 替代样品温点，总电导但电子贡献不可忽略，unknown，绝不按 Na 纯离子量；Nasu [2022](https://doi.org/10.2109/jcersj2.22056) Na3NbS4 4 个玻璃/亚稳/正交对照，DC Na部分电子阻挡口径；[US20230238572A1](https://patents.google.com/patent/US20230238572A1/en) 4 个实测实例，排除冲突及杂相自动核心；Kang [2025](https://doi.org/10.1016/j.jpowsour.2025.236299) 2 个 KFSI:DMS / 交联样品；Kim [2024](https://doi.org/10.1016/j.ensm.2024.103618) 1 个 HT 单斜 KTaCl6，区别已发布 BM 立方。
- **22 条第二批**：Tsukazaki [2025](https://doi.org/10.5796/electrochemistry.25-71033) 2 个 Li 氧代 argyrodite；Hikima [2025](https://doi.org/10.5796/electrochemistry.25-71029) 5 个 Si/P/S/Cl Li 样品。Scholz [2021](https://doi.org/10.1039/D0TA11008F) 3 个 Na4P2S6 对照，[2022](https://doi.org/10.1021/acsenergylett.1c02815) 同三片样品均值升温前后 0.092 / 0.140 S/cm，β和γ相侧，约 580°C 但精确测点温度不清，**保留不同 phase-side ID，不把相变两侧当一条重复数据**，不将高温外推室温。Elmanzalawy [2022](https://doi.org/10.1021/acsaem.2c01485) 3 个 PEO/KBPh4 温点，Khudyshkina [2023](https://doi.org/10.1016/j.electacta.2023.142421) 7 个 polymer/ATFSI 配方温点，均为 unknown 总离子量，不计 Li/Na/K 单离子核心。
- **13 条氧氟化物 Li**：Aimi [2024](https://doi.org/10.1021/acs.chemmater.3c03288) Table1 六片不同 LiF 加料的总/体相 12 个数，保留密度与残留 LiF 影响；SI [25504722](https://doi.org/10.1021/acs.chemmater.3c03288.s001) 实际文件 SHA-256 5aae19c40b780324a2e9d02a8331bffbfcee636737976e61a8c0cb58392b43a6，未把 BVEL 结构当实测 CIF。Yajima [2026](https://doi.org/10.1021/jacs.6c08912) [作者公开资料](https://www.nagoya-u.ac.jp/researchinfo/result/upload_images/20260825_engg.pdf) 25°C [110] bulk 1.63e-2 S/cm, x=.61 名义组成；SI 测试条件中 x=.73(2) 的样品不能移植到 .61。原始 SI SHA-256 fb26a55db938f2a27de2a658c47d280d473d57c3fc7e68003de8a0d16b9ca3b5。结构和电导物理样品尚未证明同一，全部 supporting。增加 Li、减少 A 位名义空位与输运提高同时出现，不据此赋予单因因果。
- **96 条 K/混合载流候选支持**：Kong [2026](https://doi.org/10.1021/acs.nanolett.6c02640) [SI](https://doi.org/10.1021/acs.nanolett.6c02640.s001) Fig.S17 3 个名义组成 × 5 个烧结条件 × 最多 9 个温点，94/135 清晰实测标记，41 个重叠、弱标记或图例遮挡未纳入；实际 SI SHA-256 6854b6fe9fc5f1f250d713b51f92da7c1109df6ed3c6f87d9818f20e0f1612cc，双分辨率最大 0.0103 dex，保守图读约 ±0.05 dex（非实验误差），不从拟合线生成值。P2/P3 物相比例不明，全部 supporting，已发布 K0.59Mg0.53Sb0.47O2 1025°C 烧结样品 RT 1.01e-4 未重复，原 SI 补充其 400 MPa/24h/Ag/1–1e6Hz 测试方法。Ben Yahia [2024](https://doi.org/10.1021/acs.jpcc.4c01413) K2NaYCl6 / KNa2YCl6 2 条混合载流未确定，SI 实际文件 SHA-256 992992be6fb44334b1b5dcf93e3d186ac594f779ddadd15f705e60d7c3a7371d。
- **16 条 Na**：Takayanagi 2022 Fig.5 两个组各 7 真实标记，~20 至 −40°C，双分辨率最大0.00599 dex，保守图读 ±0.05 dex/±1°C，未纳入 25°C 表格外推或重叠 x=.1/.2。原 PDF SHA-256 d59c8f0b0275ad50a38ec4f8d2db5074f65f6febd56c3a49003347c17d32da56，氧替代 x=.3 一种新的独立核心。Na2MgP2S6 [2024](https://doi.org/10.1016/j.jallcom.2024.174692) / Na2MnP2S6 [2024](https://doi.org/10.1021/acs.jpcc.4c00311) 原始摘要各1，精确分量和试样未核，仅 supporting。Motohashi NaTaCl6 25°C 两个数未找到相应实测温点，暂不纳入。
- **30 条 Na 及 1 条 unknown**：Okada [2023](https://doi.org/10.5796/electrochemistry.23-00054) [SI](https://doi.org/10.50892/data.electrochemistry.23621142.v2), 4 组 × 5 Fig.7a 真实标记，双分辨率最大0.0258 dex/0.28°C，保守图读 ±0.05 dex/±1°C，20 条。NaCl 杂相，x=.9 占据和名义组成不一致，全部 supporting；未纳入 25°C 拟合值或未读标记。Zuo 2026 8 条（4 core、2 杂相对照、2 晶界分量）。NaTi2(PO4)3 [2024](https://doi.org/10.1016/j.mtcomm.2024.108900) 摘要2条，支持性质，但试样和分量待核。Zhang [2026](https://doi.org/10.1515/zkri-2025-0045) Li5CuSb(PO4)4 500°C 1.13e-5 是 bulk electrical conductivity，载流不分离，unknown；单晶结构与电测试样制备不一致，不配对。
- **28 条 K**：Tsurumi [1983](https://doi.org/10.2109/jcersj1950.91.1060_553) [原文 Fig.7](https://www.jstage.jst.go.jp/article/jcersj1950/91/1060/91_1060_553/_pdf/-char/en#page=5)，4 个化学分析组成，每组 7 个清晰实测标记；原图 180/360dpi 两套校准，最大差异0.00590dex/3.259K，保守图读 ±0.08 dex/±10K（不是实验误差）。从 log10(σT) 正确换为 σ=10^ordinate/T，保留 745–1020K 高温区间，单晶基面总电导；不存在精确共同温度。700°C Fig.8 比较可能由拟合取得，未纳入。粉末相场不等同每片电测单晶，K 归属为作者所述，全部 supporting。原文 SHA-256 321ed503ae03c65d77e30c74799e40c76a2b3cae8d3891a34ad35475ee593470。中等过量 K 的四组成离散最大值不等于已证明单一机制。
- **11 条 Na**：Nakashima [2026](https://doi.org/10.2109/jcersj2.26059) [原文](https://www.jstage.jst.go.jp/article/jcersj2/134/11/134_26059/_pdf/-char/en) Table1 逐行目视核对，原 PDF SHA-256 eaa618c2e77dd52ed177fc8211c8ee3d8c1996f8d953ac961ec088e214fcf689；Na5YSi4O12 4、Na5GdSi4O12 6、Na5Y0.5Gd0.5Si4O12 1，Gd MW80°C/900°C 烧结的 4.6e-4 特意保留表内 100°C 注记，而非 30°C。Au/N2、900–1050°C 6h、频率上限10MHz，原下限写法歧义而不填写。混合稀土 N5 一种新增核心，其他保留 supporting。

## 去重与结构边界
读取此前14份 canonical CSV，共1238条，逐份核对今日发布唯一测点 ID、DOI/样品/温度/分量，同时比较核心组成与相。唯一同试样、同近似温度、分量未指明的对照是 Scholz 2022 明确报告的 β→γ 前后两侧，保留两个相侧的原 ID 与不确定温度，绝不计作重复核心。其他新增 ID 与来源-试样-测点键不冲突；4 个专利源按 URL 而非虚造 DOI 区分。30 列一致，电导正值，明确摄氏—K 换算一致。旧源 Falah K0.405Bi0.865AsO4、NaLaF4、KNH2、Tashlanov KAl0.33W1.67O6 及 Gd2O3/KTFSI 已在 main，不再重复加入。此次仅新增正式 CSV、发布说明与图读复核附件、更新索引；保留历史记录。

Gemini Batch53 的独立回信 [069](dot-reply-069-2026-12-28.md) 已核验，工作簿新增 COD9012203（LiPON）参考结构但没有新增测量；原结构明确 bond-length inconsistency，相关 OBELiX 结构为代理。保留候选与参考，不计已配对，不发布未核验工作簿或受限附件。目标仍为实测独立材料 Li/Na/K 各3000；K 多温点总量增大而独立核心未增，后续尤其优先寻找 K 的原始相纯组成及实测证据，不能用更多温点凑数。
