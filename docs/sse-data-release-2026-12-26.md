# 离子电导率数据发布｜2026-12-26（北京时间）

## 发布结果

本批新增 **220 条实测来源记录（8 core、212 supporting）**，累计 **1137 条（102 core 测量点、1035 supporting 测量点）**。新增独立核心材料 8 种（Li 6、Na 2），累计 84 种；已接受同测量试样配对原始实验 CIF 仍为 **0**。

| 迁移离子 | 新增测量点 | 累计测量点 | 新增独立核心材料 | 累计独立核心材料 / 目标 |
|---|---:|---:|---:|---:|
| Li | 61 | 256 | 6 | 44 / 3000 |
| Na | 102 | 471 | 2 | 24 / 3000 |
| K | 37 | 280 | 0 | 16 / 3000 |
| 未确定或混合载流子 | 20 | 130 | 0 | 不计 |
| 合计 | 220 | 1137 | 8 | 84 / 9000 |

[本批 CSV](../data/verified/conductivity-2026-12-26.csv) · [历次发布](../data/verified/README.md)。实测证据与材料计数分账：温度、同相重复制备、拟合、同文重复与不同导电分量不算新材料；无 CIF 可以发布，但不作已配对的数据集。

## 8 个独立核心材料

| 名义组成 | 相/样品 | 实测温度 | 总电导率（S/cm） | 来源 |
|---|---|---:|---:|---|
| Li6La3Zr0.5Nb0.5Ta0.5Hf0.5O12 | Ia-3d；母体 | 约20°C | 1.7e-4 | [Li 等 Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC12869479/) |
| Li6La2.99Sm0.01Zr0.5Nb0.5Ta0.5Hf0.5O12 | Ia-3d；Sm 0.01 | 约20°C | 1.6e-4 | 同上 |
| Li6La3Sn0.5Nb0.5Ta0.5Hf0.5O12 | Ia-3d；MS1 | 25°C | 8.54e-5 | [Zimmermann 等 Table 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC12142435/) |
| Li6.5La3Zr0.5Sn0.5Ta0.5Hf0.5O12 | Ia-3d；MS2 | 25°C | 1.75e-4 | 同上 |
| Li6.5La3Zr0.5Nb0.5Sn0.5Hf0.5O12 | Ia-3d；MS3 | 25°C | 2.12e-4 | 同上 |
| Li6La3Zr0.5Nb0.5Ta0.5Sn0.5O12 | Ia-3d；MS4 | 25°C | 9.38e-5 | 同上 |
| Na10.3Sn1.3P1.7S12 | Na11Sn2PS12 型；HT300 | 25°C | 1.1e-4 | [Tsuji 等 Table 1](https://www.jstage.jst.go.jp/article/jcersj2/129/6/129_21010/_pdf) |
| Na11Sn2PS12 | Na11Sn2PS12 型；480°C 烧结 | 25°C | 1.1e-3 | 同文 Table 2 |

上述 Li 石榴石按名义式与无可辨识杂相的 XRD 证据计数，不声称 Li/O 实测占位；Li 研究中其它四个配方因杂相或电荷补偿未确定保留 supporting，Sr2+ 替 La3+ 时固定其余名义组分造成正电不足，不能直接解释为新增 Li 空位。Zimmermann 双步 DS 与单步 MS 同一配方分别记录；仅 MS 四个相纯样品入 core，DS 四个作为工艺对照。Na10.3Sn1.3P1.7S12 的 HT400 杂相样品不升级，Na11Sn2PS12 已有 supporting ID 现在用同一材料 ID 接纳相纯实测，不重复计新 ID。所有均无匹配的已发布原始 CIF。

## 支持性数据来源与科学边界

- 18 条 LATP： [Liu 等 2016 Table 1](https://doi.org/10.1186/s11671-016-1768-z) 6 条（蒸发温度不是测量温度，室温数值未明确），[Kotobuki/Koishi 2019 Table 3](https://doi.org/10.1080/21870764.2019.1652971) 12 条；分开体相/总电导率与前驱体/烧结条件。
- 29 条：[Kotobuki 等 LAGP](https://doi.org/10.1080/21870764.2019.1693680) 18 条不同烧结温度的 bulk/GB-effective/total；[Pandit 等 Y-NZSP](https://doi.org/10.1016/j.cej.2023.144509) 3 条；[Tamura 等 2007 Fig. 10](https://sensors.myu-group.co.jp/sm_pdf/SM688.pdf#page=12) 8 条玻璃近似图读。玻璃及杂相记录不作单相结构基准。
- 39 条 Na 含锗磷酸盐玻璃/玻璃陶瓷：[Zhang 等 2009 Table 2](https://doi.org/10.1016/j.jallcom.2008.12.106) 23 条，[Gandi 等 2018 Table 4](https://doi.org/10.1111/jace.15103) 4 条（保留原名义式；未核定电荷平衡），[Marijan 等 2024 Table 1/§3.2.3](https://doi.org/10.3390/ma17020306) 5 条玻璃陶瓷，[Foucaud 等 2022 Table 3](https://doi.org/10.3390/nano12020240) 7 条（干 N₂ 30°C；95% RH 的 H+ 电导不纳入）。Marijan 母体 393 K 1.81e-7 S/cm 暂留，先核对其与 [Sklepić 2021](https://doi.org/10.1021/acs.jpcc.1c00072) 是否为同一实测。
- 5 条 [Shao 2022 Fig. 4](https://doi.org/10.1002/anie.202200606) K3-xSb1-xWxS4；x=.08 的 40°C 与既有 20°C 点同试样，另四配方不自动升级相纯。22 条 [Khoshkalam 等 KMS 专利 Fig.6–7](https://patents.google.com/patent/WO2024194396A1/en) 图读近似（相关论文 [DOI](https://doi.org/10.1002/adem.202302231)）；log(σT) 按 Kelvin 除 T 换算，已有25/300°C干N₂点排除；空气高湿的4条载流子未分离归 unknown，绝不当纯 K。
- 20 条玻璃：[Fu/Ohara EP1088796B1 实验例 Table 1–2](https://data.epo.org/publication-server/rest/v1.2/patents/EP1088796NWB1/document.pdf#page=6) 13 条（Cr/Fe 配方2条 unknown），[Mošner 2022 Tables 1/3](https://doi.org/10.3390/coatings12111626) 7 条。专利明确标注为原始实测来源，不等于同行评议。
- 20 条含氟磷酸盐玻璃：[Keshri 2020 Table 1](https://doi.org/10.1016/j.matlet.2020.127763) 8 条未分离电子贡献归 unknown；[Le 2020 Table 2](https://doi.org/10.1111/jace.17150) 12 条按 log10(σ) 换算。氟化影响取决于 AlF3/SO3 配方和测量温度；玻璃不提供晶态 Na 位点/瓶颈的直接证据。Keshri 高温第二弧不是晶体晶界。
- 20 条高熵 Li 石榴石与 Na 硫化物：Li 6、Zimmermann 8（其中6条 Li core），[Feng 2026 Fig.2a](https://doi.org/10.1039/d5sc09154c) 6 条 W/Cl/母体对照，室温数值未明确、工艺 SI 未核定故仅 supporting；Na3SbS4 母体沿用已有材料身份。
- 37 条 [Tsuji 2020 Table 2](https://doi.org/10.2109/jcersj2.20089) 17 条：Cl 掺杂与热压/冷压分开；[Motohashi 2022 Table 3](https://doi.org/10.5796/electrochemistry.22-00037) 9 条 Na2S–In2S3 玻璃/晶相；[Tsuji 2021 Tables 1–2](https://doi.org/10.2109/jcersj2.21010) 8 条（2 core）；[Padberg 2022 §2/3.1 Fig.1](https://doi.org/10.3390/cryst12101359) 3 条 KTP/KTA/RKTP 强场 c 轴 DC，非低场 EIS，测量温度未明，Rb/K 混合样品归 unknown。
- [Motohashi 2024 Fig.4](https://doi.org/10.1021/acs.chemmater.4c02104) 1 条 Na2.25TaCl4.75O1.25 在25°C的2.5e-3 S/cm；非晶基体含 NaCl/Ta2O5 纳米颗粒而非单晶相，保持 supporting。报告的91–95%密度是系列范围，不挪给单样品。
- 本次17:00新增 [日本原始专利 JP7224617B2 Table 3 第28页](https://patentimages.storage.googleapis.com/85/a9/da/1e42e1adaf15e6/JP7224617B2.pdf#page=28) 9 条：K2TeNi2O6、K2TeNiMgO6、K2TeCoNiO6 5条（Ni/Co可能存在电子输运，归 unknown）；K0.72In0.72Sn0.28O2、K0.8Sn0.6Zn0.4O2 比较样品4条（按作者 K 归属，保留来源、比较试样关系未定）。原表单位 **S/m**，全部除100换算；K2TeCoNiO6 500K 仅有 >3.2 S/m 下界，未填成精确值。ICP 的 K:Te 偏离名义值，且原文对 Example 6 未列 Table 1 空间群，不用另一例的相代替；不计核心。另查 [Ghoudi 2026 KZr2P3O12](https://doi.org/10.1016/j.jssc.2026.126048) 单相 R-3c 但仅公开摘要，无准确电导率标量；[Guo 2026 β-KNCZ](https://doi.org/10.1021/acsaem.6c02679) 摘要数值可见但实际配方/相、方法与补充表尚待核实，暂不新增。

## 核验

读取 main 所有12份旧 CSV（917条）和本日12份候选提取批次，排查唯一测量 ID、材料/试样/温度/分量及同源重复；今日212条预审通过候选去掉1条待查母玻璃，加上17:00的9条精确专利表值，最终220。全部30个字段，必要字段完整、σ>0、摄氏与开尔文一致；29条数值温度未确认留空，未由“室温”补造。所有新记录均为 not_released CIF 状态；未获得可发布的原始试样配对CIF。不将 Gemini 的索引或代理结构作为实验真值。

Gemini Batch45 已独立确认427个精确点ID匹配、272个启发式映射降为候选、12份代理CIF文件SHA-256一致，回复 [061](dot-reply-061-2026-12-26.md)；其1516个工作簿测量点与Batch44相同，因此不因工作簿整理而增加本次main计数。下一步优先补K/Na相明确材料，继续验证原文/SI及真实CIF与实测样品关联。
