# 2026-12-29 17:00 实测数据与Na结构配对发布

本批为独立检索、核对原始文献/原始工作簿后新增808条实测来源记录。不是将 Gemini 工作簿整表复制；保留温度和分量，不把多温点算作独立材料。今日撤回历史2条非实测摘要，另补齐既有 Botta 298K 测量条件（不增加计数）。本批284条core、524条supporting，累计402条core、1880条supporting。

| 指标 | 此前 | 新增 | 撤回 | 当前 |
|---|---:|---:|---:|---:|
| Li测量记录 | 284 | 44 | 0 | 328 |
| Na测量记录 | 606 | 625 | 2 | 1229 |
| K测量记录 | 423 | 139 | 0 | 562 |
| unknown | 163 | 0 | 0 | 163 |
| 全部实测记录 | 1476 | 808 | 2 | **2282** |
| 独立Li核心 | 45 | 6 | 0 | **51/3000** |
| 独立Na核心 | 34 | 30 | 0 | **64/3000** |
| 独立K核心 | 16 | 1 | 0 | **17/3000** |
| 独立核心合计 | 95 | 37 | 0 | **132/9000** |
| Na相/来源级结构配对 | 4 | 16 | 0 | **20** |
| 严格同一物理EIS试样原始CIF | 0 | 0 | 0 | **0** |

## 数据下载与配对
- [CSV part01 (91行)](../data/verified/conductivity-2026-12-29-part01.csv)
- [CSV part02 (60行)](../data/verified/conductivity-2026-12-29-part02.csv)
- [CSV part03 (72行)](../data/verified/conductivity-2026-12-29-part03.csv)
- [CSV part04 (75行)](../data/verified/conductivity-2026-12-29-part04.csv)
- [CSV part05 (101行)](../data/verified/conductivity-2026-12-29-part05.csv)
- [CSV part06 (70行)](../data/verified/conductivity-2026-12-29-part06.csv)
- [CSV part07 (56行)](../data/verified/conductivity-2026-12-29-part07.csv)
- [CSV part08 (68行)](../data/verified/conductivity-2026-12-29-part08.csv)
- [CSV part09 (62行)](../data/verified/conductivity-2026-12-29-part09.csv)
- [CSV part10 (76行)](../data/verified/conductivity-2026-12-29-part10.csv)
- [CSV part11 (73行)](../data/verified/conductivity-2026-12-29-part11.csv)
- [CSV part12 (4行)](../data/verified/conductivity-2026-12-29-part12.csv)
[数据目录及合并口径](../data/verified/README.md)；[Na配对索引](../data/structure-conductivity-pairs/Na/pairs.csv)；[CIF质检及限制](../data/structure-conductivity-pairs/Na/README.md)。20配对条目含18种不同名义化学式，4份未改动COD原始实验CIF、16份按精修事实重建；不是20个独立核心或同试样原始CIF。配对行引用正式测量 ID，不计重复点。

## 新独立材料（37种；代表测量值，不固定室温或分量）
| 载流离子 | 名义化学式 | K / 原文温度口径 | S/cm | 电导分量 | 测点ID |
|---|---|---|---:|---|---|
| Na | Na4Sn2S6 | 298.15 | 3.1e-7 | total | MP-BENKADA23-NA4SN2S6-II-25C-TOTAL |
| K | K3SO4F | 295.15 | 4.91e-8 | total | MP-SHAO23-K3SO4F-DRY-22C-TOTAL |
| Li | Li4SnS4 | 298.15 | 4.5e-5 | total | MP-OTOYAMA21-LI4SNS4-X0-25C-TOTAL |
| Li | Li1.5Al0.5Ge1.5(PO4)3 | 298.15 | 7.73e-5 | total | MP-KURIHARA23-MG0-HT700-25C-TOTAL |
| Na | Na5FeSi4O12 | room temperature (numeric scalar not explicitly supplied) | 1.1e-7 | total | MP-KAWADA20-PARENT-RT-TOTAL |
| Na | Na5.1FeB0.1Si3.9O12 | 573.15 | 0.00169 | total | MP-KAWADA20-B01-300C-TOTAL |
| Na | Na5.2FeB0.2Si3.8O12 | room temperature (numeric scalar not explicitly supplied) | 3.2e-7 | total | MP-KAWADA20-B02-RT-TOTAL |
| Na | Na5.3FeB0.3Si3.7O12 | 573.15 | 0.00227 | total | MP-KAWADA20-B03-300C-TOTAL |
| Na | Na4.9FeP0.1Si3.9O12 | room temperature (numeric scalar not explicitly supplied) | 2.4e-6 | total | MP-KAWADA20-P01-RT-TOTAL |
| Na | Na4.8FeP0.2Si3.8O12 | 573.15 | 0.00279 | total | MP-KAWADA20-P02-300C-TOTAL |
| Na | Na2HfCl6 | 298.15 | 2e-05 | unspecified | MP-LIN24-HFC-25C |
| Na | NaTaCl6 | 298.15 | 2.6e-05 | unspecified | MP-LIN24-TAC-25C |
| Na | Na2.97SbS3.97Cl0.03 | 298.15 | 0.00056 | total | MP-GAMO21-X003-FIG425A-25C |
| Na | Na2.94Sb0.94W0.06S4 | 298.15 | 0.0034 | total | MP-HAYASHI19-X6-360-25C-TOTAL |
| Na | Na2.91Sb0.91W0.09S4 | 298.15 | 0.0044 | total | MP-HAYASHI19-X9-360-25C-TOTAL |
| Na | Na2.85Sb0.85W0.15S4 | 298.15 | 0.0077 | total | MP-HAYASHI19-X15-360-25C-TOTAL |
| Na | Na2.82Sb0.82W0.18S4 | 298.15 | 0.0045 | total | MP-HAYASHI19-X18-360-25C-TOTAL |
| Na | NaLaCl4 | 298.3 | 2.61553e-8 | unspecified | MP-FU24-X00-HM-FIG2A-R6 |
| Na | Na0.9La0.9Zr0.1Cl4 | 303.0 | 8.81171e-7 | unspecified | MP-FU24-X01-HM-FIG2A-R12 |
| Na | Na0.8La0.8Zr0.2Cl4 | 303.4 | 0.0000246354 | unspecified | MP-FU24-X02-HM-FIG2A-R18 |
| Na | Na0.7La0.7Zr0.3Cl4 | 303.6 | 0.000168384 | unspecified | MP-FU24-X03-HM-FIG2A-R24 |
| Na | Na4SiSe4 | 348.15 | 1.0e-7 | unspecified | MP-KAMM24-SI-OP36-75C-SPEC |
| Na | Na4GeSe4 | 323.15 | 6.6e-8 | unspecified | MP-KAMM24-GE-OP72-50C-SPEC |
| Na | Na4SnSe4 | 323.15 | 2.5e-8 | unspecified | MP-KAMM24-SN-TI216-50C-SPEC |
| Na | Na4SiTe4 | 323.15 | 2.3e-7 | total | MP-KAMM-TE-NA4SIT-50C-TOTAL |
| Na | Na10Si2Te9 | 323.15 | 3.9e-7 | total | MP-KAMM-TE-NA10SI2T-50C-TOTAL |
| Na | Na6Si2Te6 | 323.15 | 1.3e-6 | total | MP-KAMM-TE-NA6SI2T-50C-TOTAL |
| Na | Na8Si4Te10 | 423.15 | 2.3e-7 | total | MP-KAMM-TE-NA8SI4T-150C-TOTAL |
| Li | Li2GeAs2 | 323.25 | 5.81e-6 | unspecified | MP-DEGIORGI21-GE-50.1C-SPEC |
| Li | Li3As0.7Sb0.3S4 | 472.85 | 7.95e-8 | unspecified | MP-DEGIORGI21-SB03-199.7C-SPEC |
| Li | Li3As0.3Sb0.7S4 | 473.35 | 4.37e-8 | unspecified | MP-DEGIORGI21-SB07-200.2C-SPEC |
| Li | Li2SiAs2 | 323.15 | 6.94e-7 | unspecified | MP-DEGIORGI21-SI-50C-SPEC |
| Na | Na11Sn2PSe12 | 298 | 2.15e-3 | total | MP-YU19-NSPSE-TOTAL-25C |
| Na | Na3HfMgP3O12 | 294 | 2.40213e-06 | total | MP-WANG23-HFMG-S6-R36-TOTAL |
| Na | Na3Zr1.5Mg0.5SiP2O12 | 298.35 | 5.03887e-05 | total | MP-WANG23-ZR1P5MG0P5-S6-R43-TOTAL |
| Na | Na3ScInP3O12 | 294.83 | 4.60586e-05 | total | MP-WANG23-SCIN-S6-R63-TOTAL |
| Na | Na3ScYP3O12 | 294.04 | 3.45766e-06 | total | MP-WANG23-SCY-S6-R69-TOTAL |

## 本批来源记录
| 原始来源 | 载流 | 新记录 | core行 | 首个记录定位（完整逐行位置见CSV） |
|---|---|---:|---:|---|
| [10.1021/acs.inorgchem.6b00444](https://doi.org/10.1021/acs.inorgchem.6b00444) | Na | 2 | 0 | Fig. 2c rightmost red circle; Table 1 |
| [10.1038/s41598-018-27301-8](https://doi.org/10.1038/s41598-018-27301-8) | Na | 1 | 0 | Table 1; Fig. 1a; § Ionic conductivity |
| [10.1002/advs.201600089](https://doi.org/10.1002/advs.201600089) | Na | 2 | 0 | Table 1; Fig. 3a and § Electrochemical Tests |
| [10.1002/ejic.202200687](https://doi.org/10.1002/ejic.202200687) | Na | 9 | 1 | Table 1; Fig. 7; Experimental EIS |
| [10.1039/c8cc03367f](https://doi.org/10.1039/c8cc03367f) | Na | 1 | 0 | p.10041 Fig.2; Fig.3a and adjoining text |
| [Shao 2023 dissertation](https://etd.ohiolink.edu/acprod/odb_etd/ws/send_file/send?accession=osu1692204647857261&disposition=inline) | K | 37 | 1 | Thesis Table 4.4; §4.2, §4.3.1–3, Fig.4.6, 4.10 |
| [10.1039/d1ra06466e](https://doi.org/10.1039/d1ra06466e) | Li | 10 | 1 | Results §LiI–Li4SnS4; Fig.2a; Experimental |
| [10.2109/jcersj2.26052](https://doi.org/10.2109/jcersj2.26052) | Li | 11 | 0 | Table S2 p. 5; Table S1 p. 4; final article Fig. 1–2 and §§2–3 |
| [10.5796/electrochemistry.23-00020](https://doi.org/10.5796/electrochemistry.23-00020) | Li | 8 | 1 | Table 1, Fig. 3/5/6, p. 3; §§2–3 |
| [10.1039/c1cp21216h](https://doi.org/10.1039/c1cp21216h) | K | 18 | 0 | Author research group reproduction of original impedance measured markers; Fig. 1; measured point 1 |
| [10.1016/j.jnoncrysol.2015.10.004](https://doi.org/10.1016/j.jnoncrysol.2015.10.004) | K/Na | 35 | 0 | Author research group reproduction of original BIIT measured markers; Fig. 2 left; measured point 1 |
| [10.2109/jcersj2.20083](https://doi.org/10.2109/jcersj2.20083) | Na | 42 | 6 | Table 3 p.379; Fig. 5/6; §3.3 |
| [10.5796/electrochemistry.23-00054](https://doi.org/10.5796/electrochemistry.23-00054) | Na | 10 | 1 | Fig. 3 p. 3 black circles, measured marker 1 left to right; sec.2.2 |
| [10.1038/s41563-024-02011-x](https://doi.org/10.1038/s41563-024-02011-x) | Na | 96 | 19 | Fig. 1b author source data Figure 1b!A2:B2 (marker columns A:F); SI Fig. 2 and Fig. 3 |
| [10.1021/acsaem.1c00927](https://doi.org/10.1021/acsaem.1c00927) | Na | 20 | 8 | Gamo 2023 thesis Figure 4.2.5a p172 (PDF p181), sec 4.2.2–4.2.4; article SI Fig S4 corresponding Nyquist T and Table S1 |
| [10.1021/acsaem.6c00415](https://doi.org/10.1021/acsaem.6c00415) | Na | 11 | 0 | SI Fig. S4a, 70 °C plotted marker |
| [10.1038/s41467-019-13178-2](https://doi.org/10.1038/s41467-019-13178-2) | Na | 72 | 70 | SI Fig. S7c actual marker (1190,969); 25°C excluded |
| [10.1038/s41467-024-48712-4](https://doi.org/10.1038/s41467-024-48712-4) | Na | 25 | 20 | Original source data workbook Figure 2a H6:I6; 1000/T=3.35177; log10 sigma=-7.58244 |
| [10.3390/ijms242316855](https://doi.org/10.3390/ijms242316855) | K | 27 | 0 | Primary Fig.8b observed marker (1138,565); log10(sigma*T) to sigma |
| [10.1002/anie.202419381](https://doi.org/10.1002/anie.202419381) | Na | 4 | 0 | Figure 10c PDF p10, actual marker (298,898) in 1356×1800 render; measured mean (n=3), nominal T |
| [10.1021/acsaem.6c01977](https://doi.org/10.1021/acsaem.6c01977) | Na | 56 | 0 | SI Table S4 NZSP_Ref_181 precise value; S2 same reference rounded 0.29mS/cm; §3.3.4 |
| [10.1021/acs.chemmater.4c00670](https://doi.org/10.1021/acs.chemmater.4c00670) | Na | 29 | 22 | Kamm et al., Chem. Mater. 2024, Table 3 (p. 5648); EIS methods (p. 5644); Table 2 (p. 5645) |
| [10.1039/d4dt01717j](https://doi.org/10.1039/d4dt01717j) | Na | 24 | 24 | Kamm dissertation §5.3.4 and Table 5.3 (printed pp. 71,79), based on Dalton Trans. 2024 |
| [10.1021/acs.inorgchem.3c01111](https://doi.org/10.1021/acs.inorgchem.3c01111) | Na | 16 | 0 | Article abstract; Kamm dissertation §4.4.4 and Figure 4.7 (printed p. 56) |
| [10.5283/epub.41085](https://doi.org/10.5283/epub.41085) | Li | 15 | 8 | §4.3.4 PDF p51; general §3.3.3 PDF pp35–38 |
| [10.1107/S0108768199015785](https://doi.org/10.1107/S0108768199015785) | K | 39 | 0 | Fig.13 p346 PDF p12, c axis filled circle, crop px 297,231; §2.6/5 |
| [10.1016/j.ensm.2018.11.027](https://doi.org/10.1016/j.ensm.2018.11.027) | Na | 28 | 28 | Fig.2D p73 blue total square, full image y=1040; SI Fig.S1, Table S4 at low T |
| [10.1038/s41467-023-40669-0](https://doi.org/10.1038/s41467-023-40669-0) | Na | 160 | 74 | Author source XLSX Fig. S6 row 2, C2 conductivity, B2 T; Fig.3 Ea columns D/E; SI Table 2 and Table 10 |

## 关键验收和更正
- 15个先前主表与全部28个经过核验的阶段表完整解析，30列，测量 ID 无重复，新 DOI/URL+试样+温度+分量组合无精确冲突；旧 Guo 2025 同近室温不同实际 EIS 压力、Scholz 2022 相变两侧的不同状态保留。37 个新核心化学式（包括括号展开和归一的可比较式）未与既有核心发生组成重复，Li1.5Al0.5Ge1.5(PO4)3、Na2.97SbS3.97Cl0.03、NaTaCl6 与既有 supporting 记录重合不等于同核心，现有明确物相和名义组成证据晋升。旧五个水合物/碳硼烷命名另核，非本次组成。69条 Hayashi/Hona 图读摄氏舍入与更精细 K 仅0.15–0.45K，保留原近似口径。
- [Okada 2023](https://doi.org/10.5796/electrochemistry.23-00054) 两个旧25°C summary（MC、HT200）不对应 Fig.3 实测标记；从 Dec19 正式统计撤回，逐字保存至[撤回台账](../data/withdrawn/okada-2023-25C-nonmeasured-summary-withdrawn-2026-12-29.csv)，以10个真实标记替代，HT200核心 ID 不变。非实测汇总不混入本征数据。
- [Botta 2025](https://doi.org/10.1002/anie.202419381) 保留既有 298 K 5.3(2)e−4 S/cm、Ea36.1(6)kJ/mol；400MPa冷压、≥88%密度（下界）、150MPa EIS 堆叠、WC、0.1Hz–7MHz、±50mV、150min。原始CSD2311919经原ZIP校验为参考，电测试样 3.31 wt% Na10Sn2P6，不能当单相配对；LT电子导相排除。
- [Wang 2023](https://doi.org/10.1038/s41467-023-40669-0) 原始 XLSX Fig.S6 58个温度、158个真实分量（58 total、50 bulk、50 GB），所有 log10(σT) 与原列一致（0.005dex内），双分量串联倒数检查1.5%内。Sc掺杂2个独立 RT实际总电导0.48/1.2mS/cm，Na金属电极，3MPa是测量压力不是成型；精确数值温度缺失留空。Fig.3近室温总结不重复、Fig.4文献汇总和Fig.6 AIMD不计、专利重复不计。4个清晰相模型已重建；HfZr 14.15wt% ZrO2等杂相保留 supporting。计算约束占据不等于独立成分测量。
- [Sheikh 2026](https://doi.org/10.1021/acsaem.6c01977) 56条混相，全部supporting，不能把宏观电导塞给单一结构。
- K数据有玻璃、硅酸盐高温各向异性和含水混合相，按实际载流/频率限制保留支持，不算纯相。K3SO4F干燥β相是新增核心；湿润样品排除。Li8SiAs4 在 De Giorgi 原文为电子传导，排除。其他材料温区、物相与分量按逐行原证据。
- 所有阶段标记、来源 DOI、测点位置及数值口径在正式CSV中可追溯；图读为近似，不把拟合曲线加点。独立固定样品+温点+测量分量，核心为相/名义组成，保留与精修真实组成差异。没有CIF可以先入库；所有匹配严格限定于[独立配对目录](../data/structure-conductivity-pairs/Na/README.md)，母体替换与不明杂相不晋升。
