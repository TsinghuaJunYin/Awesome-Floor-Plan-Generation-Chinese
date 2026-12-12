# 研究数据与评价协议

[协议JSON](../data/protocol-register.json) · [协议CSV](../data/protocol-register.csv) · [比较设计](../data/comparison-designs.json)

## Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model

[Paper](https://www.mdpi.com/2075-5309/16/12/2348)

建筑边界掩码与功能面积比例 → 语义布局与分层DXF

10个测试项目均未参与训练

联合成功采用面积误差<6%、边界一致>90%、交通连通>80%；专家评审每项目200选4。

**预算。** 500轮，批量4，RTX3090

## FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design

[Paper](https://arxiv.org/abs/2609.36064)

领域语法表达的建筑体量 → 带语义标签的空间几何

合成与OSM各2000测试提示；人工100输入=50+50

人工100输入、10评价者，置信区间按输入聚类；pass@k与偏好分别报告。

**预算。** 后训练3随机种子、评价5随机种子；API对照单次推理

## CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

[Paper](https://arxiv.org/abs/2612.05197)

初始平面、当前需求与一次修改指令 → 完成修改并保留兼容条件的平面

每数据集200单次更新；记忆比较20固定测试与180来源

接受度=(新需求满足+兼容需求保持+2×几何)/4；功能使用单列。

**预算。** 相同修改与工作流接口；记忆检查点0/60/120/180

## An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations

[Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

住宅任务书与结构化规则 → SVG房间几何

单层studio–3BHK；文本和图条件协议分开

累计消融给出顺序条件下的增量；规则库已收录条款与生成内实际检查项分开。

**预算。** 骨干比较每调用8192token、3次修正；一般流程上限3–5次

## AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing

[Paper](https://www.mdpi.com/2075-5309/16/13/2502)

户型几何与固定结构开口 → 生成平面与逐项评分

每单元选定生成候选与人工参考成对比较

二值、加权和强制项评分分开；结果描述筛选后的候选。

**预算。** 每单元生成2–3个变体，保留筛选和修正工作量

[数据与指标总览](benchmarks.md)


## C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model

[Paper](https://ieeexplore.ieee.org/document/11582704/)

在RPLAN任务评价几何约束、空间兼容与生成质量；投影步骤、最终相交约束及推理预算分别记录。

**比较设计。** 固定去噪器和条件，比较逐步投影、仅末步投影及原始输出，分别测边界、面积、相交、兼容性和有效候选耗时。

## A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes

[Paper](https://doi.org/10.1080/17452007.2026.2651208)

RPLAN原型以生成真实性和工作流展示组织评价；图关系、矢量几何与BIM对象各有对应的有效性。

**比较设计。** 固定输入关系图，逐层保存矢量、房间边界及Revit对象，比较转换前后的邻接、开口和局部修改保持，并记录修复成本。

## Gradient-based representation for open-plan residential layout generation with architectural evaluation

[Paper](https://doi.org/10.1016/j.foar.2026.07.013)

正交与非正交几何分别比较墙体碎片、整合及公共私密层级；连续场到矢量的阈值和构件化过程属于评价条件。

**比较设计。** 在同一生成器、数据和几何下对照离散标签与连续场，并对矢量化阈值作敏感性分析，记录碎片、通行及层级关系。

## A visual privacy-aware plan layout generation framework

[Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

256×512输入为边界、墙和入口，输出为功能设施分区；300轮、batch1。数据组规模、增强及隐私标签来源共同定义比较。

**比较设计。** 按原项目先划分再增强，固定各组样本和训练预算，比较隐私分数与独立专家评分，并测试新入口和边界条件。


## Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming

[Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

30个家庭情景覆盖2–4个房间、65–137平方米；摘要报告OC100%、RA1.000、Adj0.967和PC0.933，分别对应开放空间连通、房间可达、邻接和提示遵循。

**研究设置。** 家庭任务书、房间与面积条件 → 可行布局及回溯后的结构化需求

**比较设计。** 固定任务书、求解时限和语言模型预算，交叉比较需求结构化、MIP求解与冲突回溯，记录首次可行解、逐项条件满足与修改次数。

## Cascaded generative design framework for modular prefabricated buildings involving multi-performance response

[Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

三个原型分别为两、三、四卧室，评价采光、热舒适、空气龄与能耗；布局变量与围护变量共同参与最终性能变化。

**研究设置。** 标准尺寸、房间邻接矩阵与物理设计变量 → 模块化平面与多目标候选集

**比较设计。** 固定天气、运行与材料条件先比较布局，再逐项加入开窗和围护变量；在相同高精度模拟调用预算下比较代理加速与原始搜索，保存各目标的Pareto集。

## HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes

[Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

arXiv v1的平面实验随机生成500个方案，报告图连通有效率87.7%，并按1–10房间统计有类型与无类型图多样性；24人平面排序和30人家具评价各有任务。

**研究设置。** 边界、房间组合、位置邻接与门窗要求 → K-D树、门窗附件及派生几何

**比较设计。** 固定训练项目、需求和采样预算，对照K-D树与房间多边形表示，联合统计覆盖、重叠、门连通和两种图多样性；平面与家具阶段分别评价。

## Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach

[Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

重复计算覆盖1000、1400、1800平方米三种容量情景；1400平方米案例选出五个可行候选，开发者户型组合目标的变化使优选方案从A2转向A3。

**研究设置。** 容量、已编码越南条款、户型组合及偏好 → 可行楼层候选与偏好排序

**比较设计。** 保留同一可行候选集，独立改变偏好权重与户型组合目标，记录排序稳定性；固定评估次数后比较混合搜索与各单算法的可行率及方案覆盖。

## A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning

[Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

Tell2Design实验比较几何质量与语义对齐，并以办公和多公寓案例扩展输入情境；检索、专家协作、气泡图及后续扩散分别承担信息与几何转换。

**研究设置。** 自然语言、边界与可选参考方案 → 气泡图、完整建筑平面及反馈

**比较设计。** 固定基础模型、先例库和总调用预算，交叉控制检索、角色规划和反馈；分别保存需求、气泡图与最终几何，测量每一步的约束保持率。

## Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement

[Paper](https://doi.org/10.1016/j.compind.2026.104527)

以MSD衍生标注组织多公寓任务，规则辅助门窗位置标注；评价布局质量、房间类型和开口放置，ADA与IBC检查所编码的通行条件。

**研究设置。** 边界、结构墙、房间掩码、锚点与类型清单 → 布局、门窗、局部修订与IFC模型

**比较设计。** 固定房间布局比较门窗生成与规则放置，再固定开口条件比较局部重生成；记录门连通、路径与净空、未编辑区域保持率以及IFC转换后的几何一致性。


## Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency

[Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

一个55空间、64条邻接的教育治疗参考图上，每种方法进行30次、100代搜索。最终适应度均值GA–SA为0.751、GA为0.472；最佳个体的合规率另计。

**研究设置。** 55空间及64条加权邻接、面积与宽度要求 → 候选邻接图及空间属性

**比较设计。** 固定参考图和目标权重调度，在相同评估预算下比较固定间隔与停滞触发局部搜索，分开统计30次分布、最佳图和后续几何实现。

## Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning

[Paper](https://doi.org/10.1007/s44223-026-00114-w)

200个收集案例筛为149个原始平面，增强后形成三组各434个样本；应用案例生成120个功能块候选。CNN输出为先例来源标签的分类分数，评价阶段另有功能、面积和颜色一致性检查。

**研究设置。** 边界、功能块、LoRA及ControlNet条件 → 筛选功能块、详细平面与分阶段分数

**比较设计。** 先按原项目划分再增强，在同一生成来源内交叉构造功能缺陷与合格样本，比较规则、CNN和建筑师选择，并记录筛选前后候选覆盖与编辑成本。

## The application of a deep reinforcement learning method in performance-based building renovation

[Paper](https://doi.org/10.1093/jcde/qwag024)

香港教育楼一个标准层含25个房间、6类功能；房间数量、边界与功能数量保持。表3的PPO年度总负荷374577.67kWh、人流距离89868.00m与原方案、GA分别比较。

**研究设置。** 固定25房间几何、功能数量及活动模型 → 功能分配与能耗/人流评价

**比较设计。** 固定房间几何、功能数量和人员活动规则，匹配PPO与GA的模拟调用预算，分别测功能分配、噪声相邻代理、中心距离代理、能耗与真实通路距离。

## Automated generation of housing layouts using graph-rules

[Paper](https://doi.org/10.1016/j.cag.2025.104506)

展示1BHK、2BHK和3BHK住房需求，生成边界为矩形，房间可为非矩形；生成后的外轮廓和房间形状定制由人工调整参与。

**研究设置。** 房间、邻接/禁止邻接及内外位置要求 → 关系图及矩形/正交带尺寸平面

**比较设计。** 以相同房间清单、尺寸及允许邻接为输入，报告图枚举覆盖、几何实现率、首个可行解时间和人工修订量，再按约束冲突程度分组。

## Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation

[Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

上海1987年住宅的相邻两户合并个案测试4组功能需求；第3组以种群50、30代优化，报告23个Pareto方案与约24.25小时计算。结构保留与局部干预共同构成改造情境。

**研究设置。** 原始结构、服务核、房间要求与天气 → 改造平面及采光/能耗Pareto方案

**比较设计。** 固定结构、服务核、天气和运行假设，对照功能重排、边界调整和局部结构干预三种自由度，分别保存拆改量、通行、sDA与冷热负荷。

## Text-conditioned irregular floorplan generation via composable inpainting diffusion

[Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

SwissDwellings衍生数据采用80/10/10划分；Acc以超过一半输入条件兑现计单例成功。完整模型FID5.84和Acc0.87分别描述图像分布与该阈值下的成功率。

**研究设置。** 结构化文字、部分图/草图与边界掩码 → 语义平面图像及提取的房间矢量图

**比较设计。** 在同一任务书下交叉控制文本、图和草图，报告逐条件满足、保护区域保持以及区域条件冲突。


## Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design

发表／卷期: 2026 · 会期: 2026-09-07/2026-09-11

[Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

住宅改造示例在意大利Quarto Palazzo既有办公楼上演示模块布局调整，规则集采用葡萄牙RGEU。厨房6m²、卫生间3.5m²等阈值属于论文实现的规则配置；验证为交互案例展示。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 层级参数住宅布局与规则反馈 |
| 输入 | 空间关系、尺寸、包含层级与规则配置 |
| 输出 | 修改后布局与元素级规则反馈 |
| 来源 | 既有办公建筑改住居案例 |
| 指标 | case rule feedback; element violation localization |
| 版本日期 | eCAADe2026Vol1pp101–110;conference2026-09-07/11 |

**比较设计。** 在固定结构网格和规则版本下，对面积、开口和轮椅回转空间做单项及联合编辑，统计反馈时延、规则触发、修订次数和修改保持率，并比较逐步反馈与集中末端检查。

## Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits

发表／卷期: 2026 · 会期: 2026-04-26/2026-05-02

[Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

源语料含71334条序列，训练子集为500/1000/2000/5000/10000对，验证和测试固定且独立。FPVI由两位评审对500/1000/2000/5000四档每条件10项输出评分并协商；约1000对后的SSIM平台对应固定pix2pix架构和训练协议。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 规则一致合成语料上的直接与分阶段平面生成 |
| 输入 | parti或墙门窗WDW图 |
| 输出 | WDW与带家具平面 |
| 来源 | Ernst与Hong形状语法序列 |
| 训练/验证/测试 | 训练五档；单一固定验证/测试划分与训练独立，三种映射共用索引 |
| 指标 | SSIM mean/std; FPR; DPR; FPVI=0.8FPR+0.2DPR; epochs-to-best-validation |
| 预算 | Adam lr2e-4 beta1=0.5;GAN BCE+L1(lambda100);batch4;maximum100epochs;validation-L1 early stopping patience10 |
| 版本日期 | CAADRIA2026Vol1pp519–528;conference2026-04-26/2026-05-02 |

**比较设计。** 锁定语法、划分、渲染和优化设置，交叉比较直接映射、真值墙门窗输入及预测墙门窗级联；随训练量记录SSIM、FPR、DPR、FPVI、收敛轮数和总训练成本。

## Automated Building Layout Generation and Evaluation through Stakeholder Values

首次上线: 2026-05-26 · 发表／卷期: 2026-09-01

[Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

原刊摘要报告生成数百个候选、其中90%具有独特性，并与人工方案作案例比较。物理指标、权重和价值分数分为三个层次；候选独特性描述方案覆盖，性能指标与偏好排序对应各自的评价阶段。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 利益相关方价值驱动的布局生成和选案 |
| 输入 | 布局需求与利益相关方权重 |
| 输出 | 力导向候选、性能指标及价值分数 |
| 来源 | 论文的建筑布局与人工对照案例 |
| 指标 | layout uniqueness; geometric indicators; stakeholder-weighted value scores |
| 版本日期 | Firstonline2026-05-26;print2026-09-01;32(3)04026022 |

**比较设计。** 固定同一候选集和几何指标矩阵，仅改变利益相关方权重，报告排序变化、Pareto覆盖与选案稳定性；另开实验改变生成器，比较相同偏好下的可行候选覆盖。

## A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary

首次上线: 2026-01-22 · 发表／卷期: 2026-01-22

[Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

Housegan-Grid衍生图用于墙类别学习；测试图重建平均交叉熵为0.41。生成示例的RAI均超过50%，其中图2.8(8)为RAI57%/REI43%；章节于2026年发表，会议归属CDAC 2024。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 气泡图/边界/文字到房间墙体布局 |
| 输入 | 功能气泡图、建筑边界和语言修改 |
| 输出 | 网格墙类别及三维房间分隔 |
| 来源 | Housegan-Grid (derived from Housegan) |
| 指标 | wall-type reconstruction cross-entropy; Room Accessibility Index (RAI); Room Enclosure Index (REI) |
| 版本日期 | Firstonline2026-01-22;CDAC2024proceedings,pp19–30 |

**比较设计。** 固定房间程序与边界，分别改变边界复杂度和修改指令，记录墙类别误差、房间围合、门路径连通及受保护房间的变化量，并分开报告重建测试与新布局生成。

## Single-Stage Graph-Based Floorplan Generation

首次上线: 2026-07-13 · 发表／卷期: 2026-07-13

[Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

RPLAN采用74000/3000/3000划分，评测生成3000图。5M参数模型FID19.14，移除对齐损失为149.86；同表GSDiff为29M/FID4.83。图断连9.5%/18.2%与交叉边样本36.6%/2.3%分别描述本方法/GSDiff的结构表现。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 交点数条件的墙图联合生成 |
| 输入 | 墙交点数与噪声图 |
| 输出 | 墙交点坐标、连接与房间类型渲染 |
| 来源 | RPLAN;GSDiff graph preprocessing |
| 训练/验证/测试 | 74000/3000/3000 |
| 指标 | FID; disconnected graph percent; crossing-sample percent; crossing penetration distance; seconds per sample; parameters |
| 预算 | 6-layer GraphTransformer hidden256/8heads;1Mtraining steps,batch128,AdamWlr1e-3,weightdecay1e-4;RTX3090~72h;1000samplingsteps;timingbatch1 |
| 版本日期 | Publication2026-07-13;currentversion2026-07-24;IEEEAccess14pp111227–111239 |

**比较设计。** 匹配节点数分布、训练划分、渲染和采样步数，比较联合与分阶段图生成；分开统计FID、连通、交叉严重度、正交误差、内存与单样本耗时，并保存几何修复前后结果。


## Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit

发表／卷期: 2026-12-01

[Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

单个首尔公寓评价48156个独特候选，其中23.32%较基准同时改善三目标；不同目标偏好对应不同窗配置，较高采光表现关联过量日照减少。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 固定任务书的平面—窗联合优化 |
| 输入 | 三卧室公寓、窗参数与首尔天气 |
| 输出 | 候选布局及三目标性能 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | annual energy use; thermal comfort; useful daylight illuminance; Pareto tradeoffs |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-12-01 |

**规模。** 48156 unique evaluated alternatives; 1 Seoul apartment case

**比较设计。** 同一公寓和模拟预算下比较仅优化房间、仅优化窗与联合优化，同时报告有效方案比例和三目标Pareto前沿。

## FreeLayout: Free range multi-modal input to free form floorplan generation

发表／卷期: 2026-11

[Paper](https://doi.org/10.1016/j.aei.2026.105110)

在SwissDwellings、MSD及RPLAN上组织完整与稀疏输入实验，分别评价层级一致性、邻接、边界及程序语义。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 跨尺度部分条件平面生成 |
| 输入 | 整层边界、文本、关系图与草图 |
| 输出 | 分户与房间级布局 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | constraint adherence; layout coherence; boundary adherence; sparse-input robustness |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-11 |

**比较设计。** 固定各尺度可见条件，分别评价整层到户型的一致性、局部条件满足及修复成本，并按房间规模分层。

## Masked irregular layout planning from partial input with fused modalities

发表／卷期: 2026-10

[Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

原基准包含超过43000个不规则环境中的公寓布局，生成后对齐将矢量修订为房间多边形；可在原始输出和对齐结果上分别评价。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 部分属性条件下的不规则布局补全 |
| 输入 | 不规则边界与部分房间属性 |
| 输出 | 房间矢量及对齐多边形 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | semantic consistency; partial-condition adherence; polygon quality; decoding cost |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-10 |

**规模。** >43000 apartment layouts; 6 modeled attribute types

**比较设计。** 使用相同遮挡和边界，系统改变缺失区域；同时测补全质量及模型对已给定几何的改动。

## Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings

发表／卷期: 2026-07

[Paper](https://doi.org/10.1016/j.autcon.2026.106878)

历史砌体改造案例展示多种干预策略的性能与成本权衡；空间方案、结构方案和二者组合分别组织评价。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 历史建筑空间与结构协调改造 |
| 输入 | 既有砌体、住宅需求及干预约束 |
| 输出 | 公寓分配与结构干预组合 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | static eccentricity; construction/demolition cost; spatial quality; intervention tradeoffs |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-07 |

**比较设计。** 在相同预算下加入联合搜索对照，报告空间合格、结构目标、干预成本和不兼容候选组合。

## A deep reinforcement learning-driven method for generating alternative architectural spatial layouts

发表／卷期: 2026-07-15

[Paper](https://doi.org/10.1016/j.jobe.2026.117198)

原住宅场景在训练后74秒内生成满足给定条件的布局；生成耗时、适应训练和能效评价各保留独立预算。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 房间多智能体目标驱动布局 |
| 输入 | 房间任务书及环境条件 |
| 输出 | 多目标空间替代方案 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | adjacency; orientation; energy objective; generation time; adaptation cost |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-07-15 |

**规模。** 74 reported post-training generation seconds upper bound

**比较设计。** 比较零新增学习、固定预算适应与从头训练，分别记录任务书保持、适应成本及独立模拟结果。

## Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow

首次上线: 2026-06-03 · 发表／卷期: 2026-06-03

[Paper](https://doi.org/10.1007/s44223-026-00123-9)

100对住宅图像、256²分辨率和500轮训练用于图像翻译；8人探索性研究比较前后两轮操作，邻接Jaccard、面积偏差、私密一致与中心距离分项计分。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 邻接符号反馈与图像生成协作 |
| 输入 | 邻接矩阵、隐私区域与草图 |
| 输出 | 布局图像、规则反馈与用户修订 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | adjacency Jaccard; size deviation; privacy consistency; center-distance circulation proxy; task time |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首次上线: 2026-06-03 · 发表／卷期: 2026-06-03 |

**规模。** 100 paired residential images; 8 exploratory participants; 500 training epochs; 256 pixels per image side

**比较设计。** 平衡任务顺序，对比规则、生成器及二者组合，并在图片和矢量转换后重新检查矩阵中的同一需求。

## ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion

发表／卷期: 2026-06

[Paper](https://doi.org/10.1016/j.inffus.2025.104091)

对话、初始布局与修改范围共同定义迭代任务；可逐轮追踪新要求、兼容条件及未编辑区域。正式卷期为2026年6月。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 语言交互的迭代矢量生成 |
| 输入 | 用户对话、初始平面与修改范围 |
| 输出 | 更新的矢量布局 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | text/layout alignment; local edit quality; condition preservation; interaction cost |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-06 |

**比较设计。** 固定初始平面和修改序列，分别测新需求完成、早先兼容条件保持以及整段对话的时间与调用成本。

## Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics

首次上线: 2026-02-22 · 发表／卷期: 2026-05-01

[Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

固定轮廓与围护结构的案例中，热区拓扑优化最高降低5.5%能耗，主要收益来自制冷；空间变量和负荷分项共同构成结果条件。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 固定轮廓的热区拓扑优化 |
| 输入 | 混合用途空间与固定围护结构 |
| 输出 | 拓扑方案及模拟负荷 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | energy use; cooling/heating components; Pareto performance; feature attribution |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首次上线: 2026-02-22 · 发表／卷期: 2026-05-01 |

**比较设计。** 在相同模拟预算下比较仅拓扑和包含几何的优化，保留全年与分项负荷，并明确每组可改变的设计变量。

## Deep learning and computer vision for small residential space layout generation and quantitative evaluation

发表／卷期: 2026-05-15

[Paper](https://doi.org/10.1016/j.jobe.2026.116144)

14373张平面用于图纸分析，30平方米案例提供住户评价；Spearman0.92描述评分排序相关，两种评价单位分别组织。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 小住宅生成结果的定量评价 |
| 输入 | 小住宅平面、候选布局及住户评价 |
| 输出 | 分项指标及排序 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | spatial openness; circulation; functional adaptation; Spearman rank correlation |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-05-15 |

**规模。** 14373 analyzed floorplans; 30 m² in the resident-evaluation case

**比较设计。** 分别留出户型和评价者；比较评分器时固定生成器，报告分项排序相关及最差群体结果。

## Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning

发表／卷期: 2026-04

[Paper](https://doi.org/10.1016/j.dibe.2026.100934)

原研究以几何合规、房间连接、健康导向宜居性指标及专家评价检验奖励设计；各指标按空间目标分别解释。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 健康导向空间奖励的可控生成 |
| 输入 | 住宅约束与空间目标 |
| 输出 | 目标驱动住宅布局 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | geometric compliance; room connectivity; habitability proxies; expert evaluation |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-04 |

**比较设计。** 固定任务书逐项消融奖励，分别记录几何、活动机会与独立行为评价，使空间代理目标和行为效果各有对应指标。

## Floorplan Generation by Alternating Geometry and Semantics Optimization

首次上线: 2026-03-30 · 发表／卷期: 2026-03-30

[Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

几何位置与语义分区分别进入迭代优化，适合在相同条件下比较多样性、房间形状与关系保持。正式首次上线2026年3月30日。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 几何与语义交替优化 |
| 输入 | 边界、拓扑或气泡图 |
| 输出 | 房间包围盒、语义图与矢量平面 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | layout diversity; geometric quality; topological consistency |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首次上线: 2026-03-30 · 发表／卷期: 2026-03-30 |

**比较设计。** 对齐修正预算，对比固定语义和交替语义更新，逐轮测几何、标签、关系及修复次数。

## TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation

首稿: 2026-02-06 · 首次上线: 2026-03-30 · 发表／卷期: 2026-03-30

[Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

RPLAN与LIFULL分别评价层级生成；原摘要RPLAN FID1.84/MSE2.06保留各自指标定义。首稿2026年2月6日，正式首次上线3月30日。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 边界条件的两层码本矢量生成 |
| 输入 | 建筑边界与入口 |
| 输出 | 语义包围盒与房间多边形 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | FID; MSE; vector geometry; topological consistency |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首稿: 2026-02-06 · 首次上线: 2026-03-30 · 发表／卷期: 2026-03-30 |

**规模。** 2 codebook levels

**比较设计。** 固定码本容量和采样预算，把重构、房间位置、多边形形状和联合条件误差分别报告。

## HouseTune: Two-Stage Floorplan Generation with LLM Assistance

首稿: 2024-11-19 · 发表／卷期: 2026

[Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

正式AAAI论文用GPT-4o提取10000个初始方案，六房任务开展消融；FID、图编辑兼容度和IoU分别评价，单阶段/两阶段表与跨方法主表分开。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 语言初稿与扩散细化 |
| 输入 | 自然语言、提示示例及初始布局 |
| 输出 | 细化后的住宅平面 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | FID/diversity; graph-edit compatibility; subjective realism; macro/micro IoU |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首稿: 2024-11-19 · 发表／卷期: 2026 |

**规模。** 10000 LLM-extracted initial solutions; 6 rooms in ablation task

**比较设计。** 对相同初始布局替换修正器，再固定修正器比较语言模型，报告任务书保持及端到端耗时。

## Residential-ECG: AI-driven one-step generation of low-energy residential floor plans

发表／卷期: 2026-02-01

[Paper](https://doi.org/10.1016/j.scs.2026.107134)

能耗预测R²、候选资料筛选收益和生成结果的能耗变化属于不同评价环节，可分别追踪原候选、筛选集与生成方案。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 能耗条件的一步住宅布局生成 |
| 输入 | 住宅布局及能耗条件 |
| 输出 | 低能耗候选平面 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | surrogate R²; candidate selection gain; generated-layout energy change |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 发表／卷期: 2026-02-01 |

**比较设计。** 固定天气、时程与平面来源，独立模拟随机和优化输出，并把离线数据构建与在线生成成本分列。

## FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs

首次上线: 2026-01-29 · 发表／卷期: 2026-01-29

[Paper](https://doi.org/10.3390/buildings16030558)

原方法在7000/500/500张图像上训练、验证和测试，颜色编码与几何增强分别处理；可见patch分布和缺失区域共同影响重建。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | 不完整平面图像的自监督补全 |
| 输入 | 部分可见线稿或色彩图 |
| 输出 | 补全后的二维图像 |
| 来源 | 原论文的案例、图纸或布局资料 |
| 指标 | image reconstruction; visible-region preservation; mask-pattern sensitivity |
| 泛化评价 | 按论文的任务和案例分别评价；跨项目留出可按建议比较实施 |
| 划分控制 | 建议按原项目、住户和关联图纸分组，再构造增强或多轮任务 |
| 版本日期 | 首次上线: 2026-01-29 · 发表／卷期: 2026-01-29 |

**规模。** 7000 training images; 500 validation images; 500 test images

**比较设计。** 固定遮挡和可见信息，测试已有区域保持、重建房间连接及不同缺失面积比例的影响。


## Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones

首次上线: 2025-12-23 · 发表／卷期: 2026-01-15

[Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

同一八层办公原型在五城市气候下评价，采暖与制冷负荷分别计量。可固定运行条件比较气候响应，再留出建筑原型，并对SHAP提示的调整重新模拟。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones |
| 输入 | 网格/几何约束、办公原型与气候 |
| 输出 | 三维空间布局及采暖制冷评价 |
| 指标 | Heating load; Cooling load; Re-simulation; Climate/prototype transfer |
| 版本日期 | 首次上线: 2025-12-23 · 发表／卷期: 2026-01-15 |

**规模。** 8 office prototype floors; 5 city climates

**比较设计。** 先固定几何和运行条件只改变天气，再留出一种建筑原型，并对SHAP提出的空间调整做受控重新模拟。

## Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity

首稿: 2026-02-02 · 发表／卷期: 2026

[Paper](https://doi.org/10.14428/esann/2026.es2026-75)

固定边界条件下联合报告边界服从、FID和Diversity Score，并按训练时长及引导强度组织比较；留出轮廓用于检验数据先验对生成分布的影响。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity |
| 输入 | 建筑边界与房间条件 |
| 输出 | 条件化平面分布 |
| 指标 | Boundary adherence; FID; Diversity Score; Outline holdout |
| 版本日期 | 首稿: 2026-02-02 · 发表／卷期: 2026 |

**比较设计。** 固定边界和房间条件，扫描引导强度，同时报告有效性、FID、多样性与留出轮廓表现。

## CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation



[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

质心与尺寸、复杂房间形状、门窗生成和三维转换分阶段评价。比较可固定房间数及结构条件，分别消融SASCH、码本和潜扩散，并记录连接、几何及局部编辑保持。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation |
| 输入 | 场景关系图与结构图像 |
| 输出 | 大规模房间布局及门窗 |
| 指标 | Semantic/connection agreement; FID; Geometry; Edit preservation |

**比较设计。** 固定房间数和输入信息，对比位置形状耦合与解耦生成，再检查物理尺度和转换的敏感性。

## Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation

首稿: 2026-02-23 · 发表／卷期: 2026-07

[Paper](https://doi.org/10.1109/tvcg.2026.3665422)

边界输入下分别评价拓扑、几何与用户控制。可对齐参数、条件和推理预算比较联合及分阶段生成，再按尺寸、门连接、覆盖与多样性分解误差。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation |
| 输入 | 外边界及拓扑几何条件 |
| 输出 | 可控矢量平面 |
| 指标 | Topology; Geometry; Dimension error; Diversity |
| 版本日期 | 首稿: 2026-02-23 · 发表／卷期: 2026-07 |

**比较设计。** 对齐参数和推理预算比较联合与分阶段模型，按关系要求和几何要求分解错误。

## Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards

首稿: 2026-05-13 · 发表／卷期: 2026-07

[Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

面积、尺寸、连接和重叠分别计分，再报告全部条件同时满足率。可固定采样与筛选预算，分解SFT和可验证奖励的贡献，并按房间数量检验复杂度。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards |
| 输入 | 房间数值要求与连接任务书 |
| 输出 | 结构化文本平面 |
| 指标 | Numerical adherence; Connectivity; Overlap; Joint success |
| 版本日期 | 首稿: 2026-05-13 · 发表／卷期: 2026-07 |

**比较设计。** 固定采样预算逐项加入奖励，报告每类条件、全部条件同时满足、原始候选合格及筛选后的结果。

## GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework

首稿: 2025-11-29

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

功能评价器、能耗代理与生成候选分层评价。PDE的回归一致性、训练集筛选和生成阶段的Rationality及ΔEUI分别报告，可在相同候选预算下独立模拟入选与随机方案。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework |
| 输入 | 功能与性能要求及平面条件 |
| 输出 | 性能导向的候选平面 |
| 指标 | Evaluator regression; Rationality; Delta EUI; Independent simulation |
| 版本日期 | 首稿: 2025-11-29 |

**比较设计。** 对齐开口处理和候选预算，报告能耗与功能的Pareto关系，并独立模拟入选和随机平面。

## LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation



[Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

PISF的3517个公共空间平面与住宅基准分别评价。可按开放走廊、房间数量和非轴对齐形状分组，固定条件信息与采样预算，联合报告BIoU、FID、连接和几何。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation |
| 输入 | 结构条件与空间布局要求 |
| 输出 | 公共室内平面 |
| 指标 | BIoU; FID; Connectivity; Geometry |

**规模。** 3517 public indoor floorplans

**比较设计。** 按走廊开放程度、房间数和非轴对齐分层，在相同条件信息下测连接与几何。

## Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

首稿: 2026-03-12

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

房间实例token的理解、生成及编辑分别评价。可固定房间条件和编辑范围，联报解析、原始几何、后处理几何与未改实例保持，并按文本任务和补全任务分组。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans |
| 输入 | 房间实例token、图像或文本条件 |
| 输出 | 理解结果、布局与局部编辑 |
| 指标 | Parsing; Geometry before/after processing; Edit preservation |
| 版本日期 | 首稿: 2026-03-12 |

**比较设计。** 采用相同房间编辑和补全遮挡，分别测token理解、原始几何、修复后几何及未改实例保持。

## Unified Vector Floorplan Generation via Markup Representation

首稿: 2026-04-06

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

单层布局中的边界、房间及门共享标记语法。可分别评价无条件、边界、关系图和补全任务，固定可见属性，再检查变长解析、关系保持和新条件组合。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Unified Vector Floorplan Generation via Markup Representation |
| 输入 | 边界、房间门标记及部分条件 |
| 输出 | 变长矢量平面序列 |
| 指标 | Parsing validity; Condition adherence; Topology; Geometry |
| 版本日期 | 首稿: 2026-04-06 |

**比较设计。** 对齐各任务输入属性，分别测解析、关系保持、几何及新条件组合的迁移。

## What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation

首稿: 2026-04-09

[Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

论文案例的人体工学代价为0.502→0.353 m，完整覆盖为79.83%→74.19%，两项共同报告。可扫描损失权重，并固定真值边界及入口，联合检查覆盖、邻近和门路径。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation |
| 输入 | 边界、入口与房间序列 |
| 输出 | 人体工学引导的公寓布局 |
| 指标 | Ergonomic cost m; Full coverage; Proximity; Door paths |
| 版本日期 | 首稿: 2026-04-09 |

**比较设计。** 扫描损失权重，同时测覆盖、邻近代价、有效门连接路径及独立建筑偏好。

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

发表／卷期: 2026-06

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

3D-FRONT室内域中按条件完整度评价房间与家具联合生成。可固定可见属性，比较先房间、先家具及联合策略，分别记录放置、通达、修改保持和建筑实体转换。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion |
| 输入 | 房间家具异构图及掩码条件 |
| 输出 | 带家具的三维住宅布局 |
| 指标 | Placement; Accessibility; Edit preservation; Geometry conversion |
| 版本日期 | 发表／卷期: 2026-06 |

**比较设计。** 对齐可见属性，比较先房间、先家具和联合生成，测放置、通达及修改保持。

## HouseBench: Would You Live in a Generated Floor Plan?

首稿: 2026-12-01

[Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

300套住宅形成隐藏参考任务书，32模型按输入条件及复杂度比较。可固定评审器版本，联合报告五维缺陷、确定性拓扑几何和独立人员偏好，并检验跨地区评价稳定性。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | HouseBench: Would You Live in a Generated Floor Plan? |
| 输入 | 隐藏参考的住宅任务书 |
| 输出 | 缺陷级评审和模型比较 |
| 指标 | Requirement/defect scores; Connectivity; Human agreement |
| 版本日期 | 首稿: 2026-12-01 |

**规模。** 300 reference dwellings; 32 evaluated models

**比较设计。** 固定任务书和评审器版本，按房间数与约束数量分层，对照独立建筑师的缺陷定位和候选排序。

## Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design

首稿: 2026-11-30

[Paper](https://arxiv.org/abs/2612.00528)

100个案例用于适应评价，64维描述符连接边界、入口与房间组成。可固定检索库，按先例覆盖程度报告匹配、ARAP适应、修正和房间保持，并记录修改时间。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design |
| 输入 | 目标边界与先例库 |
| 输出 | 可追溯先例的适应平面 |
| 指标 | Adaptation score; Entrance alignment; Geometry; Editing time |
| 版本日期 | 首稿: 2026-11-30 |

**规模。** 100 evaluation cases; 64 descriptor dimensions

**比较设计。** 固定检索库，依次测关系匹配、适应后的几何可行率、保留房间及总修改时间，并按先例覆盖程度分组。

## FloorSight: Constraint-Guided Generation of Floorplan Room Graphs

首稿: 2026-11-28

[Paper](https://arxiv.org/abs/2611.38814)

精确可行状态与认证作用于房间图要求。可分别报告稀有任务书成功、修复编辑和筛选采样，再追踪已认证关系在扩散几何落地后的保持率。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | FloorSight: Constraint-Guided Generation of Floorplan Room Graphs |
| 输入 | 部分房间图与用户关系要求 |
| 输出 | 满足定义要求的房间图 |
| 指标 | Brief success; Repair edits; Filtering draws; Geometry-stage adherence |
| 版本日期 | 首稿: 2026-11-28 |

**比较设计。** 把已认证关系追踪到几何落地后，在相同采样预算下比较图阶段、最终阶段和逐次转换检查的约束保持率。

## RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design

首稿: 2026-10-15

[Paper](https://arxiv.org/abs/2610.21366)

200个真实前后改造案例与123项设计点分别计量。可对齐不可变结构及设计点集合，评价几何代码执行、结构保持、家具放置和逐项修改完成。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design |
| 输入 | 既有住宅状态与设计点集合 |
| 输出 | 改造及家具几何程序 |
| 指标 | Execution; Immutable-structure preservation; Placement; Request completion |
| 版本日期 | 首稿: 2026-10-15 |

**规模。** 200 real renovation cases; 123 design points

**比较设计。** 比较先房间、先家具与联合修改，逐项记录不可改结构保持、几何执行成功率和每项修改需求的完成情况。

## Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation

首稿: 2026-07-07

[Paper](https://arxiv.org/abs/2607.06483)

三种来源语料构成跨域比较，几何合法性和建筑偏好分别计分。可固定目标域标注预算，比较真实与合成初始化，并按来源建筑划分测试迁移方向。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation |
| 输入 | 源域语料、合成预训练和目标适应样本 |
| 输出 | 跨域条件平面 |
| 指标 | Geometry validity; Architectural preference; Target-label efficiency |
| 版本日期 | 首稿: 2026-07-07 |

**规模。** 3 source corpora

**比较设计。** 固定真实数据适应预算，按建筑及来源划分，分别测几何合法性与建筑偏好，并比较各方向的迁移。

## DPLAN: Minimal Connectivity to Floorplan Generation

首稿: 2026-06-19

[Paper](https://arxiv.org/abs/2606.21159)

矩形地块支持门连接与禁止邻接任务，矩形或正交分区分别记录。可使用匹配的可行/不可行任务书，检查门路径、重叠、空隙及求解时间，并显式记录尺度条件。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | DPLAN: Minimal Connectivity to Floorplan Generation |
| 输入 | 矩形地块、门连接及禁止邻接 |
| 输出 | 矩形或正交空间分区 |
| 指标 | Door/non-adjacency adherence; Overlap/gaps; Runtime |
| 版本日期 | 首稿: 2026-06-19 |

**比较设计。** 使用匹配的可行与不可行任务书，逐项测必需门连接、禁止邻接、几何重叠及得到可实现分区的时间。

## HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation

首稿: 2026-05-18

[Paper](https://arxiv.org/abs/2605.18932)

超图关系、几何落地与局部编辑分别评价。可对齐房间关系及不规则边界，固定监督与采样预算，联合报告关系一致、几何、域外数据效率及编辑后保持。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation |
| 输入 | 房间超图文本与不规则边界 |
| 输出 | 可编辑条件平面 |
| 指标 | Hypergraph consistency; Geometry; Data efficiency; Edit preservation |
| 版本日期 | 首稿: 2026-05-18 |

**比较设计。** 对齐房间关系和边界信息，分别测超图一致、几何落地以及局部编辑后的条件保持。

## Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement

首稿: 2026-02-26

[Paper](https://arxiv.org/abs/2602.22507)

v4以四个住宅语料、15个国家的功能分布建立比较，并在五个扩散骨干上评价后训练。可固定任务书扫描理论奖励，联合报告IPD、PIAD、门路径及独立使用反馈。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement |
| 输入 | 平面通行图及空间句法反馈 |
| 输出 | 理论引导的评价与后训练布局 |
| 指标 | IPD; PIAD; Door paths; Independent use evaluation |
| 版本日期 | 首稿: 2026-02-26 |

**规模。** 4 residential corpora; 15 countries; 5 diffusion backbones

**比较设计。** 在同一任务书上扫描理论奖励权重，同时测图整合度、实际门连接路径及独立使用评价。

## FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations

首稿: 2025-07-10

[Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

JSON/XML布局用于诊断距离、可见性、路径和放置推理。可固定布局与查询，比较自由代码及经过验证的几何工具，分别记录执行、数值、物理约束和调用成本。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations |
| 输入 | 结构化室内布局与空间查询 |
| 输出 | 空间推理回答及诊断分数 |
| 指标 | Execution; Numerical accuracy; Physical-constraint adherence; Cost |
| 版本日期 | 首稿: 2025-07-10 |

**比较设计。** 使用相同布局比较自由Python与经过验证的几何或求解接口，分别测执行、数值、规划正确率及成本。

## FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction

首稿: 2025-06-12

[Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

eCAADe研究以逐房间向量预测连接渐进设计。可固定中途条件和已生成房间，分别报告后续生成、房间保持、图像指标与几何检查。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction |
| 输入 | 已生成房间及后续条件 |
| 输出 | 自回归逐房间平面 |
| 指标 | FID; PSNR; SSIM; Room preservation; Geometry |
| 版本日期 | 首稿: 2025-06-12 |

**比较设计。** 在生成中途加入条件，测后续房间成功、已生成房间保持、修复及交互时间。

## MaskPLAN: Masked Generative Layout Planning from Partial Input



[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

部分属性与邻接条件共同定义可见输入。可固定掩码、属性种类和房间数，按缺失程度报告重构几何、已知输入保持及关系满足，分别记录补全和自由生成。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | MaskPLAN: Masked Generative Layout Planning from Partial Input |
| 输入 | 部分房间属性、邻接与掩码 |
| 输出 | 补全后的布局 |
| 指标 | Geometry; Input preservation; Relation adherence; Missingness sensitivity |

**比较设计。** 采用相同遮挡和可见属性，按缺失程度报告重构几何、输入保持与关系满足。

## Contrastive Diffusion Guidance for Spatial Inverse Problems

首稿: 2025-09-30 · 发表／卷期: 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

行走轨迹构成观测，平面恢复按轨迹覆盖与后验多样性评价。可固定前向过程和观测量，分别检查轨迹一致、未观测区域不确定性及样本几何，并比较代理似然的作用。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | Contrastive Diffusion Guidance for Spatial Inverse Problems |
| 输入 | 人员行走轨迹及观测条件 |
| 输出 | 平面后验样本 |
| 指标 | Trajectory consistency; Posterior diversity; Uncertainty; Geometry |
| 版本日期 | 首稿: 2025-09-30 · 发表／卷期: 2026 |

**比较设计。** 对齐观测覆盖，分别报告轨迹一致和后验变化，并检查采样布局的几何。

## WAFFLE: Multimodal Floorplan Understanding in the Wild

首稿: 2024-12-01 · 发表／卷期: 2025-02

[Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

跨建筑类型的图像和自动整理文本分别记录来源。可按建筑身份及地区留出，联合检查理解、分割、图像生成、文字一致和几何拓扑；原图权利及数据版本分别管理。

| 字段 | 研究协议 |
| --- | --- |
| 任务 | WAFFLE: Multimodal Floorplan Understanding in the Wild |
| 输入 | 多类型平面图像及文本元数据 |
| 输出 | 理解、分割及条件图像 |
| 指标 | Semantic understanding; Segmentation; Text agreement; Geometry/topology |
| 版本日期 | 首稿: 2024-12-01 · 发表／卷期: 2025-02 |

**比较设计。** 按建筑身份和地区留出，在风格迁移下测类型文字一致、几何有效与拓扑。
