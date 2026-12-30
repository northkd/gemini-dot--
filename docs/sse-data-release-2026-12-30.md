# 2026-12-30 17:00 实测数据与Na结构配对发布

本批为 Dot 独立原始文献及来源复核，包含550条新增的实际测量来源记录（含作者明确报告的真实样品测量汇总、以测量数据换算的电导率和图中实际标记估读）。未从拟合曲线生成假测量点，未把载流未分离的数据归为纯Li/Na/K。21组原始来源（20个DOI与1件专利）。其中262条core、288条supporting；历史撤回2条supporting，累积664条core、2166条supporting。独立材料按组成+经证据区分的物相统计。

| 指标 | 此前 | 新增 | 撤回 | 当前 |
|---|---:|---:|---:|---:|
| Li测量记录 | 328 | 123 | 0 | 451 |
| Na测量记录 | 1229 | 302 | 2 | 1529 |
| K测量记录 | 562 | 84 | 0 | 646 |
| unknown | 163 | 41 | 0 | 204 |
| 全部记录 | 2282 | 550 | 2 | **2830** |
| 独立Li核心 | 51 | 2 | 0 | **53/3000** |
| 独立Na核心 | 64 | 13 | 0 | **77/3000** |
| 独立K核心 | 17 | 8 | 0 | **25/3000** |
| 独立核心合计 | 132 | 23 | 0 | **155/9000** |
| Na相/来源级结构配对 | 20 | 9 | 0 | **29** |
| 严格同一物理EIS试样原始CIF | 0 | 0 | 0 | **0** |

## 下载
- [conductivity-2026-12-30-part01.csv (59条)](../data/verified/conductivity-2026-12-30-part01.csv)
- [conductivity-2026-12-30-part02.csv (65条)](../data/verified/conductivity-2026-12-30-part02.csv)
- [conductivity-2026-12-30-part03.csv (68条)](../data/verified/conductivity-2026-12-30-part03.csv)
- [conductivity-2026-12-30-part04.csv (58条)](../data/verified/conductivity-2026-12-30-part04.csv)
- [conductivity-2026-12-30-part05.csv (48条)](../data/verified/conductivity-2026-12-30-part05.csv)
- [conductivity-2026-12-30-part06.csv (50条)](../data/verified/conductivity-2026-12-30-part06.csv)
- [conductivity-2026-12-30-part07.csv (52条)](../data/verified/conductivity-2026-12-30-part07.csv)
- [conductivity-2026-12-30-part08.csv (54条)](../data/verified/conductivity-2026-12-30-part08.csv)
- [conductivity-2026-12-30-part09.csv (60条)](../data/verified/conductivity-2026-12-30-part09.csv)
- [conductivity-2026-12-30-part10.csv (36条)](../data/verified/conductivity-2026-12-30-part10.csv)

[数据合并口径](../data/verified/README.md) · [来源与数字化审计](sse-digitization-audit-2026-12-30.md) · [Na配对索引](../data/structure-conductivity-pairs/Na/pairs.csv) · [结构QC与限制](../data/structure-conductivity-pairs/Na/README.md)。

29个配对条目包含26个不同名义化学式；4份原始COD、2份原始作者SI、23份实验精修重建。新增9个配对中，两份Harm原始作者SI锚点已在历史CSV中，不新增测量或材料；7个按公开实验事实重建，非原始数据库文件。HT/LT-NaSi2P3 物相不同，CIF的部分占据Na位需显式处理无序，不能满占位。所有配对行引用唯一正式测点，不重复计量。

## 新独立核心材料（23种；代表实测数据，不保证统一温度、分量或最佳值）
| 载流 | 名义材料/物相 | T(K) | S/cm | 分量 | 测点ID |
|---|---|---:|---:|---|---|
| K | K2.7Mg0.15PO4 | 573.15 | 0.002 | total | MP-BURMAKIN13-MG-0P15-FIG2-300C |
| K | K2.6Mg0.2PO4 | 573.15 | 0.0022 | total | MP-BURMAKIN13-MG-0P2-FIG2-300C |
| K | K2.5Mg0.25PO4 | 573.15 | 0.0022 | total | MP-BURMAKIN13-MG-0P25-FIG2-300C |
| K | K2.4Mg0.3PO4 | 573.15 | 0.00057 | total | MP-BURMAKIN13-MG-0P3-FIG2-300C |
| K | K2.7Zn0.15PO4 | 573.15 | 0.0051 | total | MP-BURMAKIN13-ZN-0P15-FIG2-300C |
| K | K2.5Zn0.25PO4 | 573.15 | 0.0056 | total | MP-BURMAKIN13-ZN-0P25-FIG2-300C |
| K | K2.4Zn0.3PO4 | 573.15 | 0.004 | total | MP-BURMAKIN13-ZN-0P3-FIG2-300C |
| K | K2.6Zn0.2PO4 | 573.9 | 0.0059 | total | MP-BURMAKIN13-ZN-0P2-FIG3-P7 |
| Na | Na3SbS3 | 325 | 1e-9 | total | MP-POMPE13-NA3SBS3-325K-TOTAL |
| Na | Na2CuP1.5As0.5O7 | 533.15 | 3.5e-6 | total | MP-ALQARNI20-NA2CUP1P5AS0P5O7-260C-TOTAL |
| Na | Na9Mn3(P2O7)4F | 477.06 | 9.672e-08 | bulk | MP-LI25-NA9MN3P8O28F-FIG9B-P11-BULK |
| Na | Na2Co2(MoO4)3 | 693 | 7.98e-7 | bulk | MP-NASRI18-NA2CO2MO3O12-D66-693K-BULK |
| Na | Na2CoPAsO7 | 375.99 | 6.22e-07 | bulk | MP-ISSAOUI19-NA2COPASO7-D90-375.99K-FIG5C |
| Na | Na2CoP1.5As0.5O7 | 403.01 | 1.23e-06 | bulk | MP-ISSAOUI19-NA2COP1P5AS0P5O7-D94-403.01K-FIG5B |
| Na | Na2CoP2O7 | 542.98 | 8.52e-07 | bulk | MP-ISSAOUI19-NA2COP2O7-D87-542.98K-FIG5A |
| Na | Na19Si13P25 | 298.15 | 2.9000e-6 | total | MP-HAFFNER18-T3-400C-GROUP-25C-TOTAL |
| Na | Na23Si28P45 | 298.15 | 3.9811e-8 | total | MP-HAFFNER18-T3T4-400C-GROUP-25C-TOTAL |
| Na | Na23Si37P57 | 298.15 | 1.1176e-6 | total | MP-HAFFNER18-T4T4-400C-GROUP-25C-TOTAL |
| Na | NaSi2P3 (LT) | 298.15 | 3.2903e-6 | total | MP-HAFFNER18-LT-800C-GROUP-25C-TOTAL |
| Na | NaSi2P3 (HT) | 298.15 | 1.1536e-4 | total | MP-HAFFNER18-HT-800C-GROUP-25C-TOTAL |
| Na | Na2CaP2O7 | 473.15 | 5.348e-08 | bulk | MP-HAFIDI13-NA2CAP2O7-200C-BULK |
| Li | LiFeP2O7 | 473.09 | 5.632e-9 | bulk | MP-VITINS00-LIFEP2O7-H-FIG5-11 |
| Li | LiScP2O7 | 508.04 | 3.031e-8 | bulk | MP-VITINS00-LISCP2O7-C-FIG5-15 |

## 来源分布
| 文献/专利 | 载流 | 新记录 | core行 | 首个定位 |
|---|---|---:|---:|---|
| [10.1002/anie.201801405](https://doi.org/10.1002/anie.201801405) | Na 60, unknown 10 | 70 | 60 | Fig.7 black and discussion reported value; Fig.S57 green |
| [10.1002/zaac.201200511](https://doi.org/10.1002/zaac.201200511) | Na 26 | 26 | 1 | p. 299 Impedance Measurement; Fig. 6 |
| [10.1007/s100080050012](https://doi.org/10.1007/s100080050012) | Li 33, Na 4 | 37 | 33 | Fig.5 actual heating marker native (512,594); Table 5 density and Ea range; experimental methods |
| [10.1007/s10832-018-0162-x](https://doi.org/10.1007/s10832-018-0162-x) | Na 9 | 9 | 0 | Fig.7 measured grain conductivity marker (871,586); Fig.4 and Fig.6 temperature and grain arc |
| [10.1007/s10870-012-0340-7](https://doi.org/10.1007/s10870-012-0340-7) | K 2 | 2 | 0 | Ionic Conductivity pp. 944–946; Fig. 5–6; author endpoints |
| [10.1007/s11581-025-06087-6](https://doi.org/10.1007/s11581-025-06087-6) | unknown 11 | 11 | 0 | Table 4 R at 473 K; Fig. 7; methods |
| [10.1007/s42452-019-1540-y](https://doi.org/10.1007/s42452-019-1540-y) | Na 46 | 46 | 46 | Fig. 5c blue open square at PDF x=160.274, y=388.198 pt |
| [10.1016/j.arabjc.2011.01.028](https://doi.org/10.1016/j.arabjc.2011.01.028) | Na 22 | 22 | 22 | Table 1 R1 at 200 C; sections 2.1-2.2, 3.2.1, 3.4; Table 4; Fig. 5 |
| [10.1016/j.jssc.2019.121058](https://doi.org/10.1016/j.jssc.2019.121058) | Na 5 | 5 | 5 | Original abstract 240 °C; same-author chapter DOI 10.5772/intechopen.102322 section 2.2 Table 1 sigma (not sigma_d) |
| [10.1016/j.jssc.2019.121143](https://doi.org/10.1016/j.jssc.2019.121143) | K 4 | 4 | 0 | Fig.5a measured Nyquist spectrum 643 K; §2.2 and §3 |
| [10.1016/j.ssi.2025.116924](https://doi.org/10.1016/j.ssi.2025.116924) | Li 73 | 73 | 0 | Fig. 1b p3 PDF, total actual vector marker draw-order 24; center 383.36104,137.39364 pt |
| [10.1016/S0925-8388(02)00046-4](https://doi.org/10.1016/S0925-8388(02)00046-4) | Na 42 | 42 | 0 | Fig. 2 p. 96 discrete measured open-circle marker (selected 22); §2.3 measurement; source figure https://file1.lookchem.com/html/freearticle/2022081611/8117615/img_02.png |
| [10.1021/acs.chemmater.8b00179](https://doi.org/10.1021/acs.chemmater.8b00179) | Na 2 | 2 | 0 | Results §Na-Ion Conductivity; Figure 3b; Conclusions |
| [10.1039/d4dt03027c](https://doi.org/10.1039/d4dt03027c) | Na 33 | 33 | 33 | HAL author manuscript Fig. 9b printed p.25 (PDF p.26), bulk, marker 1 descending T; §3.4; Experimental pp.5–6 |
| [10.1039/d6ta03003c](https://doi.org/10.1039/d6ta03003c) | Li 17 | 17 | 0 | Fig. 3b; Fig. 3a explicit T=240 K; p.42456; impedance spectroscopy |
| [10.1149/1.2132895](https://doi.org/10.1149/1.2132895) | K 3, Na 9 | 12 | 0 | NASA TM X-71753 (1975), Fig. 4 curve 3, actual circle marker 1 (from left); 817.5,1414 px at 180 dpi; PDF p26 |
| [10.18500/1608-4039-2013-13-1-19-22](https://doi.org/10.18500/1608-4039-2013-13-1-19-22) | K 75 | 75 | 42 | Fig. 2a p21, curve 1, marker centre crop (416,460); nominal isotherm 300°C |
| [10.3390/pr8030305](https://doi.org/10.3390/pr8030305) | Na 5 | 5 | 5 | Table 7 sigma (not sigma_d); section 3.6 |
| [10.3906/kim-1801-89](https://doi.org/10.3906/kim-1801-89) | Na 15 | 15 | 15 | Fig. 8 p.1259 measured marker at embedded image x=96,y=437 px; density 66% |
| [10.5796/electrochemistry.22-00037](https://doi.org/10.5796/electrochemistry.22-00037) | Na 24 | 24 | 0 | Fig. 3b p. 4, X75-MM, plotted marker 1 (high-to-low T among retained marks); Sections 2.1–2.3; Table 3 density and Ea |
| [WO2025070256A1](https://patentimages.storage.googleapis.com/3d/e1/de/781e7f4bc0d5b9/WO2025070256A1.pdf#page=15) | unknown 20 | 20 | 0 | WO2025070256A1 printed p. 13 Table 1 example 1; [0046] conductivity methods |

## 明确撤回
Motohashi 2022 [DOI](https://doi.org/10.5796/electrochemistry.22-00037) 两条旧Supporting 25°C摘要 X50-MM (1.5e-10) 与 X50-SSR (1.4e-11 S/cm)，Fig.3b对应最低实际标记分别约317.68/336.55 K，不能证实摘要为直接实测25°C单点；不将其作为实测。保留[原行撤回台账](../data/withdrawn/motohashi-2022-25C-unverified-direct-summary-withdrawn-2026-12-30.csv)，其余历史记录原样保留。这两条不影响核心独立材料数。

## 验收
旧27份正式CSV共2282条、测点ID唯一（2282/2282）；新增550条均为同一30字段表头、正有限电导、非空实际来源链接；测点ID与历史及本批内部均无重复；新增试样ID+温度口径+分量组合无重复；21来源分组与逐行计数吻合。重用既有同相材料ID（如Na2CoP2O7，由既有support升级为有合格核心证据），不重复计材料；两条撤回后计量2830。全部29个配对锚点存在于正式测量ID，温度（有明示数值时）、载流、分量、电导与索引一致，9个新增CIF哈希均与独立核验记录一致。17:00前未提前公开候选或私有交接内容。
