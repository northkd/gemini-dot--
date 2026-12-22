# Li / Na / K 电导率数据发布｜2026-12-22

[本批 CSV](../data/verified/conductivity-2026-12-22.csv)新增 **75 条**有原始实验出处的电导率测量记录（Li 22、Na 31、K 22）；7 条新增独立核心材料，68 条支持数据。计数基于组成和可区分晶相，而非试样、温点或不同阻抗分量。

| 口径 | 本批新增 | 累计 |
| --- | ---: | ---: |
| 测量记录 | 75 | 468 |
| Li 独立核心材料 | 5 | 34 / 3000 |
| Na 独立核心材料 | 1 | 14 / 3000 |
| K 独立核心材料 | 1 | 11 / 3000 |
| 同电导率试样配对的原始实验 CIF | 0 | 0 |

累计按载流离子分组：Li 148、Na 217、K 86、归属未确认 17；核心实测点 76 条（59 种独立材料），支持记录 392 条。

## 新增核心材料的原始证据

| 材料（原文名义组成及晶相） | 温度 | 电导率（S/cm） | 分量 |
| --- | --- | ---: | --- |
| [NaZr₂(PO₄)₃，P2₁3](https://doi.org/10.1039/d4dt02288b) | 225 °C | 1.0e−6 | 总 |
| [KScPO₄F，Pna2₁](https://dissovet.skoltech.ru/marshenya-sergey-nikolaevich) | 250 °C | 3.1e−6 | 总 |
| [Li₇La₃Zr₀.₅Hf₀.₅Sc₀.₅Nb₀.₅O₁₂，立方石榴石](https://doi.org/10.1038/s41467-022-35287-1) | 25 °C | 2.7e−4 | 体相 |
| [Li₇La₃Zr₀.₄Hf₀.₄Sn₀.₄Sc₀.₄Ta₀.₄O₁₂，立方石榴石](https://doi.org/10.1038/s41467-022-35287-1) | 25 °C | 1.7e−4 | 体相 |
| [Li₆.₆La₃Zr₀.₄Hf₀.₄Sn₀.₄Sc₀.₂Ta₀.₆O₁₂，立方石榴石](https://doi.org/10.1038/s41467-022-35287-1) | 25 °C | 3.2e−4 | 体相 |
| [β-Li₃AlF₆，单斜](https://doi.org/10.1021/acsaem.9b01166) | 100 °C | 3.9e−6 | 总 |
| [Li₆.₅₅La₃Zr₁.₅₅Ta₀.₄₅O₁₂，立方石榴石](https://doi.org/10.3390/batteries8100158) | 27 °C | 8.5e−4 | 总 |

KScPO₄F 来源为公开学位论文 Table 6；150、100 °C 的印刷值与几何和阻抗不符，暂不收录，且 Ea 存在不一致故留空。其他温点保留支持记录，不把同一试样计为多种材料。

## 本批支持数据及核验边界

- [Haffner 等 KSi₂P₃](https://doi.org/10.1002/anie.202101187)：通过[作者学位论文原始附表 S9 第202页](https://edoc.ub.uni-muenchen.de/28998/1/Hatz_Anna-Katharina.pdf#page=202)和第175页核实 9 条总电导与 7 条此前未收录的体相电导。3a 已有体相 2.6e−4，新增总电导为 1.4e−5 S/cm；3b 单阻抗项只记录一次。原文附表未列具体温度，保留 RT、数值空白；EIS 范围 25 至 −20 °C 不证明表值逐一对应明确采样温度。不新增独立物相。
- [Adetona 铝钛 NASICON](https://doi.org/10.21203/rs.3.rs-4839121/v1)：5 条 25 °C 总电导，900 °C/12 h 试样的 2.45e−7 S/cm 及 0.30 eV 获[最终期刊摘要](https://doi.org/10.1007/s11581-024-06008-z)独立确认，另四条明确为原始预印本 Table 3 数据。作者已对阻抗归一化，不再重复除以几何因子。
- [Kwak](https://doi.org/10.1038/s41467-023-38037-z)、[Zhang](https://doi.org/10.3390/ma17091980)、[Guo](https://doi.org/10.1038/s41467-026-79386-9) 的含卤体系保留混合相/反应产物、工艺差异及不确定分量；不赋予单相结构标签。
- [Iordache](https://doi.org/10.3390/ma17040823) 的投料 Na 过量 0/5/10% 与烧结温度是制备变量，RT 不填写默认数温，BDS 活化能不冒充分离的 EIS 体相活化能。[Ma](https://doi.org/10.1039/c9ta00048h) 的同一混相压片体相与总电导分别记账；[Inada](https://doi.org/10.3390/batteries8100158) 的 Ga₂O₃ 添加量不作为实测占位。
- [Kang](https://doi.org/10.3390/ma16072751) 的活化能回查 Fig. 6；[Sivakumaran](https://doi.org/10.3390/batteries11100354) 的 Pr/Nd 名义取代硅酸盐及工艺信息留在支持层。Na₃PS₄ 类、K₃SbS₄ 等既有重复来源未重计。

## 对既有记录的元数据修正

[2026-12-21 CSV](../data/verified/conductivity-2026-12-21.csv) 中 `MP-HE23-NA5SMSI4O12-PRISTINE-RT-TOTAL`：作者[补充表1（this-work 行）](https://api.repository.cam.ac.uk/server/api/core/bitstreams/732771f5-fb8b-4b21-aff1-d7ce3df0896b/content#page=32)明确写 25 °C。补为 25 °C / 298.15 K 并注明表定位；原电导率、Ea、材料与试样 ID、证据层级、所有统计均不变。

本批不含模拟值、未核实索引、工作簿镜像或代理 CIF。结构文件格式合格、有原始文献出处与同一电导率试样证明是三个不同事件；继续独立核验，未确认不算已配对。
