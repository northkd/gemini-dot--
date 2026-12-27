# 2026-12-27 实测离子电导率发布

## 本次结果

- 新增 **101 条实测来源记录**（Li 4 / Na 69 / K 18 / unknown 10），5 条 core、96 条 supporting；累计 **1238 条**（Li 260 / Na 540 / K 298 / unknown 140），107 条 core、1131 条 supporting。
- 新增 **5 种独立核心材料**（Li 1 / Na 4 / K 0）；累计 **89/9000**（Li45/3000、Na28/3000、K16/3000），不将多温点、复测、参考结构或不确定载流子计作新材料。
- 同试样配对原始实验 CIF 仍为 **0**。另独立归档 [5 个 CC BY 4.0 作者原始参考 CIF](../cifs/reference/hartmann-2026/README.md)，均未与 EIS 试样配对。结构参考不改变核心或配对计数。

[实测 CSV](../data/verified/conductivity-2026-12-27.csv)。对 main 既有 13 个可核验 CSV 全量读取：原 1137 条，101 条新增均为不同 DOI 批次，measurement_point_id、DOI/试样/T/分量键及同来源同化学式/T/数值未见重复，30字段宽度、必需来源/定位、正电导率、温度换算均通过。化学式元素与计量归一后核查 5 个核心候选与既有核心未重合。

## 新增核心材料

| 移动离子 | 材料 | 代表实测 S/cm | 温度 | 证据 |
|---|---|---:|---|---|
| Na | Na3AsS4（亚稳立方） | 1.6e−3（约） | 26.8°C | [Kimura 2025 Fig2](https://doi.org/10.2109/jcersj2.24095)，同试样多温点不增材料数 |
| Li | Li6.5La3Zr1.5Ta0.5O12（立方单晶） | 1.27e−3 | 298 K | [Kataoka 2018](https://doi.org/10.1002/celc.201800679)，[2020复述](https://doi.org/10.2109/jcersj2.19094) 同一记录，仅收一次；总电导 |
| Na | Na4Y0.59Eu0.005Dy0.005P0.2Si2.8O9 | 0.027（约） | 250°C | [Okura 2024 Fig6](https://doi.org/10.3363/prb.40.23)，共掺单相 Narpsio 范围 |
| Na | Na4Y0.58Eu0.01Dy0.01P0.2Si2.8O9 | 0.030（约） | 250°C | 同上 |
| Na | Na4Y0.44Eu0.08Dy0.08P0.2Si2.8O9 | 0.041（约） | 250°C | 同上；300°C 图文冲突不收录 |

## 本批来源及边界

- Kimura 5 个图示温点，明确标记近似，不把 25°C 拟合值当额外测点。Lee 2026 LCBA:LATP 3:7 复合物 1 条 supporting，温度数值未核实。[Lee 2026](https://doi.org/10.3390/ma19102033)。
- Tsujimoto [3 条](https://doi.org/10.5796/electrochemistry.25-00044)、Rosen [4 条](https://doi.org/10.3390/electrochem6010005)、Iordache [4 条](https://doi.org/10.3390/app15073469)、Ji [1 条](https://doi.org/10.3390/ma14143790)：各保留样品条件、相或分量限制。室温未量化不补温度，固相杂相不计纯相核心。
- Okura Fig6 44 条（其中 3 条 core），逐点图示约值；单掺系列不借共掺的相证据，300°C 共掺 z=.08 图文不一致点暂缓，不将高温值外推室温。
- [Saha 2026](https://doi.org/10.1021/acsaem.6c01140) KNa3Mn7(PO4)6 8 条 unknown：2 个原文标量正确由 S/m→S/cm，6 个由 Table3 电阻及试样尺寸用作者公式计算；633 K 图表不符、793 K 范围边界未收。载流未分离，Na/K 不计。
- [Sorokin 2018](https://doi.org/10.1134/S1063783418040315) KTiOPO4 c 轴 as-grown / vacuum-annealed 12 条近似温点；退火氧缺陷与电子分量不清，supporting。[Lee 2025](https://doi.org/10.1021/acsami.4c09568) i-COF2/3 4 Na+4 K，作者预印本确认 20/60°C，混合/有机骨架支持资料。
- [Debreuille-Gresse](https://doi.org/10.1016/0022-4596(87)90256-8) K3Bi2(VO4)3 1 条原作者论文关联学位论文高温值；[MOF-808-SO3K](https://doi.org/10.1021/acsaem.2c01101) 1 条；[Bdey 2022](https://doi.org/10.1016/j.jssc.2021.122644) 3 Na、[Bdey 2019](https://doi.org/10.1016/j.jssc.2019.04.032) 1 Na；[Gulyaeva](https://doi.org/10.1107/S2052520620010677) 2 unknown，保持源级/组分限制。
- [Kataoka 2019](https://doi.org/10.2109/jcersj2.19022) 298K 名义 x=.4 1.10e−3 S/cm 总电导。§3 与图明确 Li6.6La3Zr1.6Ta0.4O12，但结论 Li6.4 笔误且作者提示实际成分可能偏向 x=.5；仅 supporting，不虚增材料。EIS 频段、幅值及电极有原文支持。x=.5 的2018结果只保留一次，其他图中点未完成目视核查。[Kataoka 2020](https://doi.org/10.1021/acs.inorgchem.0c02161) Ibca Li6.95La3Zr1.95Nb0.05O12 298K 3.21e−4 S/cm bulk，原作者摘要确证，完整方法未获得，不借用前一论文参数。

## CIF 及后续

Hartmann 数据库原始压缩包下载 13,496,155 B，MD5 与官方一致，全部 ZIP CRC 合格，五份原始 CIF 逐一 SHA-256 和对称展开核查，均为未掺杂 K3SbS4。原始文件见[参考结构目录](../cifs/reference/hartmann-2026/README.md)。W=.08 298K 四条原始 EIS 文件虽存在，摘要 0.64 mS/cm 的分量/重复样与几何尺寸尚未确认，暂不入库。原始频谱与 README 符号冲突保留。Gemini 065 复核见[回信](dot-reply-065-2026-12-27.md)；警告 γ-Na4P2S6 原始 CIF 字段 650 K 与论文 650°C 冲突，且坐标舍入使组成计数敏感，不能由此授予真实 Na 空位。继续优先一手 K 独立材料并核验配对；缺少 CIF 不阻止可靠实测数据收录。
