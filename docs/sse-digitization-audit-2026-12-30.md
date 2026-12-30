# 2026-12-30 原始来源与数字化验收

本批550条来源记录是实际测量点、明确测量汇总，或由原始测量R、厚度/面积等明确条件换算；区分源值、图估读与测量不确定度。估读的±K/dex是提取允许误差而非实验误差。未发布原文PDF、受限附件、拟合线生成点或未经许可的CIF。原始位置、测量条件、相与载流判断逐条保留于CSV。

## 来源追溯与关键排除

| 原始来源（DOI/专利） | 实收 | 已核事项与重要边界 |
|---|---:|---|
| [Burmakin 2013](https://doi.org/10.18500/1608-4039-2013-13-1-19-22) | 75 | [原始PDF](https://energetica.sgu.ru/system/files_force/text-pdf/2022/05/3_6.pdf?download=1)，Fig2实测35个等温组成标记、Fig3 40个实际Zn标记；同条件重叠仅保留一次。Mg/Zn取代x=.15,.20,.25,.30八个立方β核心相；AC低频电极排除后的总电导，Au DC电子占比<1%；开放孔隙率≤5%不当作相对密度。±5K/0.06dex。 |
| [Pompe 2013](https://doi.org/10.1002/zaac.201200511) | 26 | [原论文](https://epub.uni-regensburg.de/27827/1/152_Na3SbS3%20Single%20Crystal%20X-ray%20Diffraction,%20Raman%20Spectroscopy,%20and.pdf)，325K/570K作者端点和24个Fig6内部标记，±2K/0.06dex。立方Na3SbS3；325K总电导约1e-9，123K单晶与电测片不同；不把570K配到低温结构。 |
| [Redhammer 2018](https://doi.org/10.1021/acs.chemmater.8b00179) | 2 | 两条原文体相值，RT未索引超结构，49°C另值；不以503K R-3c对应RT。 |
| [WO2025070256A1](https://patentimages.storage.googleapis.com/3d/e1/de/781e7f4bc0d5b9/WO2025070256A1.pdf#page=15) | 20 | Table1十种名义氟化物配方RT及120°C；150MPa成型、SUS，干燥与载流纯度不足以确认Na+；全部unknown supporting。不把美国同族重复算独立来源；不把组分趋势解释为已证实的空位因果。 |
| [Motohashi 2022](https://doi.org/10.5796/electrochemistry.22-00037) | 24 | Fig3b真实307–338K标记，±2K/0.08dex；历史表3与图端点排重，X50两条25°C摘要无法证实直接实测，已撤回；MM X83结构仅32%晶态，不配纯相CIF。 |
| [Li 2025](https://doi.org/10.1039/d4dt03027c) | 33 | [HAL原作者稿](https://hal.univ-lille.fr/hal-05139615v1/document)，Fig9b 11×体相/晶界/总，203.91–400.9°C；不重复400°C约1e-5，排除更高温分解总值。电测200mV Au，空气，450°C12h Ar烧结；频率冲突留空。Na9Mn3(P2O7)4F纯相证据；CCDC2386702原始字节未获，不配CIF。 |
| [Gangadharan 2002](https://doi.org/10.1016/S0925-8388(02)00046-4) | 42 | Fig2实际圆标25.92–587.81°C，Ag、2°C/min、Keithley电阻计（未证明EIS）以及550MPa成型、250°C48h；相变区未解析，不视为单纯相核心或配RT COD。 |
| [Alqarni 2020](https://doi.org/10.3390/pr8030305) | 5 | Table7实测总电导，不用孔隙率修正σ_d；P/As占据0.75/0.25；烧结610/550°C冲突留空，2h、500mV5Hz–13MHz、空气。Table1与2晶胞体积冲突，重建选与Table4键距一致的Table2–3。 |
| [Chaalia 2012](https://doi.org/10.1007/s10870-012-0340-7) | 2 | K2Mn3(AsO4)3 500K与700K源报体相，K归因支持数据；Mn混价电子成分未排除，不计K纯相核心。 |
| [Issaoui 2019](https://doi.org/10.1007/s42452-019-1540-y) | 46 | 实际Fig5 46个点（270°C作者原值替换三处标记，非额外点），ln(σT)正确换算，±1K/0.05dex。Na2Co(P2−xAsx)O7三种组成与球磨/密度差别，单一主弧体相作者归属；不将组内差异当作同一压片重复。 |
| [Marzouki 2020](https://doi.org/10.1016/j.jssc.2019.121058) | 5 | [同作者章节](https://www.intechopen.com/chapters/80431) Table1 85%密实度总电导五温点，不用孔隙率修正值；与Issaoui x=.5为同相不同样品，复用材料ID。 |
| [Nasri 2018](https://doi.org/10.3906/kim-1801-89) | 15 | Table7 723K三密度实测及Fig8实际12点，Fig9不重复；Pt 50mV5Hz–13MHz、空气。烧结温度冲突留空；Pnma名义相，精修表Na/Co占据与名义式不符，不重建CIF。 |
| [Singer 1975](https://doi.org/10.1149/1.2132895) | 12 | [NASA原始报告](https://ntrs.nasa.gov/api/citations/19750023835/downloads/19750023835.pdf#page=26) Fig4三K、九Na标记，σT换算，±2K/0.07dex。电极PF6/PC与偏压时间信息不充分；不把可逆电极瞬态数据当稳态DC或纯相核心。 |
| [Kuwata 2025](https://doi.org/10.1016/j.ssi.2025.116924) | 73 | [NIMS原文](https://mdr.nims.go.jp/filesets/6fb95ef9-2476-4b69-8c29-0fd444f19657/download) Fig1b向量标记70，另三个原文数值替换密集重复标记（300K bulk4.2e-3,total2.4e-3、240K bulk1.1e-3），±1.5K/0.04dex，42体相31总；热循环重复非独立材料。名义Li1.25La0.58Nb2O6F与已存同组成复用材料ID、不同试样；余LiF未排除，全部supporting。NMR局部D与PFG长程D不混入电导。 |
| [Sharma 2026](https://doi.org/10.1039/d6ta03003c) | 17 | [NIMS原文](https://mdr.nims.go.jp/filesets/f54c9f84-5954-41d0-a29e-0c74a39ffbca/download) Fig3a明确温度与Fig3b实际17个标记，σT除T，±0.10dex。Sample B [100]面内，20Hz–100MHz Au，名义组成从作者估计而非元素定量；不将Fig9重用的Dσ另计实测。 |
| [Hafidi 2013](https://doi.org/10.1016/j.arabjc.2011.01.028) | 22 | 原Tab1 R1×10^5Ω，以直径8mm厚1mm计算晶粒内电导。240/245°C印刷阻值与图约数量级矛盾，暂缓不自行改；干Ar、0.1Hz–1MHz，Na2CaP2O7相XRD验证，原始COD1519021未取字节；Cu载流不清、Mn主要电子不纳入。 |
| [Mendil 2025](https://doi.org/10.1007/s11581-025-06087-6) | 11 | NaGaP2O7 Table4 Rg及Fig7温度，473–673K；电极Pt、空气、10Hz–5MHz；用报告几何换算拟合晶粒电导。Jonscher σdc 与另一表数量级冲突且未分离电子/Na贡献，unknown，不作为离子模型训练标签。 |
| [Grossman 2020](https://doi.org/10.1016/j.jssc.2019.121143) | 4 | [机构原稿](https://elib.sfu-kras.ru/bitstream/handle/2311/143099/manuscript_grossman_v.g._molokeev.pdf?sequence=1)，Fig5实际Nyquist 643/753/803/853K近似电极与样品响应局部极小，不当精确拟合截距；按报告10mm×2mm换算，±0.08dex；不重计历史900K作者值。 |
| [Oueslati 2019](https://doi.org/10.1007/s10832-018-0162-x) | 9 | [原始图7](https://media.springernature.com/full/springer-static/image/art%3A10.1007%2Fs10832-018-0162-x/MediaObjects/10832_2018_162_Fig7_HTML.png)，983×736，400–560K实际9点，ln(σgT) 以y46=-4、92px/自然对数单位换算，±0.03dex；图4/6证实温度/Rg单弧。单斜NaYP2O7精确组别与纯相未知，supporting。 |
| [Vītiņš 2000](https://doi.org/10.1007/s100080050012) | 37 | [原图5](https://figures.academia-assets.com/100961188/figure_005.jpg) 912×1485，校正x轴轻微倾斜后，以log10(σT)换算；LiScP2O7冷却15点，LiFeP2O7升温11/冷却7点，NaScP2O7 3冷却1高温加热点。±3K/0.08dex；潮湿低温加热点和重叠不明确标记排除；Table5圆整300°C值、两种掺杂摘要未证明确切测温，不重复；原文干燥与极化支持两Li核心。 |
| [Haffner/Hatz 2018](https://doi.org/10.1002/anie.201801405) | 70 | [原文与SI](https://edoc.ub.uni-muenchen.de/28998/1/Hatz_Anna-Katharina.pdf#page=109)。16个25°C实测组平均/优化样品值（Fig7/S57/S58），54个Fig8a真实标记。图8a的log(σT)自然对数由Ea斜率及25°C直接谱交叉核实，sigma=exp((62−y)/13.8)/T；±3K/0.09dex。最优HT 4e-4 S/cm为25°C总电导，不是800°C测量或体相。T3T3 混合导体 t_i=.6507 的10点仅unknown；另5相有DC同批测试支持，未对所有样品套用同transport number。近25°C HT最后一标记不重复；组平均与单一最佳值区分，拟合线不入库。 |

## 结构配对验收
新增2份Harm作者SI原始CIF与7份精修事实重建，全部使用[配对索引](../data/structure-conductivity-pairs/Na/pairs.csv)的真实测量ID。详细占据、多重度、数值QC及来源见[结构质检JSON](../data/structure-conductivity-pairs/Na/structure_qc.json)。Harm2020 作者SI CC BY4，原始CRLF完整；Pompe123K/Alqarni298K与EIS温度分别不一致，不推测对应高温的晶胞。Haffner 五相在源文献结构表及实验相证据上配对；两四方相用原点2，保留部分占据Na，不把短距离备选位当成真实同时占据的局域构型。无严格同一物理EIS试样认证。

## 未纳入
Makino2025白相/复合物摘要确切测温不明；CIF不能从摘要猜补。Na2SiP2 2020混合导体待独立原文核对。Trnovcova K5Bi1−xRx(MoO4)4 图未取；Morozov KTb(MoO4)2 SI的973K阻抗几何不足；Bazarova/K2Sr(MoO4)2 高频与混合载流未分开；Nasri KFeP2O7 图/摘要数值矛盾；其他原始出处未取得时均不以二手概述补点。NaScP2O7 早期P21与后续P21/n参考不明，NaYP2O7原始结构字节未取得，均未关联。 

## 发布前一致性
550条30字段测量数据，ID唯一及与历史无重叠；正有限电导和来源链接齐全；20条专利测点无DOI但原始专利号、页/表和链接明确。新9个CIF的源文件/重建字节SHA与配对索引逐个一致。源原文文件哈希用于内部审计，公开数据仅逐行事实及原文定位，未转载受限原文。
