# Na-ion structure–conductivity pairs / 钠离子结构—电导率配对

2026-12-30 更新：**29 个相/来源级配对条目，26 个不同名义化学式**（同化学式不同物相或文献不合并）。共4份未改动COD原始CIF、2份未改动作者SI原始CIF、23份实验精修参数重建。**严格同一物理电导率试样的原始实验 CIF：0。** 不把母体替换、计算结构、掺杂代理或杂相宏观测量伪装成匹配结构。

- [pairs.csv](pairs.csv)：29条配对、CIF路径与SHA256、两种温度口径、测量分量和条件、DOI、原文定位、匹配等级及局限。公式字段为原文**名义样品标签**，对照 CIF 内精修实际组成；不可用名义式替换精修占据。
- [structure_qc.json](structure_qc.json)：29份结构的读取、显式对称展开、晶胞元素统计、最近不同位置周期距离、哈希；新增9份用 Gemmi 0.7.5 独立核验，混合位点保留重叠元素并检查总占据，不把格式通过当同一试样认证。
- 29条全部为 `canonical_alias`，对应[正式数据](../../verified/README.md)的唯一测点，不额外计测量数量；单个锚点不证明整条变温序列相不变。
- `same_article_phase_not_same_specimen`：同文献的相/来源配对，不能证明同一物理件；`same_article_phase_reference_different_temperature`：同文献同相参考但温度不同；`cross_article_same_phase_reference`：跨文献同相参考。具体杂相、温度和样品差异见 CSV 最后一列。
- 对实验 CIF 重建，仅使用已报告的晶格、坐标、占据和空间群等事实；不复制受限反射数据、论文图表或猜测缺失参数，保留来源和变化说明。COD 原始字节不动，含公有领域声明。

| 配对 ID | 名义化学式 | 电导率温度 K / 原文口径 | 电导率 S/cm | 分量 | 结构 | 类型 |
|---|---|---|---:|---|---|---|
| NA-PAIR-0001 | Na3OBr | 303.5 | 1.4e-8 | unspecified | [CIF](cifs/COD_4350837_Na3OBr_300K.cif) | 原始COD |
| NA-PAIR-0002 | Na4OI2 | 303.5 | 1.6e-8 | unspecified | [CIF](cifs/Zhu2016_Na4OI2_300K_Table1_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0003 | Na3SbSe4 | room temperature (numeric T of exact scalar not reported) | 8.5e-4 | total | [CIF](cifs/COD_7222865_Na3SbSe4.cif) | 原始COD |
| NA-PAIR-0004 | Na9Al(MoO4)6 | 573 | 1.52e-3 | dc_plateau | [CIF](cifs/COD_4002866_Na9AlMo6O24_293K.cif) | 原始COD |
| NA-PAIR-0005 | Na3SbS4 | 298.15 | 3e-3 | total | [CIF](cifs/Zhang2016_Na2p8SbS4_RT_Table1_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0006 | Na2.88Sb0.88W0.12S3.7O0.3 | 293.15 | 0.0019 | total | [CIF](cifs/Takayanagi2022_Na2p88Sb0p88W0p12S3p7O0p3_Table1_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0007 | Na4P2S6 | room temperature (numeric not supplied for these scalar summaries) | 7e-7 | bulk (author attributed) | [CIF](cifs/Scholz2021_alpha_Na4P2S6_20C_powder_TableB1B2.cif) | 精修参数重建 |
| NA-PAIR-0008 | Na2HfCl6 | 298.15 | 2e-05 | unspecified | [CIF](cifs/Lin2024_Na2HfCl6_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0009 | NaTaCl6 | 298.15 | 2.6e-05 | unspecified | [CIF](cifs/Lin2024_NaTaCl6_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0010 | Na3SbS4 | 296.15 | 0.00026 | total | [CIF](cifs/COD_4518779_Gamo2021_Na3SbS4_raw.cif) | 原始COD |
| NA-PAIR-0011 | Na2.88Sb0.88W0.12S4 | 298.15 | 3.2e-2 | total | [CIF](cifs/Hayashi2019_Na2p922Sb0p922W0p078S4_TableS1_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0012 | Na3SbS4 | 298.15 | 2.1e-3 | total | [CIF](cifs/Hayashi2019_Na3SbS4_TableS2_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0013 | Na4SnSe4 | 323.15 | 2.5e-8 | unspecified | [CIF](cifs/Kamm2024_Na4SnSe4_tI216_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0014 | Na4SiTe4 | 323.15 | 2.3e-7 | total | [CIF](cifs/Kamm2024_Na4SiTe4_TableC1C2_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0015 | Na10Si2Te9 | 323.15 | 3.9e-7 | total | [CIF](cifs/Kamm2024_Na10Si2Te9_TableC6C7_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0016 | Na11Sn2PSe12 | 298 | 2.15e-3 | total | [CIF](cifs/Yu2019_Na11Sn2PSe12_TableS1S2_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0017 | Na3HfMgP3O12 | 294 | 2.40213e-06 | total | [CIF](cifs/Wang2023_HFMG_Table7_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0018 | Na3Zr1.5Mg0.5SiP2O12 | 298.35 | 5.03887e-05 | total | [CIF](cifs/Wang2023_ZR1P5MG0P5_Table5_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0019 | Na3ScInP3O12 | 294.83 | 4.60586e-05 | total | [CIF](cifs/Wang2023_SCIN_Table8_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0020 | Na3ScYP3O12 | 294.04 | 3.45766e-06 | total | [CIF](cifs/Wang2023_SCY_Table9_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0021 | Na5AlS4 | 298.15 | 1.68e-7 | total | [CIF](cifs/Harm2020_Na5AlS4_CCDC1980422_raw.cif) | 原始作者SI |
| NA-PAIR-0022 | Na4SiS4 | 298.15 | 1.64e-7 | one_resolved_material_arc | [CIF](cifs/Harm2020_Na4SiS4_CCDC1980423_superstructure_raw.cif) | 原始作者SI |
| NA-PAIR-0023 | Na3SbS3 | 325 | 1e-9 | total | [CIF](cifs/Pompe2013_Na3SbS3_123K_Table2_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0024 | Na2CuP1.5As0.5O7 | 623.15 | 2.28e-5 | total | [CIF](cifs/Alqarni2020_Na2CuP1p5As0p5O7_298K_Tables2-3_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0025 | Na19Si13P25 | 298.15 | 2.9000e-6 | total | [CIF](cifs/Haffner2018_T3_Na19Si13P25_TableS1_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0026 | Na23Si28P45 | 298.15 | 3.9811e-8 | total | [CIF](cifs/Haffner2018_T3T4_Na23Si28P45_TableS3_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0027 | Na23Si37P57 | 298.15 | 3.7000e-6 | total | [CIF](cifs/Haffner2018_T4T4_Na23Si37P57_TableS4_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0028 | NaSi2P3 (LT) | 298.15 | 1.0000e-5 | total | [CIF](cifs/Haffner2018_LT_NaSi2P3_TableS5_reconstructed.cif) | 精修参数重建 |
| NA-PAIR-0029 | NaSi2P3 (HT) | 298.15 | 4.0000e-4 | total | [CIF](cifs/Haffner2018_HT_NaSi2P3_TableS6_reconstructed.cif) | 精修参数重建 |

## 2026-12-30 新增配对的证据与边界

- Harm 2020 [DOI](https://doi.org/10.3389/fchem.2020.00090)，原始 [SI ZIP](https://pmc-oa-opendata.s3.amazonaws.com/PMC7040025.1/Data_Sheet_1.zip)，CC BY 4.0。Na5AlS4 (CCDC1980422) 和 Na4SiS4 三倍超结构 (CCDC1980423) 原始字节、CRLF 保留，SHA-256 核实；CIF 标298 K、SI 标295 K。电测是作者多试样平均而非同一物理件。Na9AlSiS8文件名与实际占据 Na8.37Si2S8 不符，未用于配对。
- Pompe 2013 [DOI](https://doi.org/10.1002/zaac.201200511)：Table1/2 123 K 单晶立方 Na3SbS3；RT 粉末 XRD 验证电测前驱体相，325 K 总电导。不同温度与物理试样，不外推570 K。
- Alqarni 2020 [DOI](https://doi.org/10.3390/pr8030305) CC BY 4.0：用 Tables2–3 298(2) K Rietveld 数据，与 Table4 距离一致；P/As 混合占据0.75/0.25。Table1 与 Table2 体积冲突，烧结温度550/610°C冲突，均明示；350°C 电测材料相/来源级，不能证明同件。
- Haffner/Hatz 2018 [DOI](https://doi.org/10.1002/anie.201801405)，[作者学位论文原文及SI](https://edoc.ub.uni-muenchen.de/28998/1/Hatz_Anna-Katharina.pdf#page=105)：Table1、S1/S3/S4/S5/S6 重建 Na19Si13P25、Na23Si28P45、Na23Si37P57、LT/HT-NaSi2P3。I41/a 和 I41/acd 采用原点选择2，经全部 Wyckoff 多重度和占据统计校验。原始CIF号段1816420–1816425未逐份取得，不猜编号。T4T4、LT、HT 的部分占据Na位最短距离分别约1.742、1.234、1.181 Å；这是原文无序分裂占据模型，不能把所有Na位同时填满或当成一个物理有序结构。T3T3 混合导体（tᵢ=0.6507）不纳入纯Na配对。HT 最佳样品25°C总电导4e-4 S/cm，800°C是烧结条件，体相未分离。各单晶与EIS压片或组平均均不是同一物理件。

## 2026-12-29 配对的证据与边界

- Zhang 2016 Table1 [DOI](https://doi.org/10.1002/advs.201600089)：名义 Na3SbS4、精修 Na2.8SbS4，粉末衍射与冷压 EIS 片不证实同件；CC BY 4.0。
- Takayanagi 2022 [DOI](https://doi.org/10.2109/jcersj2.22017)：Table1 x=0.3 的 Sb/W、S/O混合占据为作者约束模型，8c 对称要求 x=y=z，按原表精度一致处理，CC BY 4.0。
- Scholz 2021 [DOI](https://doi.org/10.1039/D0TA11008F)：作者学位论文 Appendix B.2.2 Tables B1/B2（20°C），alpha 粉末模型；两片固相合成样品均值，不是某一压片。
- Lin 2024 [DOI](https://doi.org/10.1038/s41563-024-02011-x)：Na2HfCl6、NaTaCl6 两个原文晶相，SI Tables1–4+实际25°C标记，分量按 unspecified。非氧卤化物无定形结构。
- [Gamo 2021 COD4518779](https://www.crystallography.net/cod/4518779.html) 原始COD与作者SI 中未掺杂晶相坐标、占据及晶胞一致；不发布虚元素 M 的掺杂样品代理。
- Hayashi 2019 [DOI](https://doi.org/10.1038/s41467-019-13178-2)：本批取得真实 SI Tables1–2，确认 Na2.922Sb0.922W0.078S4 是名义 Na2.88Sb0.88W0.12S4 的原文精修模型；作者解释实验衍射估计与 RBS 不同，不把重建占据改成名义式。12h 制备与电导率匹配，未认证同件。未掺杂原文精修另配。
- Kamm 2024 [DOI](https://doi.org/10.1021/acs.chemmater.4c00670)：Na4SnSe4 原 CCDC 2332097 [SI源](https://ndownloader.figshare.com/files/46382736)，原始文件含 CC BY-NC 4.0，保留源链接而非再托管，独立重建坐标和晶胞并验证216个位置。50°C EIS 与 296K 结构不同温度。Na4SiTe4、Na10Si2Te9 来自[作者论文](https://epub.uni-regensburg.de/59805/1/Dissertation.pdf) Appendix C1/C2、C6/C7 293K，DOI [10.1039/D4DT01717J](https://doi.org/10.1039/D4DT01717J)，保留占据的原文约束与 Pna21 反演孪晶不确定性。
- Yu 2019 [DOI](https://doi.org/10.1016/j.ensm.2018.11.027)、[实际 SI](https://ars.els-cdn.com/content/image/1-s2.0-S2405829718311462-mmc1.docx) Tables S1/S2。SI a=14.252、c=28.41 Å 与 V=5770 Å³ 一致，正文 a=13.252 矛盾；使用 SI 并记录差异，I41/acd 原点选择2。名义化学式、精修组成及ICP不同；同纸同相的单晶与电测片，不是同物理件。
- Wang 2023 [DOI](https://doi.org/10.1038/s41467-023-40669-0)、[官方 SI](https://pmc-oa-opendata.s3.amazonaws.com/PMC10457403.1/41467_2023_40669_MOESM1_ESM.pdf)、[源数据](https://pmc-oa-opendata.s3.amazonaws.com/PMC10457403.1/41467_2023_40669_MOESM3_ESM.xlsx)，CC BY 4.0。Tables5/7/8/9未列杂相，R-3c 36操作、Z6；从每式占据数转为晶位占据（乘 Z/多重度），原文约束 Si/P 非独立实测，保留原数值不作额外电荷调整。确切衍射T未标，未证明同件。杂相 HfZr/HfSc/HfCa/HfMgSiP2/Sc 掺杂样品均暂不列入配对。

## 暂缓关联
- Fu 2024 Na–La–Zr–Cl：原始补表已取得，但按其打印占据直接展开计量与电荷不一致，需实际精修模型。数据可独立使用；不生成修改占据的“匹配”CIF。
- Na3PS4 COD7229733 600K 立方不能冒充室温玻璃陶瓷；COD7229732 300K 四方不能冒充特殊缺陷 III 相。
- Sebti 2022 多相 Na–Y–Zr–Cl 不把试样宏观电导率赋给一个纯相 CIF。
- Na1.5La1.5TeO6 晶格参数不匹配原文；Na5SmSi4O12 SI 占据不吻合，待原作者模型。HT-Na8SnP4 CSD2311919 原始参考含 3.31 wt% Na10Sn2P6 的电测试样，单相本征配对未成立。
- 首批四条来源、估读校准和边界保留于 [2026-12-28 初始发布版本](https://github.com/northkd/gemini-dot--/blob/a2919a7a78768a11cb1bb250ce72fa8d431d6868/data/structure-conductivity-pairs/Na/README.md)。

重建结构的开放许可来源见各行/文件，其中 CC BY 4.0 的资料：[许可证](https://creativecommons.org/licenses/by/4.0/)。
