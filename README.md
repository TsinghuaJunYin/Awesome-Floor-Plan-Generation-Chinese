# Awesome AI 建筑平面生成

**Floorplan Generation · Papers · Code · Datasets · Insights**

平面生成连接空间关系、几何建模和设计反馈。约束搜索、图生成、矢量扩散与语言交互扩展了输入和修改方式，门墙连接、尺寸与性能决定方案的使用条件。

[网页阅读](index.html) · [研究洞见](docs/insights.md) · [专题综述](docs/research-brief.md) · [论文详解](docs/evidence.md) · [CSV](data/papers.csv) · [JSON](data/papers.json)

[![两阶段扩散与面积约束](assets/figures/university-research-diffusion-2026-fig-02.png)](assets/figures/university-research-diffusion-2026-fig-02.png)

**两阶段扩散与面积约束。** 先生成交通骨架，再补充功能空间；统计网络把功能区面积比例接入生成约束。

图2 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](docs/benchmarks.md) · [作者代码与实现](docs/software.md) · [来源索引](docs/by-source.md)

## Contents · 目录
- [最新进展](#最新进展)
- [Research Insights](#research-insights)
- [论文：按方向分类、按公开时间倒序](#papers--按公开时间倒序)
  - [综述](#综述)
  - [约束求解与先例设计](#约束求解与先例设计)
  - [图与对抗生成](#图与对抗生成)
  - [扩散与矢量生成](#扩散与矢量生成)
  - [语言与交互设计](#语言与交互设计)
  - [性能驱动设计](#性能驱动设计)
  - [数据与评价](#数据与评价)
- [来源索引](#来源索引)
- [数据集与评价](#数据集与评价)
- [代码、模型与数据](#代码模型与数据)

- [经典与基础](#经典与基础)

## 最新进展


- **2026-12-13：** 增补4张有来源及许可标注的论文原图，连接方法、结果与评价解读。

- **2026-12-11：** 补充24项研究协议，串联图要求、数值约束、先例适应和房间家具联合编辑；输入信息、采样预算与几何落地结果分别组织比较。

- **2026-12-11：** 更新15项研究的层级条件、矢量码本、健康导向空间奖励和性能设计设置；补充发表日期、评价单位与分阶段输出，衔接方法比较。

- **2026-12-10：** 纳入ComplyScan层级规则反馈、形状语法/pix2pix受控基准、VALGEN利益相关方价值映射、RoomAgent墙类别生成及单阶段Graph Beta Diffusion；新增五组协议，对齐数据划分、结构指标、专家评审与选案阶段。

- **2026-12-10：** 新增五篇研究，涵盖图规则、停滞触发搜索、体育馆生成评价和功能／气候感知改造；补充六组协议，核清TextPLAN首次上线日期及条件成功率阈值。

- **2026-12-10：** 新增六项研究，覆盖MIP冲突回溯、模块化多性能设计、K-D树生成、走廊楼层搜索、气泡图规划与无障碍开口生成，补充对应协议与HomeWorld作者资源。

- **2026-12-10：** 纳入[C²Plan投影](https://ieeexplore.ieee.org/document/11582704/)、[GAN–GAT/Revit](https://doi.org/10.1080/17452007.2026.2651208)、[开放式连续场](https://doi.org/10.1016/j.foar.2026.07.013)与[隐私生成](https://doi.org/10.1080/13467581.2026.2686914)，补充转换分阶段比较及隐私数据入口。

- **2026-12-10 · 专题更新：** [LayoutGen](https://link.springer.com/article/10.1007/s44163-026-02481-9)连接规则检索与确定性几何反馈；[PlanFinder评价](https://www.mdpi.com/2075-5309/16/13/2502)按具体住宅单元追踪筛选与建筑条件。经典入口覆盖数据、图约束、墙图和矢量去噪。

- **2026-12-10 · 文献更新：** [FLOORA](https://arxiv.org/abs/2609.36064)连接专用语法、建筑师偏好与可验证奖励；[CoPlan](https://arxiv.org/abs/2612.05197)将需求保留和条件经验接入交互修订。高校科研建筑的[条件扩散研究](https://www.mdpi.com/2075-5309/16/12/2348)补充交通分阶段与面积控制。

* [2026.12] **HouseBench** — [HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873) · *arXiv* [Dataset](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)
  用隐藏参考的任务书、确定性拓扑几何检查和缺陷级评审比较 32 个模型。

* [2026.12] **AURA** — [AURA: Automated universal floor plan replication for airflow and thermal analysis](https://doi.org/10.1016/j.buildenv.2026.115387) · *Building and Environment* [Dataset](https://data.mendeley.com/datasets/3hx2jr44jb/1) [Code](https://github.com/juliet29/p1gen)
  svg2plan修复早期SVG草图的空间几何，plan2eplus据此构建带Airflow Network的EnergyPlus模型，支持布局与通风热性能比较。

* [2026.12] [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357) · *Building and Environment* 
  联合优化平面和窗，以 EnergyPlus 评估能耗、热舒适与采光目标。

## Research Insights

### 1. 空间表示：房间关系要传到门、墙和通路

- **从关系图到可用平面。** [Graph2Plan](https://doi.org/10.1145/3386569.3392391)把房间图与建筑边界联合建模，[HouseDiffusion](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html)联合生成房间与门的角点，[HomeWorld](https://doi.org/10.1007/978-3-032-37335-9_3)则将空间划分和门窗附件分开生成。比较这些表示，关键是房间邻接能否落实为门连接、净空和整屋可达性；局部编辑后仍需复查全局通路。
- **连通与平面嵌入各有代价。** [Graph Beta Diffusion](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation)的5M参数模型断连率为9.5%，同表GSDiff为18.2%；交叉边样本率却为36.6%与2.3%。在1000步采样下，两者耗时13.25与12.65秒/样本。应同时报告连通、交叉、房间围合及修复后结果，保留采样和修复成本。
- **约束需要跨表示保持。** [C²Plan](https://ieeexplore.ieee.org/document/11582704/)在去噪中投影边界与面积约束；矢量布局转Revit、连续场转图纸时，还要追踪面积、开口和通行的变化。生成输出、转换结果和修复结果应成对保存。


### 2. 规则与求解：把违反条件变成具体修改

- **分清学习、求解与反馈的职责。** [Neural-Guided Layout](https://doi.org/10.1016/j.autcon.2023.104962)用网络预测拓扑和几何，再通过优化完成正交绘图；[Floor-Plan-RLVR](https://aclanthology.org/2026.findings-acl.1326/)将连通、尺寸和面积写入可验证奖励；[LayoutGen](https://link.springer.com/article/10.1007/s44163-026-02481-9)检索先例与规则，再用确定性检查修订SVG。共同的比较对象是各项满足率、全部约束同时满足率和首次可行时间。

[![用误差分布观察分阶段生成](assets/figures/university-research-diffusion-2026-fig-05.png)](assets/figures/university-research-diffusion-2026-fig-05.png)

**用误差分布观察分阶段生成。** 高校科研建筑条件扩散研究并列单阶段与两阶段模型的面积比例误差分布。横轴保留误差百分比，纵轴保留图像占比，可结合功能区条件与采样设置解释分布变化。

图5 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **冲突反馈应指出改什么。** [七智能体与MIP](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)通过最小不可行子集回溯需求，[ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)返回元素级规则反馈。每次修改保留触发条款、受影响空间和原要求保持率，才能比较求解器、代理与人工修改的实际作用。

### 3. 偏好与评价器：评分提高要说明提高了什么

- **专业功能与图像分布可能向不同方向变化。** [FloorPlan-LLaMa](https://aclanthology.org/2025.acl-long.331/)的类别条件实验中，RLHF后FID由15.92变为16.72，功能评分由6.27升至7.18。几何检查、奖励分数和建筑师盲评应在同一候选集上分别报告。

[![FloorPlan-LLaMa：生成、偏好评分与建筑师反馈](assets/figures/floorplan-llama-fig-01.png)](assets/figures/floorplan-llama-fig-01.png)

**FloorPlan-LLaMa：生成、偏好评分与建筑师反馈。** VQ-VAE将平面图编码为离散token，FloorPlan-LLaMa学习条件序列生成；FloorPlan-MPS连接图面、提示与专业评价维度，并通过RLHF将建筑师反馈接入生成训练。推理部分并列展示反馈对齐前后的生成与建筑合理性评价。

图1 · Jun Yin et al. · [Paper](https://aclanthology.org/2025.acl-long.331/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


[![按专业子指标阅读方案差异](assets/figures/university-research-diffusion-2026-fig-09.png)](assets/figures/university-research-diffusion-2026-fig-09.png)

**按专业子指标阅读方案差异。** 真实组与AI组在空间组织、功能空间形态、创新与启发三个面板中逐项比较。图中保留均值、误差线和检验标注，便于把总体评价连接到具体设计条件。

图9 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **筛选信号受标签来源影响。** [视觉隐私生成](https://doi.org/10.1080/13467581.2026.2686914)用AHP权重与入口视域筛选训练样本；[体育馆评价器](https://doi.org/10.1007/s44223-026-00114-w)以建成先例和存在功能缺陷的生成图构造类别。独立项目测试和来源均衡的缺陷样本，有助于分清性能学习与来源识别。
- **可行性与偏好排序分开处理。** [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)将七项几何性能映射到利益相关方权重。[走廊型公寓研究](https://doi.org/10.1108/ECAM-06-2026-1251)的1400平方米案例中，户型组合目标改变带来A2与A3的优选切换。先保留可行候选，再扫描权重，才能解释选案变化来自设计改进还是目标调整。

[![用专业维度比较真实与生成方案](assets/figures/university-research-diffusion-2026-fig-08.png)](assets/figures/university-research-diffusion-2026-fig-08.png)

**用专业维度比较真实与生成方案。** 箱线图分别呈现空间组织、功能空间形态、设计启发与总体评分；分布和评价维度共同支持方案比较。

图8 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 数据与条件：输入信息量和训练量要分别比较

- **输入信息量的收益随指标变化。** [TextPLAN](https://doi.org/10.1016/j.autcon.2026.107037)的结构化提示实验中，60%输入的FID为5.39，100%为5.84；协议固定北向，512像素对应20米。应同时看条件兑现率、位置精度和图像分布，并记录训练时的掩码分布。

- **中间图本身携带监督。** [形状语法基准](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)在固定pix2pix和划分下比较五档训练量，约1000对后出现SSIM平台。墙门窗中间图提前给出了开口与分隔；两阶段比较应分别使用真值和预测中间图，并报告功能评价与级联错误。
- **多样性取决于等价关系。** [平面形状聚类研究](https://doi.org/10.1016/j.autcon.2017.03.017)在72个EPSAP平面上比较四种描述，并保留旋转和镜像差别。固定北向与允许对齐会得到不同分组，拓扑多样性、外轮廓变化和朝向性能应分别统计。


### 5. 性能驱动：把布局变化追踪到结构、行为与模拟

- **先检查转换，再解释物理收益。** [AURA](https://doi.org/10.1016/j.buildenv.2026.115387)在三个公寓案例中，经svg2plan修复几何、plan2eplus生成含Airflow Network的EnergyPlus模型。布局、热区和开口映射应逐层核对，天气、材料与时程保持一致。

[![用共同中间层连接生成与CAD/BIM](assets/figures/engineering-semantic-cad-bim-fig-01.png)](assets/figures/engineering-semantic-cad-bim-fig-01.png)

**用共同中间层连接生成与CAD/BIM。** 工程语义框架把语义栅格、关系图与矢量多边形三类输入汇入共同JSON，再分别映射CAD与BIM。转换质量、耗时和人机效率比较位于同一流程中，可按阶段核对输出。

图1 · Yujia Xie et al. · [Paper](https://www.mdpi.com/2075-5309/16/17/3422) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **不同专业接口需要不同输出。** [RC-GNN](https://doi.org/10.1016/j.autcon.2026.107189)从房间邻接生成初步剪力墙，办公ABM引入人员行为；[模块化多性能流程](https://doi.org/10.1016/j.enbuild.2026.117818)还联合布局、窗尺寸和围护材料。应区分布局单独变化与联合调参的收益，保留结构响应、交通行为和各物理目标的独立结果。

### 6. 任务与编辑：用共同需求和允许改动范围验收

- **统一任务书，检查具体缺陷。** [HouseBench](https://arxiv.org/abs/2612.01873)把300个住宅组织为隐藏参考平面的任务书，结合几何拓扑检查与缺陷级评审，覆盖需求、房间、功能组织、交通和采光通风。缺陷位置与建筑师复核应保留下来，便于形成局部编辑指令。

[![把结构构件映射到工具可读的输入](assets/figures/planfinder-polish-evaluation-2026-fig-05.png)](assets/figures/planfinder-polish-evaluation-2026-fig-05.png)

**把结构构件映射到工具可读的输入。** PlanFinder评价研究展示Revit输入墙参照线的调整：红线标记墙线走向，结构凸出部位在输入表达中得到明确处理。比较生成方案时，可同时保留原始构件与实际送入工具的几何。

图5 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **改造自由度决定比较难度。** [教育楼PPO重排](https://doi.org/10.1093/jcde/qwag024)在25个既有房间中重新分配功能；允许移动边界或局部拆改的任务具有更大的设计空间。比较时明确允许的动作，并分别报告房间中心距离、门路径距离、人员总行程和实际修改量。


[![用同一批参考住宅确定比较对象](assets/figures/planfinder-polish-evaluation-2026-fig-02.png)](assets/figures/planfinder-polish-evaluation-2026-fig-02.png)

**用同一批参考住宅确定比较对象。** PlanFinder研究把九个参考住宅按面积与户型并列，图内保留各单元标识、尺寸和构件。统一任务书时，可据此核对外轮廓、入口、窗与固定设施等输入条件。

图2 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 数据集与评价

## 数据集与评价资源

| 资源 | 核心用途 | 原始入口 | 比较时应核查 |
| --- | --- | --- | --- |
| RPLAN | 数据驱动住宅平面生成，约 80k 平面 | [原始论文](https://doi.org/10.1145/3355089.3356556) · [作者数据申请](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform) | 来源与区域、重复户型、门与房间标注、训练测试划分 |
| Tell2Design | 语言条件平面生成 | [ACL 2023](https://aclanthology.org/2023.acl-long.820/) | 指令是否模板化、与 RPLAN 的样本重合、语言条件信息量 |
| MSD | 建筑综合体与复杂整层平面 | [ECCV 2024](https://doi.org/10.1007/978-3-031-73636-0_4) · [Code](https://github.com/caspervanengelenburg/msd) · [Dataset](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) | 房间数、整层结构、复杂度分层，不能与小户型得分直接混排 |
| HouseBench / PlanGrader | 隐藏参考任务书与缺陷级合理性评价 | [2026 预印本](https://arxiv.org/abs/2612.01873) · [评价器与示例任务](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) | 中国住宅习惯为主；阈值和 MLLM 版本需固定；不包含能耗评测 |
| RenoLayout Benchmark | 既有住宅改造与家具布置，200 个案例 | [2026 预印本](https://arxiv.org/abs/2610.21366) | 不可变结构、改造范围、执行几何和局部编辑保持率 |
| MLSTRUCT-FP | 多户整层图纸、墙/楼板标注与解析基线 | [AutCon 2023](https://doi.org/10.1016/j.autcon.2023.105132) · [Data](https://github.com/MLSTRUCT/MLStructFP) | 既有图纸恢复与新布局生成分开；先对齐房间和开口等语义 |
| CubiCasa5k-ScanShift | 同布局不同描绘的配对诊断 | [AutCon 2026](https://doi.org/10.1016/j.autcon.2026.107193) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness) · [Data](https://doi.org/10.5281/zenodo.18890484) | 目标区与背景分别扰动；报告严格定位与拓扑，源码和派生资产许可分开 |

[![从建筑图纸到生成条件](assets/figures/university-research-diffusion-2026-fig-01.png)](assets/figures/university-research-diffusion-2026-fig-01.png)

**从建筑图纸到生成条件。** 平面图经功能区标注、增强与尺度转换，形成边界、几何比例和功能面积等条件。

图1 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



数据复用以各作者发布的许可、版本和训练测试划分为准。

## 指标分别回答什么问题

| 目标 | 适用指标或检查 | 不能由此直接推断 |
| --- | --- | --- |
| 输出格式 | 解析成功率、闭合多边形比例、无效 token 比例 | 建筑合理性 |
| 几何合法性 | 重叠/越界面积、缝隙、最小净宽、尺寸与面积误差 | 功能布局合理性 |
| 拓扑与交通 | 门可达图、入口至全部必要房间的连通率、禁止穿越要求 | 真实疏散合规，除非相应规则也被明确实现 |
| 条件满足 | 房间数、类型、面积、朝向、邻接与编辑要求分别的命中率 | 未指定条件的性能 |
| 视觉与分布 | FID、SSIM、IoU；须固定渲染与样本数 | 规范符合性或可居住性 |
| 多样性 | 固定条件下的图、位置、形状分布；Diversity Score | 无条件采样的多样性可替代条件多样性 |
| 专业偏好 | 盲评胜率、评价者一致性、分组差异 | 未覆盖地区和群体的偏好 |
| 能耗/采光 | 明确气象、材料、使用时程及计算设置后的物理指标 | 图像外观或文字评价可以代替物理模拟 |

这一分层对应 [RFP-A](https://doi.org/10.3390/buildings15101674)、[RLVR](https://aclanthology.org/2026.findings-acl.1326/)、[Boundary-Constrained Diffusion](https://doi.org/10.14428/esann/2026.es2026-75)与 [HouseBench](https://arxiv.org/abs/2612.01873)各自讨论的评价盲区。

## 建议比较协议

固定输入信息、数据划分、坐标单位、房间类别与推理预算。原始输出和经过修复、筛选的输出分别报告；计入失败样本及多次采样次数。局部编辑至少同时报告目标修改成功率和非目标区域保持率。多层或复杂整层任务按规模分层，避免总体均值掩盖高复杂度失败。

## 跨任务比较条件

[FloorplanQA（ICML 2026）](https://proceedings.mlr.press/v306/rodionov26a.html)用于诊断结构化空间理解；[PISF / LayoutBridge（NeurIPS 2026）](https://neurips.cc/virtual/2026/poster/152710)扩展至公共空间与复杂走廊。[GSDiff 作者说明](https://github.com/SizheHu/GSDiff)中的拓扑条件和边界条件交集子集分别为 757 和 378 个样本，各重复 5 次。比较前须核对数据划分，不能因为同用 RPLAN 就默认测试条件一致。

[关键实验与证据](docs/evidence.md)给出输入信息、相似度/合理性分歧、代理评价、开口处理和工具预算的具体例子。

## 代码、模型与数据


代码、模型与数据按公开时间排列。

## HouseBench: Would You Live in a Generated Floor Plan?

[Dataset](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

提供评价器和示例任务格式；完整PlanExam的发布范围见作者仓库。

## AURA: Automated universal floor plan replication for airflow and thermal analysis

[Dataset](https://data.mendeley.com/datasets/3hx2jr44jb/1) · [Code](https://github.com/juliet29/p1gen)

作者案例流程提供模型生成、敏感性分析与绘图代码，调用svg2plan和plan2eplus。

作者发布的三平面案例、天气和EnergyPlus 22.2模型；CC BY 4.0。

## Masked irregular layout planning from partial input with fused modalities

[Code](https://github.com/HangZhangZ/MaskLayout)

## Text-conditioned irregular floorplan generation via composable inpainting diffusion

[Code](https://github.com/HangZhangZ/TextPLAN)

## Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards

[Code](https://github.com/ludolara/floor-plan-rlvr)

## What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation

[Project](https://comfortableworld.github.io/) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld)

训练、预处理、评估和生成脚本可见；GPL-2.0许可文件

## Unified Vector Floorplan Generation via Markup Representation

[Project](https://mapooon.github.io/FMLPage/)

## Floorplan Generation by Alternating Geometry and Semantics Optimization

[Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

## Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

[Project](https://housemind.github.io/) · [Dataset](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

作者项目关联的测试数据分享入口；

## Why floor plan object detection breaks under real scans: a controlled study of robustness limits

[Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6378246) · [Dataset](https://doi.org/10.5281/zenodo.18890484) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness)

提供数据加载、评价与诊断脚本；源码MIT，数据派生资产另受非商业条款约束。精确检查点的可得性以作者Releases为准。

作者仓库关联的CubiCasa5k-ScanShift版本DOI；数据许可CC BY-NC 4.0。

## TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation

[Code](https://github.com/w695874/TLC-PLAN)

## Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones

[Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

## CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation

[Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html) · [Code](https://github.com/franklhj/CG-Floor)

训练、推理与二维转三维代码已可见；

## LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation

[Code](https://github.com/lalalalaxxx/LayoutBridge)

作者实现包含模型、运行与评价目录。

## FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation

[Project](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf)

## Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner

[Code](https://github.com/shidong-wang/DiffPlanner)

## Contrastive Diffusion Guidance for Spatial Inverse Problems

[Project](https://coguide.github.io/) · [Code](https://github.com/coguide/coguide)

作者项目关联的CoGuide代码仓库。

## FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations

[Code](https://github.com/OldDeLorean/FloorplanQA)

## Generative AI in architectural design: Application, data, and evaluation methods

[Project](https://yonsei.elsevierpure.com/en/publications/generative-ai-in-architectural-design-application-data-and-evalua/)

## Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution

[Project](https://hub.hku.hk/handle/10722/382577)

## WAFFLE: Multimodal Floorplan Understanding in the Wild

[Project](https://tau-vailab.github.io/WAFFLE/) · [Dataset](https://github.com/TAU-VAILab/WAFFLE#dataset) · [Code](https://github.com/TAU-VAILab/WAFFLE)

作者仓库提供数据整理、模型微调、推理工具及生成与分割模型入口。

作者数据入口包含图像、可用SVG、OCR和图例元数据；图像权利按各原始来源核对。

## FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting

[Dataset](https://github.com/JongHwa-Shim/FloorDiffusion/blob/master/datasets.zip) · [Code](https://github.com/JongHwa-Shim/FloorDiffusion)

提供LoRA、预处理与基线代码；

作者仓库根见datasets.zip；

## GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation

[Code](https://github.com/SizheHu/GSDiff)

## MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes

[Project](https://caspervanengelenburg.github.io/msd-eccv24-page/) · [Dataset](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings) · [Repository](https://github.com/caspervanengelenburg/msd)

提供数据清理、图提取与使用notebooks。

作者仓库链接的MSD完整数据集；包含图像、几何和访问关系图。

## Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)

[Project](https://bilab.engineering.nyu.edu/projects/ai-arch)

## HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising

[Code](https://github.com/aminshabani/house_diffusion)

## WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs

[Project](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf) · [Code](https://github.com/cgjiahui/WallPlan)

作者仓库提供train、test、utils.py及PDF使用说明。

## Graph2Plan: Learning Floorplan Generation from Layout Graphs

[Dataset](https://github.com/HanHan55/Graph2plan) · [Code](https://github.com/HanHan55/Graph2plan)

原始RPLAN作者主页关联的预处理数据入口；实际数据文件、许可与训练划分须另核

## Data-driven interior plan generation for residential buildings

[Project](https://wutomwu.github.io/publications/2019-DeepLayout/paper.pdf) · [Dataset](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform)

作者提供的数据申请入口；须依原页条件申请，不是直接下载地址

## FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design

[Paper](https://arxiv.org/abs/2609.36064) · [Code](https://github.com/AutodeskAILab/floora)

作者实现提供专用语法tokenizer、数据加载、推理与几何解析接口。


## Papers · 按公开时间倒序

### 综述

- [2025-06 · 发表] **[Generative AI in architectural design: Application, data, and evaluation methods](https://doi.org/10.1016/j.autcon.2025.106174)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106174) · [Project](https://yonsei.elsevierpure.com/en/publications/generative-ai-in-architectural-design-application-data-and-evalua/)

- [2025-04-16 · 发表] **[A review of artificial intelligence methodologies in computational automated generation of high performance floorplans](https://doi.org/10.1038/s44406-025-00002-8)** · npj Clean Energy · [Paper](https://doi.org/10.1038/s44406-025-00002-8)

### 约束求解与先例设计

- [2026-11-30 · 首稿] **[Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528)** · arXiv · [Paper](https://arxiv.org/abs/2612.00528)

- [2026-11-28 · 首稿] **[FloorSight: Constraint-Guided Generation of Floorplan Room Graphs](https://arxiv.org/abs/2611.38814)** · arXiv · [Paper](https://arxiv.org/abs/2611.38814)

- [2026-10-16 · 首次上线] **[Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach](https://doi.org/10.1108/ECAM-06-2026-1251)** · Engineering, Construction and Architectural Management · [Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

- [2026-09-07 · 会期] **[Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency](https://orca.cardiff.ac.uk/id/eprint/187075/)** · eCAADe 2026 · [Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

- [2026-09-07 · 会期] **[Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/)** · eCAADe 2026 · [Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

- [2026-09 · 发表] **[Single-Agent RL approach for path planning and floor plan design in dynamic environments](https://doi.org/10.1016/j.aei.2026.104461)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104461)

- [2026-07-15 · 发表／卷期] **[A deep reinforcement learning-driven method for generating alternative architectural spatial layouts](https://doi.org/10.1016/j.jobe.2026.117198)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117198)

- [2026-07 · 发表／卷期] **[Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings](https://doi.org/10.1016/j.autcon.2026.106878)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.106878)

- [2026-06-19 · 首稿] **[DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159)** · arXiv · [Paper](https://arxiv.org/abs/2606.21159)

- [2026-02 · 发表／卷期] **[Automated generation of housing layouts using graph-rules](https://doi.org/10.1016/j.cag.2025.104506)** · Computers & Graphics · [Paper](https://doi.org/10.1016/j.cag.2025.104506)

- [2026 · 发表／卷期] **[Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)** · KIISE Transactions on Computing Practices · [Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

- [2025-11 · 发表] **[Controllable and flexible residential floor plan layout design based on multi-agent deep reinforcement learning with layout prior size and similar experience abandon](https://doi.org/10.1016/j.aei.2025.103702)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2025.103702)

- [2024-12-15 · 发表] **[Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution](https://doi.org/10.1016/j.eswa.2024.125167)** · Expert Systems with Applications · [Paper](https://doi.org/10.1016/j.eswa.2024.125167) · [Project](https://hub.hku.hk/handle/10722/382577)

### 图与对抗生成

- [2026-09-08 · 公开时间] **[Gradient-based representation for open-plan residential layout generation with architectural evaluation](https://doi.org/10.1016/j.foar.2026.07.013)** · Frontiers of Architectural Research · [Paper](https://doi.org/10.1016/j.foar.2026.07.013)

- [2026-09 · 发表] **[HyperMB: A hypergraph representation and learning framework for modular building layout design decisions](https://doi.org/10.1016/j.aei.2026.104799)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104799)

- [2026-06-03 · 首次上线] **[Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow](https://doi.org/10.1007/s44223-026-00123-9)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00123-9)

- [2026-06 · 发表／卷期] **[Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

- [2026-04-06 · 公开时间] **[A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes](https://doi.org/10.1080/17452007.2026.2651208)** · Architectural Engineering and Design Management · [Paper](https://doi.org/10.1080/17452007.2026.2651208)

- [2026-03-30 · 首次上线] **[Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

### 扩散与矢量生成

- [2026-12 · 发表／卷期] **[Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement](https://doi.org/10.1016/j.compind.2026.104527)** · Computers in Industry · [Paper](https://doi.org/10.1016/j.compind.2026.104527)

- [2026-11 · 发表／卷期] **[FreeLayout: Free range multi-modal input to free form floorplan generation](https://doi.org/10.1016/j.aei.2026.105110)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.105110)

- [2026-10 · 发表／卷期] **[Masked irregular layout planning from partial input with fused modalities](https://doi.org/10.1016/j.autcon.2026.107120)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

- [2026-07-13 · 首次上线] **[Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766)** · IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

- [2026-06-11 · 上线] **[Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model](https://www.mdpi.com/2075-5309/16/12/2348)** · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/12/2348)

[![条件生成的平面方案](assets/figures/university-research-diffusion-2026-fig-04.png)](assets/figures/university-research-diffusion-2026-fig-04.png)

**条件生成的平面方案。** 同一边界条件下对照真实布局及不同模型的功能分区输出，观察交通组织、区域形状和空间配置。

图4 · Zimo Chen et al. · [Paper](https://www.mdpi.com/2075-5309/16/12/2348) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


- [2026-05 · 公开时间] **[C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model](https://ieeexplore.ieee.org/document/11582704/)** · CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582704/)

- [2026-02-23 · 首稿] · 发表 2026-07 **[Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/tvcg.2026.3665422)** · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/tvcg.2026.3665422)

- [2026-02-06 · 首稿] · 发表 2026-03-30 **[TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation](https://doi.org/10.1111/cgf.70360)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

- [2026-02-02 · 首稿] · 发表 2026 **[Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://doi.org/10.14428/esann/2026.es2026-75)** · ESANN 2026 · [Paper](https://doi.org/10.14428/esann/2026.es2026-75)

- [2026-01-29 · 首次上线] **[FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs](https://doi.org/10.3390/buildings16030558)** · Buildings · [Paper](https://doi.org/10.3390/buildings16030558)


- [2026 · 发表／卷期] **[LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation](https://neurips.cc/virtual/2026/poster/152710)** · NeurIPS 2026 主会 · [Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

- [2026 · 发表／卷期] **[CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

- [2025-10-27 · 发表] **[FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation](https://doi.org/10.1145/3746027.3754556)** · ACM Multimedia 2025 · [Paper](https://doi.org/10.1145/3746027.3754556) · [Project](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf)

- [2025-10 · 发表] **[Unified residential floor plan generation with multimodal inputs](https://doi.org/10.1016/j.autcon.2025.106408)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106408)

- [2025-10 · 发表] **[Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner](https://doi.org/10.1109/TVCG.2025.3559682)** · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/TVCG.2025.3559682) · [Code](https://github.com/shidong-wang/DiffPlanner)

- [2025-09-30 · 首稿] · 发表 2026 **[Contrastive Diffusion Guidance for Spatial Inverse Problems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html)** · ICLR 2026 主会 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

- [2025-09 · 发表] **[Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model](https://doi.org/10.1016/j.autcon.2025.106332)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106332)

- [2024-10-28 · 发表] **[Cons2Plan: Vector Floorplan Generation from Various Conditions via a Learning Framework based on Conditional Diffusion Models](https://doi.org/10.1145/3664647.3680681)** · ACM Multimedia 2024 · [Paper](https://doi.org/10.1145/3664647.3680681)

- [2024-10 · 发表] **[FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting](https://doi.org/10.1016/j.jobe.2024.110320)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2024.110320) · [Code](https://github.com/JongHwa-Shim/FloorDiffusion) · [Data](https://github.com/JongHwa-Shim/FloorDiffusion/blob/master/datasets.zip)

- [2024-08-29 · 首稿] · 发表 2025-04-11 **[GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904)** · AAAI 2025 · [Paper](https://doi.org/10.1609/aaai.v39i16.33904) · [Code](https://github.com/SizheHu/GSDiff)

- [2024 · 发表／卷期] **[MaskPLAN: Masked Generative Layout Planning from Partial Input](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)** · CVPR 2024 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

### 语言与交互设计

- [2026-12-03 · 首稿] **[CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory](https://arxiv.org/abs/2612.05197)** · arXiv · [Paper](https://arxiv.org/abs/2612.05197)

- [2026-10-15 · 首稿] **[RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366)** · arXiv · [Paper](https://arxiv.org/abs/2610.21366)

- [2026-10-15 · 上线] **[An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations](https://link.springer.com/article/10.1007/s44163-026-02481-9)** · Discover Artificial Intelligence · [Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

- [2026-09-28 · 首稿] **[FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design](https://arxiv.org/abs/2609.36064)** · arXiv · [Paper](https://arxiv.org/abs/2609.36064) · [Code](https://github.com/AutodeskAILab/floora)

- [2026-08-07 · 首次上线] **[A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning](https://doi.org/10.1061/JCCEE5.CPENG-7723)** · Journal of Computing in Civil Engineering · [Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

- [2026-06-05 · 首次上线] **[Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

- [2026-06-04 · 首稿] · 发表 2026-09-13 **[HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3)** · ECCV 2026 · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

- [2026-06 · 发表／卷期] **[ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091)** · Information Fusion · [Paper](https://doi.org/10.1016/j.inffus.2025.104091)

- [2026-05-18 · 首稿] **[HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932)** · arXiv · [Paper](https://arxiv.org/abs/2605.18932)

- [2026-05-13 · 首稿] · 发表 2026-07 **[Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://aclanthology.org/2026.findings-acl.1326/)** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

- [2026-04-06 · 首稿] **[Unified Vector Floorplan Generation via Markup Representation](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

- [2026-03-12 · 首稿] **[Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

- [2026-01-22 · 首次上线] **[A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2)** · AI for Architecture · CDAC 2024 proceedings (2026) · [Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

- [2025-12 · 发表] **[LLM-based framework for automated and customized floor plan design](https://doi.org/10.1016/j.autcon.2025.106512)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106512)

- [2025-12 · 发表] **[FlexPlan: High-flexibility interactive floorplan design based on ArchiGraph](https://doi.org/10.1016/j.gmod.2025.101303)** · Graphical Models · [Paper](https://doi.org/10.1016/j.gmod.2025.101303)

- [2025-08 · 发表] **[Prompts to layouts: Hybrid graph neural network and agent-based model for generative architectural design](https://doi.org/10.1016/j.autcon.2025.106253)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106253)

- [2025-06-12 · 首稿] **[FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)** · eCAADe 2025 · [Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

- [2025 · 书目年] **[FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation](https://aclanthology.org/2025.acl-long.331/)** · ACL 2025 主会 · [Paper](https://aclanthology.org/2025.acl-long.331/)

- [2025 · 书目年] **[CARD: Cross-modal Agent Framework for Generative and Editable Residential Design](https://aclanthology.org/2025.emnlp-main.473/)** · EMNLP 2025 主会 · [Paper](https://aclanthology.org/2025.emnlp-main.473/)

- [2024-11-19 · 首稿] · 发表 2026 **[HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417)** · AAAI 2026 · [Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

### 性能驱动设计

- [2026-12-01 · 发表] **[AURA: Automated universal floor plan replication for airflow and thermal analysis](https://doi.org/10.1016/j.buildenv.2026.115387)** · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115387) · [Code](https://github.com/juliet29/p1gen) · [Data](https://data.mendeley.com/datasets/3hx2jr44jb/1)

- [2026-12-01 · 发表／卷期] **[Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357)** · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

- [2026-10-01 · 发表／卷期] **[Cascaded generative design framework for modular prefabricated buildings involving multi-performance response](https://doi.org/10.1016/j.enbuild.2026.117818)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

- [2026-09 · 发表] **[An integrated intelligent design framework for modular buildings: From multi-shape layout generation to structural performance comparison](https://doi.org/10.1016/j.jobe.2026.117382)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117382)

- [2026-07-11 · 公开时间] **[A visual privacy-aware plan layout generation framework](https://doi.org/10.1080/13467581.2026.2686914)** · Journal of Asian Architecture and Building Engineering · [Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

- [2026-05-26 · 首次上线] **[Automated Building Layout Generation and Evaluation through Stakeholder Values](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)** · Journal of Architectural Engineering · [Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

- [2026-04-26 · 会期] **[Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

- [2026-04-09 · 首稿] **[What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation](https://diglib.eg.org/handle/10.2312/egs20261019)** · Eurographics 2026 Short Papers · [Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

- [2026-04 · 发表／卷期] **[Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning](https://doi.org/10.1016/j.dibe.2026.100934)** · Developments in the Built Environment · [Paper](https://doi.org/10.1016/j.dibe.2026.100934)

- [2026-03-12 · 首次上线] **[The application of a deep reinforcement learning method in performance-based building renovation](https://doi.org/10.1093/jcde/qwag024)** · Journal of Computational Design and Engineering · [Paper](https://doi.org/10.1093/jcde/qwag024)

- [2026-02-22 · 首次上线] **[Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics](https://doi.org/10.1016/j.enbuild.2026.117213)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

- [2026-02-01 · 发表／卷期] **[Residential-ECG: AI-driven one-step generation of low-energy residential floor plans](https://doi.org/10.1016/j.scs.2026.107134)** · Sustainable Cities and Society · [Paper](https://doi.org/10.1016/j.scs.2026.107134)

- [2025-12-23 · 首次上线] **[Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones](https://doi.org/10.1016/j.jobe.2025.115028)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

- [2025-12 · 发表] **[Automated simulation modeling and sustainable performance evaluation for flat layout design](https://doi.org/10.1016/j.autcon.2025.106556)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106556)

- [2025-11-29 · 首稿] **[GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)** · CVPR 2026 Findings · [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

- [2025-08-26 · 发表] **[AI-based generation and optimization of energy-efficient residential layouts controlled by contour and room number](https://doi.org/10.1007/s12273-025-1337-4)** · Building Simulation · [Paper](https://doi.org/10.1007/s12273-025-1337-4)

### 数据与评价

- [2026-12-01 · 首稿] **[HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873)** · arXiv · [Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

- [2026-11 · 发表] **[Room-level conditional graph neural networks for shear wall layout generation in high-rise buildings](https://doi.org/10.1016/j.autcon.2026.107189)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107189)

- [2026-10 · 发表] **[BlueprintAgent: Constraint-Triggered Targeted Revisits for Simulation-Ready Generation from Scanned Structural Blueprints](https://aclanthology.org/2026.findings-emnlp.634/)** · EMNLP 2026 Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.634/)

- [2026-08-26 · 发表] **[A Unified Engineering–Semantic Framework for Transforming AI-Generated Residential Floor Plans into CAD Drawings and BIM Models](https://doi.org/10.3390/buildings16173422)** · Buildings · [Paper](https://doi.org/10.3390/buildings16173422)


[![从房间拓扑到门墙对象逐层核对](assets/figures/engineering-semantic-cad-bim-fig-03.png)](assets/figures/engineering-semantic-cad-bim-fig-03.png)

**从房间拓扑到门墙对象逐层核对。** TopoPlan从House-GAN++输出提取房间、邻接和开口关系，经坐标与墙轴整理生成工程语义对象。图中分开解析、清理与对象生成，可将各阶段的转换结果逐项对照。

图3 · Yujia Xie et al. · [Paper](https://www.mdpi.com/2075-5309/16/17/3422) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- [2026-07-07 · 首稿] **[Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation](https://arxiv.org/abs/2607.06483)** · arXiv · [Paper](https://arxiv.org/abs/2607.06483)

- [2026-06-24 · 上线] **[AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing](https://www.mdpi.com/2075-5309/16/13/2502)** · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/13/2502)


[![把候选生成、规则评价与人工判断分开](assets/figures/planfinder-polish-evaluation-2026-fig-03.png)](assets/figures/planfinder-polish-evaluation-2026-fig-03.png)

**把候选生成、规则评价与人工判断分开。** PlanFinder协议将输入平面、强制与补充标准、设计师评审接入同一对照流程；每个住宅生成2–3个候选。比较结果时，可同时追踪候选筛选、建筑条件与评价矩阵。

图3 · Jan Szot et al. · [Paper](https://www.mdpi.com/2075-5309/16/13/2502) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- [2026-05-15 · 发表／卷期] **[Deep learning and computer vision for small residential space layout generation and quantitative evaluation](https://doi.org/10.1016/j.jobe.2026.116144)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.116144)

- [2026-04-26 · 会期] **[Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

- [2026-03-12 · 首次上线] **[Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning](https://doi.org/10.1007/s44223-026-00114-w)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00114-w)

- [2026-03-09 · 上线] · 发表 2026-11 **[Why floor plan object detection breaks under real scans: a controlled study of robustness limits](https://doi.org/10.1016/j.autcon.2026.107193)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107193) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness) · [Project](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6378246) · [Data](https://doi.org/10.5281/zenodo.18890484)

- [2026-02-26 · 首稿] **[Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement](https://arxiv.org/abs/2602.22507)** · arXiv · [Paper](https://arxiv.org/abs/2602.22507)

- [2026-02 · 发表] **[Predicting building layout structure and features via planar duality and graph neural networks](https://doi.org/10.1016/j.autcon.2025.106681)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106681)

- [2026-01 · 发表] **[Multimodal integration for advanced floor plan symbol spotting](https://doi.org/10.1016/j.autcon.2025.106659)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106659)

- [2025-07-10 · 首稿] **[FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations](https://proceedings.mlr.press/v306/rodionov26a.html)** · ICML 2026 主会 · [Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

- [2024-12-01 · 首稿] · 发表 2025-02 **[WAFFLE: Multimodal Floorplan Understanding in the Wild](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html)** · WACV 2025 · [Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

- [2024-10-09 · 上线] · 发表 2025-06 **[Floor plan generation: The interplay among data, machine, and designer](https://doi.org/10.1177/14780771241290649)** · International Journal of Architectural Computing · [Paper](https://doi.org/10.1177/14780771241290649)

- [2024-07-14 · 首稿] · 发表 2024-11-05 **[MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes](https://doi.org/10.1007/978-3-031-73636-0_4)** · ECCV 2024 · [Paper](https://doi.org/10.1007/978-3-031-73636-0_4) · [Code](https://github.com/caspervanengelenburg/msd) · [Project](https://caspervanengelenburg.github.io/msd-eccv24-page/) · [Data](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings)

- [2024-02 · 发表] **[Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)](https://doi.org/10.1016/j.autcon.2023.105243)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2023.105243) · [Project](https://bilab.engineering.nyu.edu/projects/ai-arch)

### 经典与基础

- [2023 · 书目年] **[HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html)** · CVPR 2023 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) · [Code](https://github.com/aminshabani/house_diffusion)

- [2022-07-22 · 发表] **[WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs](https://doi.org/10.1145/3528223.3530135)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3528223.3530135) · [Code](https://github.com/cgjiahui/WallPlan) · [Project](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf)

- [2021-10 · 发表] **[Generative Layout Modeling using Constraint Graphs](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)** · ICCV 2021 主会 · [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)

- [2020-04-27 · 首稿] · 发表 2020-08-12 **[Graph2Plan: Learning Floorplan Generation from Layout Graphs](https://doi.org/10.1145/3386569.3392391)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3386569.3392391) · [Code](https://github.com/HanHan55/Graph2plan) · [Data](https://github.com/HanHan55/Graph2plan)

- [2019-11-08 · 发表] **[Data-driven interior plan generation for residential buildings](https://doi.org/10.1145/3355089.3356556)** · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3355089.3356556) · [Project](https://wutomwu.github.io/publications/2019-DeepLayout/paper.pdf) · [Data](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform)


## 来源索引

### CSCWD 2026 (1)




- [2026-05 · 公开时间] **[C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model](https://ieeexplore.ieee.org/document/11582704/)** · CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582704/)

### Architectural Engineering and Design Management (1)




- [2026-04-06 · 公开时间] **[A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes](https://doi.org/10.1080/17452007.2026.2651208)** · Architectural Engineering and Design Management · [Paper](https://doi.org/10.1080/17452007.2026.2651208)

### Frontiers of Architectural Research (1)




- [2026-09-08 · 公开时间] **[Gradient-based representation for open-plan residential layout generation with architectural evaluation](https://doi.org/10.1016/j.foar.2026.07.013)** · Frontiers of Architectural Research · [Paper](https://doi.org/10.1016/j.foar.2026.07.013)

### Journal of Asian Architecture and Building Engineering (1)




- [2026-07-11 · 公开时间] **[A visual privacy-aware plan layout generation framework](https://doi.org/10.1080/13467581.2026.2686914)** · Journal of Asian Architecture and Building Engineering · [Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

### AAAI 2025 (1)




- [2024-08-29 · 首稿] · 发表 2025-04-11 [GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation](https://doi.org/10.1609/aaai.v39i16.33904)

### AAAI 2026 (1)




- [2024-11-19 · 首稿] · 发表 2026 **[HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417)** · AAAI 2026 · [Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

### ACL 2025 主会 (1)




- [2025 · 书目年] [FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation](https://aclanthology.org/2025.acl-long.331/)

### ACL 2026 Findings (1)




- [2026-05-13 · 首稿] · 发表 2026-07 **[Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://aclanthology.org/2026.findings-acl.1326/)** · ACL 2026 Findings · [Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

### ACM Multimedia 2024 (1)




- [2024-10-28 · 发表] [Cons2Plan: Vector Floorplan Generation from Various Conditions via a Learning Framework based on Conditional Diffusion Models](https://doi.org/10.1145/3664647.3680681)

### ACM Multimedia 2025 (1)




- [2025-10-27 · 发表] [FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation](https://doi.org/10.1145/3746027.3754556)

### ACM Transactions on Graphics (3)




- [2022-07-22 · 发表] [WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs](https://doi.org/10.1145/3528223.3530135)

- [2020-04-27 · 首稿] · 发表 2020-08-12 [Graph2Plan: Learning Floorplan Generation from Layout Graphs](https://doi.org/10.1145/3386569.3392391)

- [2019-11-08 · 发表] [Data-driven interior plan generation for residential buildings](https://doi.org/10.1145/3355089.3356556)

### Advanced Engineering Informatics (4)




- [2026-11 · 发表／卷期] **[FreeLayout: Free range multi-modal input to free form floorplan generation](https://doi.org/10.1016/j.aei.2026.105110)** · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.105110)

- [2026-09 · 发表] [HyperMB: A hypergraph representation and learning framework for modular building layout design decisions](https://doi.org/10.1016/j.aei.2026.104799)

- [2026-09 · 发表] [Single-Agent RL approach for path planning and floor plan design in dynamic environments](https://doi.org/10.1016/j.aei.2026.104461)

- [2025-11 · 发表] [Controllable and flexible residential floor plan layout design based on multi-agent deep reinforcement learning with layout prior size and similar experience abandon](https://doi.org/10.1016/j.aei.2025.103702)

### Automation in Construction (14)




- [2026-11 · 发表] [Room-level conditional graph neural networks for shear wall layout generation in high-rise buildings](https://doi.org/10.1016/j.autcon.2026.107189)

- [2026-10 · 发表／卷期] **[Masked irregular layout planning from partial input with fused modalities](https://doi.org/10.1016/j.autcon.2026.107120)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

- [2026-06-05 · 首次上线] **[Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

- [2026-07 · 发表／卷期] **[Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings](https://doi.org/10.1016/j.autcon.2026.106878)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.106878)

- [2026-03-09 · 上线] · 发表 2026-11 [Why floor plan object detection breaks under real scans: a controlled study of robustness limits](https://doi.org/10.1016/j.autcon.2026.107193)

- [2026-02 · 发表] [Predicting building layout structure and features via planar duality and graph neural networks](https://doi.org/10.1016/j.autcon.2025.106681)

- [2026-01 · 发表] [Multimodal integration for advanced floor plan symbol spotting](https://doi.org/10.1016/j.autcon.2025.106659)

- [2025-12 · 发表] [Automated simulation modeling and sustainable performance evaluation for flat layout design](https://doi.org/10.1016/j.autcon.2025.106556)

- [2025-12 · 发表] [LLM-based framework for automated and customized floor plan design](https://doi.org/10.1016/j.autcon.2025.106512)

- [2025-10 · 发表] [Unified residential floor plan generation with multimodal inputs](https://doi.org/10.1016/j.autcon.2025.106408)

- [2025-09 · 发表] [Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model](https://doi.org/10.1016/j.autcon.2025.106332)

- [2025-08 · 发表] [Prompts to layouts: Hybrid graph neural network and agent-based model for generative architectural design](https://doi.org/10.1016/j.autcon.2025.106253)

- [2025-06 · 发表] [Generative AI in architectural design: Application, data, and evaluation methods](https://doi.org/10.1016/j.autcon.2025.106174)

- [2024-02 · 发表] [Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)](https://doi.org/10.1016/j.autcon.2023.105243)

### Building Simulation (1)




- [2025-08-26 · 发表] [AI-based generation and optimization of energy-efficient residential layouts controlled by contour and room number](https://doi.org/10.1007/s12273-025-1337-4)

### Building and Environment (2)




- [2026-12-01 · 发表] [AURA: Automated universal floor plan replication for airflow and thermal analysis](https://doi.org/10.1016/j.buildenv.2026.115387)

- [2026-12-01 · 发表／卷期] **[Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357)** · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

### Buildings (4)




- [2026-08-26 · 发表] [A Unified Engineering–Semantic Framework for Transforming AI-Generated Residential Floor Plans into CAD Drawings and BIM Models](https://doi.org/10.3390/buildings16173422)

- [2026-06-24 · 上线] [AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing](https://www.mdpi.com/2075-5309/16/13/2502)

- [2026-06-11 · 上线] [Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model](https://www.mdpi.com/2075-5309/16/12/2348)

- [2026-01-29 · 首次上线] **[FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs](https://doi.org/10.3390/buildings16030558)** · Buildings · [Paper](https://doi.org/10.3390/buildings16030558)

### CVPR 2023 主会 (1)




- [2023 · 书目年] [HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html)

### CVPR 2024 主会 (1)




- [2024 · 发表／卷期] **[MaskPLAN: Masked Generative Layout Planning from Partial Input](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)** · CVPR 2024 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

### CVPR 2026 Findings (1)




- [2025-11-29 · 首稿] **[GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)** · CVPR 2026 Findings · [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

### CVPR 2026 主会 (4)




- [2026-06 · 发表／卷期] **[Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

- [2026-04-06 · 首稿] **[Unified Vector Floorplan Generation via Markup Representation](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

- [2026-03-12 · 首稿] **[Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

- [2026 · 发表／卷期] **[CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html)** · CVPR 2026 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

### Computer Graphics Forum 2026 (2)




- [2026-03-30 · 首次上线] **[Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

- [2026-02-06 · 首稿] · 发表 2026-03-30 **[TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation](https://doi.org/10.1111/cgf.70360)** · Computer Graphics Forum 2026 · [Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

### Developments in the Built Environment (1)




- [2026-04 · 发表／卷期] **[Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning](https://doi.org/10.1016/j.dibe.2026.100934)** · Developments in the Built Environment · [Paper](https://doi.org/10.1016/j.dibe.2026.100934)

### Discover Artificial Intelligence (1)




- [2026-10-15 · 上线] [An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations](https://link.springer.com/article/10.1007/s44163-026-02481-9)

### ECCV 2024 (1)




- [2024-07-14 · 首稿] · 发表 2024-11-05 [MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes](https://doi.org/10.1007/978-3-031-73636-0_4)

### EMNLP 2025 主会 (1)




- [2025 · 书目年] [CARD: Cross-modal Agent Framework for Generative and Editable Residential Design](https://aclanthology.org/2025.emnlp-main.473/)

### EMNLP 2026 Findings (1)




- [2026-10 · 发表] [BlueprintAgent: Constraint-Triggered Targeted Revisits for Simulation-Ready Generation from Scanned Structural Blueprints](https://aclanthology.org/2026.findings-emnlp.634/)

### ESANN 2026 (1)




- [2026-02-02 · 首稿] · 发表 2026 **[Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://doi.org/10.14428/esann/2026.es2026-75)** · ESANN 2026 · [Paper](https://doi.org/10.14428/esann/2026.es2026-75)

### Eurographics 2026 Short Papers (1)




- [2026-04-09 · 首稿] **[What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation](https://diglib.eg.org/handle/10.2312/egs20261019)** · Eurographics 2026 Short Papers · [Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

### Expert Systems with Applications (1)




- [2024-12-15 · 发表] [Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution](https://doi.org/10.1016/j.eswa.2024.125167)

### Graphical Models (1)




- [2025-12 · 发表] [FlexPlan: High-flexibility interactive floorplan design based on ArchiGraph](https://doi.org/10.1016/j.gmod.2025.101303)

### ICCV 2021 主会 (1)




- [2021-10 · 发表] [Generative Layout Modeling using Constraint Graphs](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)

### ICLR 2026 主会 (1)




- [2025-09-30 · 首稿] · 发表 2026 **[Contrastive Diffusion Guidance for Spatial Inverse Problems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html)** · ICLR 2026 主会 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

### ICML 2026 主会 (1)




- [2025-07-10 · 首稿] **[FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations](https://proceedings.mlr.press/v306/rodionov26a.html)** · ICML 2026 主会 · [Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

### IEEE Transactions on Visualization and Computer Graphics (2)




- [2026-02-23 · 首稿] · 发表 2026-07 **[Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/tvcg.2026.3665422)** · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/tvcg.2026.3665422)

- [2025-10 · 发表] [Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner](https://doi.org/10.1109/TVCG.2025.3559682)

### Information Fusion (1)




- [2026-06 · 发表／卷期] **[ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091)** · Information Fusion · [Paper](https://doi.org/10.1016/j.inffus.2025.104091)

### International Journal of Architectural Computing (1)




- [2024-10-09 · 上线] · 发表 2025-06 [Floor plan generation: The interplay among data, machine, and designer](https://doi.org/10.1177/14780771241290649)

### Journal of Building Engineering (5)




- [2026-09 · 发表] [An integrated intelligent design framework for modular buildings: From multi-shape layout generation to structural performance comparison](https://doi.org/10.1016/j.jobe.2026.117382)

- [2026-07-15 · 发表／卷期] **[A deep reinforcement learning-driven method for generating alternative architectural spatial layouts](https://doi.org/10.1016/j.jobe.2026.117198)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117198)

- [2026-05-15 · 发表／卷期] **[Deep learning and computer vision for small residential space layout generation and quantitative evaluation](https://doi.org/10.1016/j.jobe.2026.116144)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.116144)

- [2025-12-23 · 首次上线] **[Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones](https://doi.org/10.1016/j.jobe.2025.115028)** · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

- [2024-10 · 发表] [FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting](https://doi.org/10.1016/j.jobe.2024.110320)

### NeurIPS 2026 主会 (1)




- [2026 · 发表／卷期] **[LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation](https://neurips.cc/virtual/2026/poster/152710)** · NeurIPS 2026 主会 · [Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

### Sustainable Cities and Society (1)




- [2026-02-01 · 发表／卷期] **[Residential-ECG: AI-driven one-step generation of low-energy residential floor plans](https://doi.org/10.1016/j.scs.2026.107134)** · Sustainable Cities and Society · [Paper](https://doi.org/10.1016/j.scs.2026.107134)

### WACV 2025 (1)




- [2024-12-01 · 首稿] · 发表 2025-02 **[WAFFLE: Multimodal Floorplan Understanding in the Wild](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html)** · WACV 2025 · [Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

### arXiv (10)




- [2026-12-03 · 首稿] [CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory](https://arxiv.org/abs/2612.05197)

- [2026-12-01 · 首稿] **[HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873)** · arXiv · [Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

- [2026-11-30 · 首稿] **[Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528)** · arXiv · [Paper](https://arxiv.org/abs/2612.00528)

- [2026-11-28 · 首稿] **[FloorSight: Constraint-Guided Generation of Floorplan Room Graphs](https://arxiv.org/abs/2611.38814)** · arXiv · [Paper](https://arxiv.org/abs/2611.38814)

- [2026-10-15 · 首稿] **[RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366)** · arXiv · [Paper](https://arxiv.org/abs/2610.21366)

- [2026-09-28 · 首稿] [FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design](https://arxiv.org/abs/2609.36064)

- [2026-07-07 · 首稿] **[Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation](https://arxiv.org/abs/2607.06483)** · arXiv · [Paper](https://arxiv.org/abs/2607.06483)

- [2026-06-19 · 首稿] **[DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159)** · arXiv · [Paper](https://arxiv.org/abs/2606.21159)

- [2026-05-18 · 首稿] **[HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932)** · arXiv · [Paper](https://arxiv.org/abs/2605.18932)

- [2026-02-26 · 首稿] **[Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement](https://arxiv.org/abs/2602.22507)** · arXiv · [Paper](https://arxiv.org/abs/2602.22507)

### eCAADe 2025 (1)




- [2025-06-12 · 首稿] **[FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)** · eCAADe 2025 · [Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

### npj Clean Energy (1)




- [2025-04-16 · 发表] [A review of artificial intelligence methodologies in computational automated generation of high performance floorplans](https://doi.org/10.1038/s44406-025-00002-8)

### KIISE Transactions on Computing Practices (1)



- [2026 · 发表／卷期] **[Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)** · KIISE Transactions on Computing Practices · [Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

### Energy and Buildings (2)



- [2026-10-01 · 发表／卷期] **[Cascaded generative design framework for modular prefabricated buildings involving multi-performance response](https://doi.org/10.1016/j.enbuild.2026.117818)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117818)


- [2026-02-22 · 首次上线] **[Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics](https://doi.org/10.1016/j.enbuild.2026.117213)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

### ECCV 2026 (1)



- [2026-06-04 · 首稿] · 发表 2026-09-13 **[HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3)** · ECCV 2026 · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

### Engineering, Construction and Architectural Management (1)



- [2026-10-16 · 首次上线] **[Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach](https://doi.org/10.1108/ECAM-06-2026-1251)** · Engineering, Construction and Architectural Management · [Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

### Journal of Computing in Civil Engineering (1)



- [2026-08-07 · 首次上线] **[A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning](https://doi.org/10.1061/JCCEE5.CPENG-7723)** · Journal of Computing in Civil Engineering · [Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

### Computers in Industry (1)



- [2026-12 · 发表／卷期] **[Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement](https://doi.org/10.1016/j.compind.2026.104527)** · Computers in Industry · [Paper](https://doi.org/10.1016/j.compind.2026.104527)

### Architectural Intelligence (2)


- [2026-03-12 · 首次上线] **[Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning](https://doi.org/10.1007/s44223-026-00114-w)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00114-w)



- [2026-06-03 · 首次上线] **[Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow](https://doi.org/10.1007/s44223-026-00123-9)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00123-9)

### Journal of Computational Design and Engineering (1)


- [2026-03-12 · 首次上线] **[The application of a deep reinforcement learning method in performance-based building renovation](https://doi.org/10.1093/jcde/qwag024)** · Journal of Computational Design and Engineering · [Paper](https://doi.org/10.1093/jcde/qwag024)

### Computers & Graphics (1)


- [2026-02 · 发表／卷期] **[Automated generation of housing layouts using graph-rules](https://doi.org/10.1016/j.cag.2025.104506)** · Computers & Graphics · [Paper](https://doi.org/10.1016/j.cag.2025.104506)

### eCAADe 2026 (2)

- [2026-09-07 · 会期] **[Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/)** · eCAADe 2026 · [Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)


- [2026-09-07 · 会期] **[Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency](https://orca.cardiff.ac.uk/id/eprint/187075/)** · eCAADe 2026 · [Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

### CAADRIA 2026 (2)

- [2026-04-26 · 会期] **[Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)


- [2026-04-26 · 会期] **[Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

### Journal of Architectural Engineering (1)

- [2026-05-26 · 首次上线] **[Automated Building Layout Generation and Evaluation through Stakeholder Values](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)** · Journal of Architectural Engineering · [Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

### AI for Architecture · CDAC 2024 proceedings (2026) (1)

- [2026-01-22 · 首次上线] **[A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2)** · AI for Architecture · CDAC 2024 proceedings (2026) · [Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

### IEEE Access (1)

- [2026-07-13 · 首次上线] **[Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766)** · IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

