# Na-ion structure–conductivity pairs / 钠离子结构—电导率配对

2026-12-28 首批：4 种材料、4 条实测电导率与 CIF 的可追溯配对。**三份未改动的 COD 原始实验 CIF，一份独立按同文献精修坐标重建的 CIF。** 配对表示材料和物相有独立文献依据，不表示已经证明结构与电导率来自同一物理试样。本目录不包含母体替换、计算结构或强行修改占据率的代理。

- `pairs.csv` 是数据入口；每行给出相对 CIF 路径、SHA-256、晶体结构与测量各自的温度、结构来源和测量 DOI、位置、分量、匹配分级和局限。
- `cifs/` 存结构；`structure_qc.json` 存本次独立展开、晶胞组成、周期距离和哈希校验。不把格式 QC 等同于同试样认证。
- `catalogue_status=canonical_alias` 是已发布数据的索引，不能在总表再计一次。 `paired_index_only` 是本次在独立配对目录核验的新测量索引，尚未纳入 canonical 日更数据；下次并表时按 DOI、试样、温度、分量和来源位置查重，不直接把本目录加进总行数。
- `same_article_phase_not_same_specimen`：同一原文明确给出相结构和电导率，但实际测量物理试样不同或无法证实同一。 `same_article_phase_reference_different_temperature`：同文献相结构，结构和测量温度不同并明确保留。 `cross_article_same_phase_reference`：跨论文、组成及物相吻合，保留参考结构标签。
- 严格同一电导率实验试样的原始实验 CIF：本批 0。不要把本目录不加筛选地当成纯相本征电导率训练集。

| 材料 | 电导率 (S/cm) | 测量温度 | CIF 来源 | 匹配限制 |
|---|---:|---|---|---|
| Na3OBr | ≈1.4e-8 | ≈303.5 K | COD 4350837，300 K | 同文献；NaBr 杂相；熔融电池 vs. 粉末衍射 |
| Na4OI2 | ≈1.6e-8 | ≈303.5 K | Zhu 2016 Table 1，300 K 重建 | 同文献；可能微量 Na-O-I 多晶型；非作者原始 CIF |
| Na3SbSe4 | 8.5e-4 | RT（未给精确数值） | COD 7222865，1989 实验结构 | 2018 实验明确验证相同空间群、相同晶格常数；微量未知杂相 |
| Na9Al(MoO4)6 | 1.52e-3 | 573 K | COD 4002866，293 K | 同文献，温度不同；既有测量索引 |

## 原始出处与再分发

- Zhu et al., Inorg. Chem. 2016, [DOI](https://doi.org/10.1021/acs.inorgchem.6b00444), [作者机构公开 PDF](https://uhp.iphy.ac.cn/article_list/2016_articles/ZhuJL_IC.pdf); Table 1 / Fig. 1–2 / Experimental Methods. PDF SHA-256 `52392553e81a599e975b23ef287117200bde5da33cb34f07e6b768a2bcb5c7d9`. 原文指出无相变至500 K，EIS 用 Au 夹持熔融样品，衍射用密封粉末；不假设二者同一件试样。Na4OI2 文件是按数值化精修参数自主重建，未复制原文图表或原文文件，未补原文以外的热参数。
- Xiong et al., Scientific Reports 8, 9146 (2018), [DOI](https://doi.org/10.1038/s41598-018-27301-8), Table 1 and ionic conductivity Results: S0 a=7.501(2) Å, I-43m and small unidentified secondary phase, total resistance-based value at room temperature. COD 7222865 (Eisenmann & Zagler 1989) likewise a=7.501 Å; its structural origin remains distinct.
- Savina et al., Chem. Mater. 29 (2017), [DOI](https://doi.org/10.1021/acs.chemmater.7b03989); existing verified measurement [CSV](../../verified/conductivity-2026-12-25.csv). 293 K COD source; 573 K DC plateau from impedance; no structural equivalence at 803 K assumed.
- [COD 4350837](https://www.crystallography.net/cod/4350837.cif), [COD 7222865](https://www.crystallography.net/cod/7222865.cif), [COD 4002866](https://www.crystallography.net/cod/4002866.cif): unchanged raw CIF bytes; each original CIF explicitly states contributor placement in the public domain. Retain bibliographic and provenance headers.

## 数值与结构检查

Zhu 2016 p.5995 Fig.2c。200 dpi 原 PDF 页面像素校准：x=799→1330 对应 1.8→3.4 K^-1×1000；y=200→592 对应 log10(σ)=-3→-8。最右端红、蓝中心分别 (1295.5,581)、(1295.5,576)，约 303.39 K, 1.38e-8 / 1.60e-8 S/cm。400 dpi 独立裁切位置 x=108→1171、y=21→804，中心红 (1101,781)、蓝 (1101,771)，约303.52 K、1.40e-8 / 1.62e-8。保守估读容差 ±2 K、±0.08 dex（非实验误差）。数值来自测量标记而非拟合线；只发布两位数量精度，不宣称正文中的精确温度或数值。图未再分发。

结构检查：读取 CIF 的运算、坐标和占据，周期展开（分数坐标去重容差 1e-6），检查晶胞体积、元素总数和最近不同位置周期距离（相邻 27 个晶胞）。Na3OBr 展开为 Na2.967 O0.995 Br1；Na4OI2 为 Na7.86 O1.966 I4（Z=2），保留原文精修占据。Na3SbSe4 原始 CIF 单胞 Na6 Sb2 Se8；Na9Al(MoO4)6 单胞 Na36 Al4 Mo24 O96。详细数字见 JSON。

## 有证据不足的关联暂缓

- Na2.88Sb0.88W0.12S4：原文 Fig.2 的 12 h 精修与 Fig.3 的 12 h 电导率高度相关；当前重建 CIF 为 Na2.922Sb0.922W0.078S4（Z=2 后归一），与论文明确描述的固定名义化学计量不符，且晶格参数与正文有末位差异。必须核对 Supplementary Table 1，不用误配结构。
- Na3SbS4 / Fu 2024 Na–La–Zr–Cl 精修候选：补表未成功完整取得，现有重建坐标/占据与晶胞计量需复核。不得因为文件可打开直接验收。
- Na3PS4：COD 7229733 是 600 K 高温立方相，不用于 Hayashi 2012 室温玻璃陶瓷电导。COD 7229732 是 300 K 四方参考，不能把 Takeuchi 2018 特殊缺陷四方 III 相高电导直接配到普通四方参考。
- Sebti 2022 多相 Na–Y–Zr–Cl 试样：原文包含共存相；不可把试样的宏观电导率赋给单相 CIF。
- Na1.5La1.5TeO6：现有 CIF 晶格参数与原论文精修不吻合，待取得真实精修数值。其余母体重建或掺杂近似文件均不列入本目录。
