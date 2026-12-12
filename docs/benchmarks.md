# 数据集、评价目标与比较协议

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

[关键实验与证据](evidence.md)给出输入信息、相似度/合理性分歧、代理评价、开口处理和工具预算的具体例子。

[研究特定的输入、统计单位、划分与预算](protocols.md)。


## 隐私标签、连续空间与投影约束

[视觉隐私框架](https://doi.org/10.1080/13467581.2026.2686914)从竞赛公共卫生间中重建174个平面，AHP与入口视域定义隐私分组，四个Pix2Pix模型分别学习性别及高低隐私条件。原文报告专家高低组评分差异；把组规模、原项目留出和增强顺序固定后，可进一步定位数据选择对生成的贡献。[数据v1](https://data.mendeley.com/datasets/3rsr9jj8wv/1)发布于2025-08-18，与论文2026-07-11首次上线分别记录。

[开放式连续表示](https://doi.org/10.1016/j.foar.2026.07.013)将功能过渡和重叠放入连续空间场，生成后转换为矢量。墙体碎片、整合和公共私密层级与图像相似度共同组织评价。对照离散标签时，可保持生成器与输入几何不变，再改变矢量化阈值，观察功能过渡、通行和面积分配。

[C²Plan](https://ieeexplore.ieee.org/document/11582704/)在渐进去噪中加入推理期边界及面积投影，适合与仅末步修正作同预算比较。[GAN–GAT到BIM](https://doi.org/10.1080/17452007.2026.2651208)则提供矢量、房间边界和Revit对象之间的转换链。分别保留各阶段约束得分与修改成本，可以把生成有效性连接到实际可编辑状态。


## 从需求求解到整屋拓扑与性能选择

[七智能体与MIP](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)的30个情景覆盖65–137平方米和2–4个房间，摘要报告OC100%、RA1.000、Adj0.967与PC0.933。求解器处理已编码的布局条件，最小不可行子集为需求回溯提供对象。[气泡图与扩散流程](https://doi.org/10.1061/JCCEE5.CPENG-7723)则由导演组织检索、专家规划、执行和反馈，Tell2Design实验与办公、多公寓案例分别承担比较和应用展示。比较时可以在相同预算下保存每一步的条件传递。

[HomeWorld](https://doi.org/10.1007/978-3-032-37335-9_3)在arXiv v1中以Qwen3-4B-Instruct和LoRA预测K-D树及附件；500个生成平面的图有效率为87.7%，ProcTHOR参照为72.6%，相差15.1个百分点。有类型和无类型图多样性按1–10房间平均，分别为22.4与6.9。24人平面评价采用三方案排序、3/2/1计分；家具阶段的30人评价具有另一套任务。表示消融中，多边形方式的断连比例16.2%，K-D树12.3%，因此分区、开口和图连通可分别作为分析层。[分阶段扩散](https://doi.org/10.1016/j.compind.2026.104527)以MSD衍生标注学习布局与开口，再通过规则检查和局部重生成接入IFC。

[模块化多性能设计](https://doi.org/10.1016/j.enbuild.2026.117818)从模块尺寸与邻接矩阵出发，在两、三、四卧室原型中联合布局、开窗和围护材料。按单组变量逐步开放设计自由度，可以追踪性能收益怎样来自平面组织及物理参数。[走廊型公寓优化](https://doi.org/10.1108/ECAM-06-2026-1251)把容量分为1000、1400、1800平方米，先形成满足已编码条件的方案集，再按SWARA–CoCoSo选优；1400平方米的五候选使偏好变化能够在固定几何上比较。将可行域、性能域与偏好域分层保存，能让设计研究形成连续的实验对象。


## 图搜索、改造自由度与评价信号

[停滞触发GA–SA](https://doi.org/10.52842/conf.ecaade.2026.1.021)在固定55空间、64邻接图上比较30次100代搜索。最终适应度均值0.751对0.472描述运行分布；最佳个体的面积合规96%对78%、邻接满足83%对62%描述另一统计对象。把图层约束、最优个体与实际平面实现分别保存，有助于比较局部修复怎样支持空间方案生成。

[体育馆评价](https://doi.org/10.1007/s44223-026-00114-w)从200个案例筛出149个，增强后形成三类各434个样本，分别服务功能块、详细平面和拓扑分类。其124米×68米应用边界生成120个初步候选，再经规则、CNN和建筑师选择。这里的CNN分数度量与建成先例的图模式对应，第二阶段还检查任务特定功能、面积比例和颜色一致性。原项目身份、增强来源与候选选择记录可以共同组成外部评价协议。

[教育楼功能重排](https://doi.org/10.1093/jcde/qwag024)固定25个房间的边界和6类功能数量，表3比较原方案、GA与PPO：年度总负荷分别为377976.22、376041.04、374577.67kWh，总人流距离分别为108824.50、93349.95、89868.00m。其最近卫生间奖励采用几何中心欧氏距离；运营总行程和真实门路径适合分别复核。[住宅改造](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)在相邻两户合并案例中组织四组功能需求，第3组用50种群、30代得到23个Pareto方案，采光与冷热负荷随分区和保留结构共同变化。

[TextPLAN](https://doi.org/10.1016/j.autcon.2026.107037)把语义转换、条件生成和矢量提取分层评价。正文采用SwissDwellings衍生数据80/10/10划分，512像素对应20米并固定北向；完整模型FID5.84、Acc0.87，后者将超过一半输入条件兑现作为单例成功阈值。语言转换的Tell2Design划分和1000组转换评价另计。将逐条件兑现、单例阈值成功与图像分布同时报告，可以把交互要求连接到具体的评价单位。


## 语法、墙图与交互选案的协议对齐

| 协议 | 样本和划分单位 | 输入与输出 | 指标与对照 |
| --- | --- | --- | --- |
| [语法pix2pix](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits) | 71334条源序列，训练500/1000/2000/5000/10000对；固定独立验证/测试 | parti→家具；parti→WDW→家具 | SSIM及两人专家FPVI；真值与预测中间图分别测量 |
| [Graph Beta](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation) | RPLAN74000训练、3000验证、3000测试；另采样3000图 | 交点数→联合坐标/连边→512²图像 | FID、断连、相交穿透、参数和时间；6层图Transformer/1000采样步 |
| [RoomAgent](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) | Housegan-Grid衍生图；图重建与生成示例分账 | 气泡图/边界/文字→墙类别及三维分隔 | 交叉熵、RAI、REI与编辑保持 |
| [ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf) | 一个既有办公楼改住居演示及面积规则例 | 参数图修改→元素级规则反馈 | 规则版本、触发范围、反馈时延和修订动作 |
| [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) | 几何候选集与七项性能矩阵 | 力导向生成→几何指标→利益相关方价值 | 独特性、性能与排序稳定性 |

可在[结构化协议表](../data/protocol-register.json)中读取已报告的规模、划分和预算。进一步的比较可按项目、语法族和边界复杂度组织外部测试，保留所有生成候选以及筛选后的方案；权重敏感性实验固定候选矩阵，生成策略实验固定偏好条件。


## 条件输入与评价单位

| 研究 | 输入与输出 | 单位 | 指标 |
| --- | --- | --- | --- |
| [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357) | 三卧室公寓、窗参数与首尔天气 → 候选布局及三目标性能 | 48156 unique evaluated alternatives; 1 Seoul apartment case | annual energy use; thermal comfort; useful daylight illuminance; Pareto tradeoffs |
| [FreeLayout: Free range multi-modal input to free form floorplan generation](https://doi.org/10.1016/j.aei.2026.105110) | 整层边界、文本、关系图与草图 → 分户与房间级布局 |  | constraint adherence; layout coherence; boundary adherence; sparse-input robustness |
| [Masked irregular layout planning from partial input with fused modalities](https://doi.org/10.1016/j.autcon.2026.107120) | 不规则边界与部分房间属性 → 房间矢量及对齐多边形 | >43000 apartment layouts; 6 modeled attribute types | semantic consistency; partial-condition adherence; polygon quality; decoding cost |
| [Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings](https://doi.org/10.1016/j.autcon.2026.106878) | 既有砌体、住宅需求及干预约束 → 公寓分配与结构干预组合 |  | static eccentricity; construction/demolition cost; spatial quality; intervention tradeoffs |
| [A deep reinforcement learning-driven method for generating alternative architectural spatial layouts](https://doi.org/10.1016/j.jobe.2026.117198) | 房间任务书及环境条件 → 多目标空间替代方案 | 74 reported post-training generation seconds upper bound | adjacency; orientation; energy objective; generation time; adaptation cost |
| [Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow](https://doi.org/10.1007/s44223-026-00123-9) | 邻接矩阵、隐私区域与草图 → 布局图像、规则反馈与用户修订 | 100 paired residential images; 8 exploratory participants; 500 training epochs; 256 pixels per image side | adjacency Jaccard; size deviation; privacy consistency; center-distance circulation proxy; task time |
| [ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion](https://doi.org/10.1016/j.inffus.2025.104091) | 用户对话、初始平面与修改范围 → 更新的矢量布局 |  | text/layout alignment; local edit quality; condition preservation; interaction cost |
| [Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics](https://doi.org/10.1016/j.enbuild.2026.117213) | 混合用途空间与固定围护结构 → 拓扑方案及模拟负荷 |  | energy use; cooling/heating components; Pareto performance; feature attribution |
| [Deep learning and computer vision for small residential space layout generation and quantitative evaluation](https://doi.org/10.1016/j.jobe.2026.116144) | 小住宅平面、候选布局及住户评价 → 分项指标及排序 | 14373 analyzed floorplans; 30 m² in the resident-evaluation case | spatial openness; circulation; functional adaptation; Spearman rank correlation |
| [Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning](https://doi.org/10.1016/j.dibe.2026.100934) | 住宅约束与空间目标 → 目标驱动住宅布局 |  | geometric compliance; room connectivity; habitability proxies; expert evaluation |
| [Floorplan Generation by Alternating Geometry and Semantics Optimization](https://doi.org/10.1111/cgf.70370) | 边界、拓扑或气泡图 → 房间包围盒、语义图与矢量平面 |  | layout diversity; geometric quality; topological consistency |
| [TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation](https://doi.org/10.1111/cgf.70360) | 建筑边界与入口 → 语义包围盒与房间多边形 | 2 codebook levels | FID; MSE; vector geometry; topological consistency |
| [HouseTune: Two-Stage Floorplan Generation with LLM Assistance](https://doi.org/10.1609/aaai.v40i16.38417) | 自然语言、提示示例及初始布局 → 细化后的住宅平面 | 10000 LLM-extracted initial solutions; 6 rooms in ablation task | FID/diversity; graph-edit compatibility; subjective realism; macro/micro IoU |
| [Residential-ECG: AI-driven one-step generation of low-energy residential floor plans](https://doi.org/10.1016/j.scs.2026.107134) | 住宅布局及能耗条件 → 低能耗候选平面 |  | surrogate R²; candidate selection gain; generated-layout energy change |
| [FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs](https://doi.org/10.3390/buildings16030558) | 部分可见线稿或色彩图 → 补全后的二维图像 | 7000 training images; 500 validation images; 500 test images | image reconstruction; visible-region preservation; mask-pattern sensitivity |


## 条件输入与评价单位

| 研究 | 输入与输出 | 单位 | 指标 |
| --- | --- | --- | --- |
| [Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones](https://doi.org/10.1016/j.jobe.2025.115028) | 网格/几何约束、办公原型与气候 → 三维空间布局及采暖制冷评价 | 8 office prototype floors; 5 city climates | Heating load; Cooling load; Re-simulation; Climate/prototype transfer |
| [Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity](https://doi.org/10.14428/esann/2026.es2026-75) | 建筑边界与房间条件 → 条件化平面分布 |  | Boundary adherence; FID; Diversity Score; Outline holdout |
| [CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) | 场景关系图与结构图像 → 大规模房间布局及门窗 |  | Semantic/connection agreement; FID; Geometry; Edit preservation |
| [Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation](https://doi.org/10.1109/tvcg.2026.3665422) | 外边界及拓扑几何条件 → 可控矢量平面 |  | Topology; Geometry; Dimension error; Diversity |
| [Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards](https://aclanthology.org/2026.findings-acl.1326/) | 房间数值要求与连接任务书 → 结构化文本平面 |  | Numerical adherence; Connectivity; Overlap; Joint success |
| [GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html) | 功能与性能要求及平面条件 → 性能导向的候选平面 |  | Evaluator regression; Rationality; Delta EUI; Independent simulation |
| [LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation](https://neurips.cc/virtual/2026/poster/152710) | 结构条件与空间布局要求 → 公共室内平面 | 3517 public indoor floorplans | BIoU; FID; Connectivity; Geometry |
| [Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) | 房间实例token、图像或文本条件 → 理解结果、布局与局部编辑 |  | Parsing; Geometry before/after processing; Edit preservation |
| [Unified Vector Floorplan Generation via Markup Representation](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) | 边界、房间门标记及部分条件 → 变长矢量平面序列 |  | Parsing validity; Condition adherence; Topology; Geometry |
| [What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation](https://diglib.eg.org/handle/10.2312/egs20261019) | 边界、入口与房间序列 → 人体工学引导的公寓布局 |  | Ergonomic cost m; Full coverage; Proximity; Door paths |
| [Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) | 房间家具异构图及掩码条件 → 带家具的三维住宅布局 |  | Placement; Accessibility; Edit preservation; Geometry conversion |
| [HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873) | 隐藏参考的住宅任务书 → 缺陷级评审和模型比较 | 300 reference dwellings; 32 evaluated models | Requirement/defect scores; Connectivity; Human agreement |
| [Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design](https://arxiv.org/abs/2612.00528) | 目标边界与先例库 → 可追溯先例的适应平面 | 100 evaluation cases; 64 descriptor dimensions | Adaptation score; Entrance alignment; Geometry; Editing time |
| [FloorSight: Constraint-Guided Generation of Floorplan Room Graphs](https://arxiv.org/abs/2611.38814) | 部分房间图与用户关系要求 → 满足定义要求的房间图 |  | Brief success; Repair edits; Filtering draws; Geometry-stage adherence |
| [RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design](https://arxiv.org/abs/2610.21366) | 既有住宅状态与设计点集合 → 改造及家具几何程序 | 200 real renovation cases; 123 design points | Execution; Immutable-structure preservation; Placement; Request completion |
| [Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation](https://arxiv.org/abs/2607.06483) | 源域语料、合成预训练和目标适应样本 → 跨域条件平面 | 3 source corpora | Geometry validity; Architectural preference; Target-label efficiency |
| [DPLAN: Minimal Connectivity to Floorplan Generation](https://arxiv.org/abs/2606.21159) | 矩形地块、门连接及禁止邻接 → 矩形或正交空间分区 |  | Door/non-adjacency adherence; Overlap/gaps; Runtime |
| [HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation](https://arxiv.org/abs/2605.18932) | 房间超图文本与不规则边界 → 可编辑条件平面 |  | Hypergraph consistency; Geometry; Data efficiency; Edit preservation |
| [Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement](https://arxiv.org/abs/2602.22507) | 平面通行图及空间句法反馈 → 理论引导的评价与后训练布局 | 4 residential corpora; 15 countries; 5 diffusion backbones | IPD; PIAD; Door paths; Independent use evaluation |
| [FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations](https://proceedings.mlr.press/v306/rodionov26a.html) | 结构化室内布局与空间查询 → 空间推理回答及诊断分数 |  | Execution; Numerical accuracy; Physical-constraint adherence; Cost |
| [FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf) | 已生成房间及后续条件 → 自回归逐房间平面 |  | FID; PSNR; SSIM; Room preservation; Geometry |
| [MaskPLAN: Masked Generative Layout Planning from Partial Input](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html) | 部分房间属性、邻接与掩码 → 补全后的布局 |  | Geometry; Input preservation; Relation adherence; Missingness sensitivity |
| [Contrastive Diffusion Guidance for Spatial Inverse Problems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) | 人员行走轨迹及观测条件 → 平面后验样本 |  | Trajectory consistency; Posterior diversity; Uncertainty; Geometry |
| [WAFFLE: Multimodal Floorplan Understanding in the Wild](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) | 多类型平面图像及文本元数据 → 理解、分割及条件图像 |  | Semantic understanding; Segmentation; Text agreement; Geometry/topology |
