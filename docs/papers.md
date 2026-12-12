# 建筑平面生成：方法与实验目录

[专题目录](../README.md) · [关键实验](evidence.md) · [数据协议](protocols.md)

## CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

[2026-12-03 · 首稿] · arXiv · [Paper](https://arxiv.org/abs/2612.05197)

Mingchen Gao, Tianyou Bai, Zixiang Zhang, Cheng-Lin Liu, Yan-Ming Zhang

免参数训练的规划、修订与验证流程将实例几何、空间关系、设计意图和局部反馈连接，空间记忆维护当前需求并提炼条件化经验。

IFCD在RPLAN与CubiCasa5K各设200个单次更新案例；同任务修复与跨任务记忆分开，记忆实验各20测试与180来源任务。

**比较设计。** 固定初始平面和修改指令，比较历史、需求账本与条件经验，分别测新需求满足、旧需求保持、几何有效及调用预算。

## HouseBench: Would You Live in a Generated Floor Plan?

首稿: 2026-12-01 · arXiv

[Paper](https://arxiv.org/abs/2612.01873) · [Code](https://github.com/floorplan-benchmark/HouseBench_PlanGrader) · [Data](https://github.com/floorplan-benchmark/HouseBench_PlanGrader)

Yuxin Yang, Sizhong Qin, Wenjun Zhuang, Qing Cai, Wenjie Liao, Xinzheng Lu

用隐藏参考的任务书、确定性拓扑几何检查和缺陷级评审比较 32 个模型。

300套住宅形成隐藏参考任务书，32模型按输入条件及复杂度比较。可固定评审器版本，联合报告五维缺陷、确定性拓扑几何和独立人员偏好，并检验跨地区评价稳定性。

**比较设计。** 固定任务书和评审器版本，按房间数与约束数量分层，对照独立建筑师的缺陷定位和候选排序。

## AURA: Automated universal floor plan replication for airflow and thermal analysis

[2026-12-01 · 发表] · Building and Environment · [Paper](https://doi.org/10.1016/j.buildenv.2026.115387) · [Code](https://github.com/juliet29/p1gen) · [Data](https://data.mendeley.com/datasets/3hx2jr44jb/1)

Juliet Nwagwu Ume-Ezeoke, Catherine Gorlé, Rishee K. Jain

svg2plan修复早期SVG草图的空间几何，plan2eplus据此构建带Airflow Network的EnergyPlus模型，支持布局与通风热性能比较。

实证为三个公寓平面及指定运行条件，定位是比较早期候选的相对性能；实际建成性能仍取决于工况与输入。

**比较设计。** 先比较人工和自动几何开口映射，再交叉改变门时程与窗尺寸，记录候选排序及转换成本。

## Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit

发表／卷期: 2026-12-01 · Building and Environment

[Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

Jongbaek An, Jaewon Jeoung, Taehoon Hong, Jimin Kim

固定三卧室公寓边界、房间组成与邻接，联合改变平面和窗配置，以EnergyPlus和NSGA-II比较能耗、热舒适与采光。

单个首尔公寓评价48156个独特候选，其中23.32%较基准同时改善三目标；不同目标偏好对应不同窗配置，较高采光表现关联过量日照减少。

**比较设计。** 同一公寓和模拟预算下比较仅优化房间、仅优化窗与联合优化，同时报告有效方案比例和三目标Pareto前沿。

## Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement

发表／卷期: 2026-12 · Computers in Industry

[Paper](https://doi.org/10.1016/j.compind.2026.104527)

Haolan Zhang, Ruichuan Zhang

将房间布局和门窗分阶段扩散生成，利用边界、结构墙、房间掩码、空间锚点和类型清单控制，再以无障碍检查支持局部重生成及IFC转换。

以MSD衍生标注组织多公寓任务，规则辅助门窗位置标注；评价布局质量、房间类型和开口放置，ADA与IBC检查所编码的通行条件。

**比较设计。** 固定房间布局比较门窗生成与规则放置，再固定开口条件比较局部重生成；记录门连通、路径与净空、未编辑区域保持率以及IFC转换后的几何一致性。

## Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design

首稿: 2026-11-30 · arXiv

[Paper](https://arxiv.org/abs/2612.00528)

Camilo Cruz Gambardella, Victor Calixto, Wanchao Su, Duncan Maxwell

用几何描述检索相似先例，结合 ARAP 变形与防退化修正，把设计来源保留下来。

100个案例用于适应评价，64维描述符连接边界、入口与房间组成。可固定检索库，按先例覆盖程度报告匹配、ARAP适应、修正和房间保持，并记录修改时间。

**比较设计。** 固定检索库，依次测关系匹配、适应后的几何可行率、保留房间及总修改时间，并按先例覆盖程度分组。

## FloorSight: Constraint-Guided Generation of Floorplan Room Graphs

首稿: 2026-11-28 · arXiv

[Paper](https://arxiv.org/abs/2611.38814)

Harmanjot Singh, Konstantinos Divriotis, Michalis Vazirgiannis

把部分房间图的精确可行状态提供给生成器，结合认证降低稀有需求的修复成本。

精确可行状态与认证作用于房间图要求。可分别报告稀有任务书成功、修复编辑和筛选采样，再追踪已认证关系在扩散几何落地后的保持率。

**比较设计。** 把已认证关系追踪到几何落地后，在相同采样预算下比较图阶段、最终阶段和逐次转换检查的约束保持率。

## Room-level conditional graph neural networks for shear wall layout generation in high-rise buildings

[2026-11 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107189)

Hao Leng, Ying Zhou, Yuqing Gao

RC-GNN以房间和邻接关系构图，通过FiLM条件调制及双流训练，在房间边界生成可调密度的剪力墙布局。

实验采用143张住宅平面及有限元案例；输出为既定房间组织下的初步结构布置，房间生成与结构校核需分别评价。

**比较设计。** 固定房间布局和荷载，比较墙密度控制，报告几何、结构响应及候选筛选。

## FreeLayout: Free range multi-modal input to free form floorplan generation

发表／卷期: 2026-11 · Advanced Engineering Informatics

[Paper](https://doi.org/10.1016/j.aei.2026.105110)

Hang Zhang, Anton Savov, Benjamin Dillenburger

SDXL双模式扩散统一整层分户与户内房间生成，DMPI将部分文本、图和草图映射为条件，空间注意力正则对齐词元与区域。

在SwissDwellings、MSD及RPLAN上组织完整与稀疏输入实验，分别评价层级一致性、邻接、边界及程序语义。

**比较设计。** 固定各尺度可见条件，分别评价整层到户型的一致性、局部条件满足及修复成本，并按房间规模分层。

## Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach

首次上线: 2026-10-16 · 发表／卷期: 2026 · Engineering, Construction and Architectural Management

[Paper](https://doi.org/10.1108/ECAM-06-2026-1251)

Vu Hong Son Pham, Luu Ngoc Quynh Khoi, Nguyen Huu Gia Nam

把越南住宅条款中的消防、交通与几何条件编码进GA–SA–PSO混合搜索，形成走廊型公寓楼层候选，再用SWARA权重和CoCoSo进行选择。

重复计算覆盖1000、1400、1800平方米三种容量情景；1400平方米案例选出五个可行候选，开发者户型组合目标的变化使优选方案从A2转向A3。

**比较设计。** 保留同一可行候选集，独立改变偏好权重与户型组合目标，记录排序稳定性；固定评估次数后比较混合搜索与各单算法的可行率及方案覆盖。

## RenoLayout: Unified Floorplan Renovation and Furniture Layout for Constraint-Aware Residential Design

首稿: 2026-10-15 · arXiv

[Paper](https://arxiv.org/abs/2610.21366)

Jingguo Liu, Yuanqing Liu, Chong Zhang, Yue Yang

将既有住宅改造与家具布置联合为 Geometry-as-Code 生成，区分不可变结构和可编辑元素。

200个真实前后改造案例与123项设计点分别计量。可对齐不可变结构及设计点集合，评价几何代码执行、结构保持、家具放置和逐项修改完成。

**比较设计。** 比较先房间、先家具与联合修改，逐项记录不可改结构保持、几何执行成功率和每项修改需求的完成情况。

## An evaluation guided multiagent framework for generating floor plans that comply with municipal building regulations

[2026-10-15 · 上线] · Discover Artificial Intelligence · [Paper](https://link.springer.com/article/10.1007/s44163-026-02481-9)

Aarnav Kembhavi, Aryan Rai, Prakhar Parashar, Ananmay Lohia, Mihir Arya, T. Padmashree

先例与条款双路检索连接规划、坐标、SVG和确定性评价，结构化状态维护当前约束并驱动迭代修正。

200次运行评价单层矩形住宅；计分规则覆盖已编码的尺寸和几何，三地规则替换及累积消融各有固定条件。

**比较设计。** 固定生成模型、规则和总调用预算，交叉开关两路检索与修正，分别测各类违反、条件保持和最终有效候选。

## Cascaded generative design framework for modular prefabricated buildings involving multi-performance response

发表／卷期: 2026-10-01 · Energy and Buildings

[Paper](https://doi.org/10.1016/j.enbuild.2026.117818)

Min Li, Hanxiao Pang, Sheng Yao, Jingyu Yuan, Yuheng Feng, Fei Jiao

以标准模块尺寸和房间邻接矩阵生成农村住宅平面，串联遗传算法、模拟退火与神经网络加速，再联合布局、窗尺寸和围护材料优化。

三个原型分别为两、三、四卧室，评价采光、热舒适、空气龄与能耗；布局变量与围护变量共同参与最终性能变化。

**比较设计。** 固定天气、运行与材料条件先比较布局，再逐项加入开窗和围护变量；在相同高精度模拟调用预算下比较代理加速与原始搜索，保存各目标的Pareto集。

## Masked irregular layout planning from partial input with fused modalities

发表／卷期: 2026-10 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.107120) · [Code](https://github.com/HangZhangZ/MaskLayout)

Hang Zhang, Anton Savov, Benjamin Dillenburger

图结构Transformer联合房间类型、位置、尺寸、邻接、区域和窗六类属性，以动态掩码学习部分条件，并融合矢量和图像进行并行解码。

原基准包含超过43000个不规则环境中的公寓布局，生成后对齐将矢量修订为房间多边形；可在原始输出和对齐结果上分别评价。

**比较设计。** 使用相同遮挡和边界，系统改变缺失区域；同时测补全质量及模型对已给定几何的改动。

## BlueprintAgent: Constraint-Triggered Targeted Revisits for Simulation-Ready Generation from Scanned Structural Blueprints

[2026-10 · 发表] · EMNLP 2026 Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.634/)

Zhouyuan Xu, Chen Yang, Linhao Wang, Jiansheng Fan, Chen Wang

以梁柱支持、跨度和连续性验证器的实体冲突定位，触发多模态模型对局部扫描区域的定向重读。

任务是既有结构蓝图的框架提取；其约束反馈机制可作设计工具接口参考，房间布局与建筑能耗仍是独立任务。

**比较设计。** 固定验证器，比较最终过滤、全图重试和实体重访，测修复、误改和调用次数。

## FLOORA: A Human-Aligned Domain-Specific Language Model for Architectural Design

[2026-09-28 · 首稿] · arXiv · [Paper](https://arxiv.org/abs/2609.36064) · [Code](https://github.com/AutodeskAILab/floora)

Sahand Rezaei-Shoshtari, Patryk Wozniczka, Shu Ishida, Gregg Streuber, Farnoosh Javadi, Jeffrey Landes, Angela Ju, Muhammad Azam, Bryan Lim, Johan Luttun, Indrajeet Haldar, Jonathan Shaw, Beatriz Guerra, Ivan Sosnovik, James Stoddart, Robert Giaquinto, Adam Gaier

以紧凑领域语法、专用tokenizer、预训练及建筑师反馈训练小模型，GRPO结合有界偏好分数与可验证几何和功能奖励。

任务为给定体量的多户住宅布局；合成、OSM与人工偏好分开评价，100个输入由10位评价者评分并按输入聚类估计区间。

**比较设计。** 固定体量、token预算和采样次数，对比普通与专用tokenizer、仅可验证奖励与加入偏好模型，分别测联合检查及建筑师选择。

## Gradient-based representation for open-plan residential layout generation with architectural evaluation

首次上线: 2026-09-08 · 发表／卷期: 2026 · Frontiers of Architectural Research

[Paper](https://doi.org/10.1016/j.foar.2026.07.013)

Berfin Yildiz, Gulen Cagdas, Ibrahim Zincir

以连续空间场表达开放住宅中的功能过渡与重叠，生成后转换为矢量布局，联合建筑、空间性能及统计相似度评价。

正交与非正交几何分别比较墙体碎片、整合及公共私密层级；连续场到矢量的阈值和构件化过程属于评价条件。

**比较设计。** 在同一生成器、数据和几何下对照离散标签与连续场，并对矢量化阈值作敏感性分析，记录碎片、通行及层级关系。

## Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency

发表／卷期: 2026 · 会期: 2026-09-07/2026-09-11 · eCAADe 2026

[Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)

Dania Al-Harasis, Wassim Jabi

以固定空间任务书图为目标，联合搜索邻接和房间属性；GA停滞时触发模拟退火，并在搜索结束后进行局部细化。

一个55空间、64条邻接的教育治疗参考图上，每种方法进行30次、100代搜索。最终适应度均值GA–SA为0.751、GA为0.472；最佳个体的合规率另计。

**比较设计。** 固定参考图和目标权重调度，在相同评估预算下比较固定间隔与停滞触发局部搜索，分开统计30次分布、最佳图和后续几何实现。

## Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design

发表／卷期: 2026 · 会期: 2026-09-07/2026-09-11 · eCAADe 2026

[Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

Miguel Caroço, Tiago Farinha, Inês Caetano, António Leitão

ComplyScan将空间、邻接和包含关系组织为层级参数图，规则函数从建筑根节点查询所需属性；设计工具把修改后的布局送入Julia验证引擎，再将元素级反馈返回界面。

住宅改造示例在意大利Quarto Palazzo既有办公楼上演示模块布局调整，规则集采用葡萄牙RGEU。厨房6m²、卫生间3.5m²等阈值属于论文实现的规则配置；验证为交互案例展示。

**比较设计。** 在固定结构网格和规则版本下，对面积、开口和轮椅回转空间做单项及联合编辑，统计反馈时延、规则触发、修订次数和修改保持率，并比较逐步反馈与集中末端检查。

## Single-Agent RL approach for path planning and floor plan design in dynamic environments

[2026-09 · 发表] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104461)

Isabelle Fitkau, Timo Hartmann

以PPO在多房间导航训练中动态放置门，将路径策略学习与建筑环境修改连接。

属于门配置子任务；单智能体原型不代表完整平面生成或真实人群/全部消防规范验证。

**比较设计。** 固定房间几何，比较固定开口、优化开口与策略联合更新，分别记录路径成本、门有效性及所实现的通行规则。

## HyperMB: A hypergraph representation and learning framework for modular building layout design decisions

[2026-09 · 发表] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2026.104799)

Yuchen Gao, Weisheng Lu, Yi Zhang, Ziyu Peng

以房间、墙节点及模块高阶超边组织模块建筑表示，学习功能分类、模块可行性及模块超边生成。

摘要中简单布局91%有效率属于模块超边生成，不能当成完整建筑平面合格率；复杂模块情形仍有限制。

**比较设计。** 固定数据，比较房间图、房间—墙二部图和模块超图，再用独立几何检查验证生成模块关系的可实现性。

## An integrated intelligent design framework for modular buildings: From multi-shape layout generation to structural performance comparison

[2026-09 · 发表] · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2026.117382)

He Zhao, Jie-Feng He, Chen Wang

对预设计平面提取特征，以动态回溯排列含L形的多形模块，保持内部墙网对齐，并连接有限元与结构/经济方案比较。

任务是已有建筑蓝图的模块划分与布置，不是从需求生成新功能平面；50–60秒与人工基线对比不能写成相对学习生成器的优势。

**比较设计。** 固定蓝图和模块库，对比回溯、约束求解和学习辅助搜索，测覆盖、拼缝、碰撞及搜索开销。

## A Unified Engineering–Semantic Framework for Transforming AI-Generated Residential Floor Plans into CAD Drawings and BIM Models

[2026-08-26 · 发表] · Buildings · [Paper](https://doi.org/10.3390/buildings16173422)

Yujia Xie, Ting Zhou

用 ColorPlan、TopoPlan、PolyPlan 将不同平面表示统一到工程语义 JSON，再映射到 CAD/BIM。

165 个预先满足转换条件的单层样本；转换成功率不能代替原始生成有效率和完整工程合规率。

**比较设计。** 把输入条件合格、语义转换和CAD/BIM完成分开，逐阶段记录房间、开口、尺度及材料信息的保留。

## A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning

首次上线: 2026-08-07 · 发表／卷期: 2026-11-01 · Journal of Computing in Civil Engineering

[Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)

Haolan Zhang, Ruichuan Zhang

需求解释与多模态先例检索、专家规划、气泡图执行、规则及语言反馈由导演模块协调，气泡图确定后再用扩散模型生成完整平面。

Tell2Design实验比较几何质量与语义对齐，并以办公和多公寓案例扩展输入情境；检索、专家协作、气泡图及后续扩散分别承担信息与几何转换。

**比较设计。** 固定基础模型、先例库和总调用预算，交叉控制检索、角色规划和反馈；分别保存需求、气泡图与最终几何，测量每一步的约束保持率。

## Single-Stage Graph-Based Floorplan Generation

首次上线: 2026-07-13 · 发表／卷期: 2026-07-13 · IEEE Access

[Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

Yusuke Takeuchi, Qi An, Atsushi Yamashita

单阶段Graph Beta Diffusion联合生成墙交点坐标和连边，以交点数作为输入条件；噪声调度下的Manhattan对齐损失为几何正交提供训练信号。

RPLAN采用74000/3000/3000划分，评测生成3000图。5M参数模型FID19.14，移除对齐损失为149.86；同表GSDiff为29M/FID4.83。图断连9.5%/18.2%与交叉边样本36.6%/2.3%分别描述本方法/GSDiff的结构表现。

**比较设计。** 匹配节点数分布、训练划分、渲染和采样步数，比较联合与分阶段图生成；分开统计FID、连通、交叉严重度、正交误差、内存与单样本耗时，并保存几何修复前后结果。

## A visual privacy-aware plan layout generation framework

首次上线: 2026-07-11 · 发表／卷期: 2026 · Journal of Asian Architecture and Building Engineering

[Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

Raşit Eren Cangür, Ayşe Özlem Dal, Orkan Zeynel Güzelci

在174个公共卫生间平面上，以AHP权重和视域分析构造隐私标签，按性别及高低隐私分组训练四个Pix2Pix模型，并组织专家评价。

256×512输入为边界、墙和入口，输出为功能设施分区；300轮、batch1。数据组规模、增强及隐私标签来源共同定义比较。

**比较设计。** 按原项目先划分再增强，固定各组样本和训练预算，比较隐私分数与独立专家评分，并测试新入口和边界条件。

## Mitigating Domain Shift in Conditioned Floor Plan Generation: Synthetic Pre-training for Data-Efficient Adaptation

首稿: 2026-07-07 · arXiv

[Paper](https://arxiv.org/abs/2607.06483)

Matthieu Ospici, Arnaud Gueze, Luc Bourrat, Adrien Bernhardt

在 RPLAN、MagicPlan、Swiss Dwellings 间测迁移，以严格几何合法的合成数据预训练。

三种来源语料构成跨域比较，几何合法性和建筑偏好分别计分。可固定目标域标注预算，比较真实与合成初始化，并按来源建筑划分测试迁移方向。

**比较设计。** 固定真实数据适应预算，按建筑及来源划分，分别测几何合法性与建筑偏好，并比较各方向的迁移。

## Integrating spatial and structural considerations in floor plan transformations of historic masonry buildings

发表／卷期: 2026-07 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.106878)

Daniele M.S. Paulino, Corentin Fivet, Heather Ligler, Rebecca Napolitano

a-ARCH把公寓分配、采光和流线的交互工具与结构多目标优化连接，比较顺序耦合和并行备选，结构目标包含静力偏心与建拆成本。

历史砌体改造案例展示多种干预策略的性能与成本权衡；空间方案、结构方案和二者组合分别组织评价。

**比较设计。** 在相同预算下加入联合搜索对照，报告空间合格、结构目标、干预成本和不兼容候选组合。

## A deep reinforcement learning-driven method for generating alternative architectural spatial layouts

发表／卷期: 2026-07-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2026.117198)

Min Chae Seo, Bo Rang Park, Young Jae Choi, Jin Chul Park, Jin Woo Moon

以房间为智能体分别学习邻接、朝向和能效目标，再联合训练多目标布局策略；变化任务通过额外学习适应。

原住宅场景在训练后74秒内生成满足给定条件的布局；生成耗时、适应训练和能效评价各保留独立预算。

**比较设计。** 比较零新增学习、固定预算适应与从头训练，分别记录任务书保持、适应成本及独立模拟结果。

## AI-Assisted Residential Layout Generation: A Comparative Study of PlanFinder and Human-Designed Apartment Plans in Polish Multi-Family Housing

[2026-06-24 · 上线] · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/13/2502)

Jan Szot, Bartosz Regulski, Ewa Pruszewicz-Sipińska

在九个波兰住宅单元上比较PlanFinder生成与建筑师参考，按建筑要求、空间组织和人体工学建立二值及加权评价。

使用2026年2月版本与Revit2026；每单元生成2–3个变体再选择，固定构件和默认尺寸条件定义该探索性比较。

**比较设计。** 保留全部生成候选及筛选时间，对照修正前后评分，分别记录强制项、偏好项与人工修改成本。

## DPLAN: Minimal Connectivity to Floorplan Generation

首稿: 2026-06-19 · arXiv

[Paper](https://arxiv.org/abs/2606.21159)

Rohit Lohani, Krishnendra Shekhawat

从门连接和禁止相邻要求构造可平面嵌入图，再生成矩形或正交分区。

矩形地块支持门连接与禁止邻接任务，矩形或正交分区分别记录。可使用匹配的可行/不可行任务书，检查门路径、重叠、空隙及求解时间，并显式记录尺度条件。

**比较设计。** 使用匹配的可行与不可行任务书，逐项测必需门连接、禁止邻接、几何重叠及得到可实现分区的时间。

## Exploration of Early-Stage Floor Plan Design for University Research Buildings Based on a Conditional Diffusion Model

[2026-06-11 · 上线] · Buildings · [Paper](https://www.mdpi.com/2075-5309/16/12/2348)

Zimo Chen, Yufei Liu, Zhenling Wu, Bing Li

边界掩码与功能面积比例共同控制二维语义网格扩散，先生成水平交通再生成布局，并以统计网络约束面积。

实验含600个标准层训练样本和10个留出项目；几何边界、交通连通与多约束同时满足各有定义。

**比较设计。** 固定项目划分和候选预算，分别消融交通分阶段与面积统计约束，报告原始候选的联合合格及筛选工作量。

## Text-conditioned irregular floorplan generation via composable inpainting diffusion

首次上线: 2026-06-05 · 发表／卷期: 2026-10 · Automation in Construction

[Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)

Hang Zhang, Anton Savov, Benjamin Dillenburger

结构化语言、图和草图通过可组合扩散及边界修补控制不规则平面。

SwissDwellings衍生数据采用80/10/10划分；Acc以超过一半输入条件兑现计单例成功。完整模型FID5.84和Acc0.87分别描述图像分布与该阈值下的成功率。

**比较设计。** 在同一任务书下交叉控制文本、图和草图，报告逐条件满足、保护区域保持以及区域条件冲突。

## HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes

首稿: 2026-06-04 · 首次上线: 2026-09-13 · 发表／卷期: 2026-09-13 · 会期: 2026-09-08/2026-09-12 · ECCV 2026

[Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)

Wenbo Li, Xiaoliang Ju, Zipeng Qin, Rongyao Fang, Hongsheng Li

将需求生成的平面编码为带门窗附件的K-D树，以Qwen3-4B和LoRA学习轴向空间划分，再接入整屋家具与可操作物体布置。

arXiv v1的平面实验随机生成500个方案，报告图连通有效率87.7%，并按1–10房间统计有类型与无类型图多样性；24人平面排序和30人家具评价各有任务。

**比较设计。** 固定训练项目、需求和采样预算，对照K-D树与房间多边形表示，联合统计覆盖、重叠、门连通和两种图多样性；平面与家具阶段分别评价。

## Adjacency-driven floor plan generation with Pix2Pix: a hybrid user-centered workflow

首次上线: 2026-06-03 · 发表／卷期: 2026-06-03 · Architectural Intelligence

[Paper](https://doi.org/10.1007/s44223-026-00123-9)

Md. Fahim Hasan Rezve, Shuva Chowdhury

邻接与私密分区由符号层编码和评价，Pix2Pix将草图翻译为平面图，交互反馈支持用户反复修改空间关系。

100对住宅图像、256²分辨率和500轮训练用于图像翻译；8人探索性研究比较前后两轮操作，邻接Jaccard、面积偏差、私密一致与中心距离分项计分。

**比较设计。** 平衡任务顺序，对比规则、生成器及二者组合，并在图片和矢量转换后重新检查矩阵中的同一需求。

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

发表／卷期: 2026-06 · CVPR 2026 主会

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html)

Shuhan Miao, Biru Cao, Junling Zhuang

用房间与家具的异构图联合表达整套住宅，以共享图自编码器和带掩码条件的潜在扩散支持不同完整度的布局条件。

3D-FRONT室内域中按条件完整度评价房间与家具联合生成。可固定可见属性，比较先房间、先家具及联合策略，分别记录放置、通达、修改保持和建筑实体转换。

**比较设计。** 对齐可见属性，比较先房间、先家具和联合生成，测放置、通达及修改保持。

## ChatAssistDesign: A language-interactive framework for iterative vector floorplan generation via conditional diffusion

发表／卷期: 2026-06 · Information Fusion

[Paper](https://doi.org/10.1016/j.inffus.2025.104091)

Luping Li, Xing Su, Han Lin, Haoying Han, Chao Fan, Zhao Zhang, Hongzhe Yue

语言设计代理解释用户意图，ConDiffPlan条件扩散生成矢量平面，并支持在既有布局上进行局部交互修改。

对话、初始布局与修改范围共同定义迭代任务；可逐轮追踪新要求、兼容条件及未编辑区域。正式卷期为2026年6月。

**比较设计。** 固定初始平面和修改序列，分别测新需求完成、早先兼容条件保持以及整段对话的时间与调用成本。

## Automated Building Layout Generation and Evaluation through Stakeholder Values

首次上线: 2026-05-26 · 发表／卷期: 2026-09-01 · Journal of Architectural Engineering

[Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

Vijayalaxmi Sahadevan, Kane Borg, Koshy Varghese, Vishal Singh

VALGEN先用力导向方法生成建筑布局，再计算七项几何设计性能指标，最后按利益相关方的权重映射为价值分数，通过交互界面比较方案。

原刊摘要报告生成数百个候选、其中90%具有独特性，并与人工方案作案例比较。物理指标、权重和价值分数分为三个层次；候选独特性描述方案覆盖，性能指标与偏好排序对应各自的评价阶段。

**比较设计。** 固定同一候选集和几何指标矩阵，仅改变利益相关方权重，报告排序变化、Pareto覆盖与选案稳定性；另开实验改变生成器，比较相同偏好下的可行候选覆盖。

## HypergraphFormer: Learning Hypergraphs from LLMs for Editable Floor Plan Generation

首稿: 2026-05-18 · arXiv

[Paper](https://arxiv.org/abs/2605.18932)

Nikita Klimenko, Hesam Salehipour, Parham Eftekhar, Amir Khasahmadi, Ramon Elias Weber

使用 LLM 学习超图文本表示，把房间关系和不规则边界分离，支持编辑。

超图关系、几何落地与局部编辑分别评价。可对齐房间关系及不规则边界，固定监督与采样预算，联合报告关系一致、几何、域外数据效率及编辑后保持。

**比较设计。** 对齐房间关系和边界信息，分别测超图一致、几何落地以及局部编辑后的条件保持。

## Generative Floor Plan Design with LLMs via Reinforcement Learning with Verifiable Rewards

首稿: 2026-05-13 · 发表／卷期: 2026-07 · ACL 2026 Findings

[Paper](https://aclanthology.org/2026.findings-acl.1326/) · [Code](https://github.com/ludolara/floor-plan-rlvr)

Luis Lara, Aristides Milios, Zhihao Luo, Aditya Sharma, Ge Ya Luo, Christopher Beckham, Florian Golemo, Christopher Pal

将面积、尺寸与连接要求转成可验证奖励，用 RL 改善结构化文本平面生成。

面积、尺寸、连接和重叠分别计分，再报告全部条件同时满足率。可固定采样与筛选预算，分解SFT和可验证奖励的贡献，并按房间数量检验复杂度。

**比较设计。** 固定采样预算逐项加入奖励，报告每类条件、全部条件同时满足、原始候选合格及筛选后的结果。

## C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model

发表／卷期: 2026 · 会期: 2026-05-13/2026-05-15 · IEEE收录: 2026-07-06 · CSCWD 2026

[Paper](https://ieeexplore.ieee.org/document/11582704/)

Huande Liu, Weiping Zheng, Dongwei Liu

条件嵌入编码语义及边界，推理时用边界与面积投影配合渐进去噪，生成矢量房间布局。

在RPLAN任务评价几何约束、空间兼容与生成质量；投影步骤、最终相交约束及推理预算分别记录。

**比较设计。** 固定去噪器和条件，比较逐步投影、仅末步投影及原始输出，分别测边界、面积、相交、兼容性和有效候选耗时。

## Space layout automation and optimization for energy-efficient buildings: A multi-objective evolutionary approach with machine learning analytics

首次上线: 2026-02-22 · 发表／卷期: 2026-05-01 · Energy and Buildings

[Paper](https://doi.org/10.1016/j.enbuild.2026.117213)

Peiying Huang, Xing Zheng, Yi Zhang, Pengyuan Shen

多目标进化与动态能耗模拟联合搜索混合用途多层建筑热区拓扑，随机森林与可解释分析归纳布局特征。

固定轮廓与围护结构的案例中，热区拓扑优化最高降低5.5%能耗，主要收益来自制冷；空间变量和负荷分项共同构成结果条件。

**比较设计。** 在相同模拟预算下比较仅拓扑和包含几何的优化，保留全年与分项负荷，并明确每组可改变的设计变量。

## Deep learning and computer vision for small residential space layout generation and quantitative evaluation

发表／卷期: 2026-05-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2026.116144)

Yi Man, Changxiang Ding, Zihuan Zhang, Ping Shu

Graph2Plan与Pix2PixHD生成小住宅功能和家具布局，空间句法、视觉分析及多准则评价连接开放度、流线、功能与适应性。

14373张平面用于图纸分析，30平方米案例提供住户评价；Spearman0.92描述评分排序相关，两种评价单位分别组织。

**比较设计。** 分别留出户型和评价者；比较评分器时固定生成器，报告分项排序相关及最差群体结果。

## Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation

发表／卷期: 2026 · 会期: 2026-04-26/2026-05-02 · CAADRIA 2026

[Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)

Yin Zhang, Frederick Chando Kim

房间智能体先生成气泡图，再经加权Voronoi、网格分配及交通细化形成改造平面；现有结构和服务核参与约束，NSGA-II连接采光与冷热负荷优化。

上海1987年住宅的相邻两户合并个案测试4组功能需求；第3组以种群50、30代优化，报告23个Pareto方案与约24.25小时计算。结构保留与局部干预共同构成改造情境。

**比较设计。** 固定结构、服务核、天气和运行假设，对照功能重排、边界调整和局部结构干预三种自由度，分别保存拆改量、通行、sDA与冷热负荷。

## Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits

发表／卷期: 2026 · 会期: 2026-04-26/2026-05-02 · CAADRIA 2026

[Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

Yichao Shi, Tzu-Chieh Kurt Hong

用确定性形状语法生成parti、墙门窗图和带家具平面的对应序列，固定模型与数据划分，比较直接生成和两阶段生成；SSIM与专家FPVI分别记录外观、功能和制图质量。

源语料含71334条序列，训练子集为500/1000/2000/5000/10000对，验证和测试固定且独立。FPVI由两位评审对500/1000/2000/5000四档每条件10项输出评分并协商；约1000对后的SSIM平台对应固定pix2pix架构和训练协议。

**比较设计。** 锁定语法、划分、渲染和优化设置，交叉比较直接映射、真值墙门窗输入及预测墙门窗级联；随训练量记录SSIM、FPR、DPR、FPVI、收敛轮数和总训练成本。

## What a Comfortable World: Ergonomic Principles Guided Apartment Layout Generation

首稿: 2026-04-09 · Eurographics 2026 Short Papers

[Paper](https://diglib.eg.org/handle/10.2312/egs20261019) · [Code](https://github.com/Musialski-Research-Group/WhatAComfortableWorld) · [Project](https://comfortableworld.github.io/)

Piotr Nieciecki, Aleksander Plocharski, Przemyslaw Musialski

在GPT-2矢量序列生成中加入可微房间邻近代价和动态加权，改善论文定义的人体工学指标。

论文案例的人体工学代价为0.502→0.353 m，完整覆盖为79.83%→74.19%，两项共同报告。可扫描损失权重，并固定真值边界及入口，联合检查覆盖、邻近和门路径。

**比较设计。** 扫描损失权重，同时测覆盖、邻近代价、有效门连接路径及独立建筑偏好。

## Unified Vector Floorplan Generation via Markup Representation

首稿: 2026-04-06 · CVPR 2026 主会

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shiohara_Unified_Vector_Floorplan_Generation_via_Markup_Representation_CVPR_2026_paper.html) · [Project](https://mapooon.github.io/FMLPage/)

Kaede Shiohara, Toshihiko Yamasaki

用统一标记语法表达边界、房间与门，将多种条件任务统一为变长序列生成。

单层布局中的边界、房间及门共享标记语法。可分别评价无条件、边界、关系图和补全任务，固定可见属性，再检查变长解析、关系保持和新条件组合。

**比较设计。** 对齐各任务输入属性，分别测解析、关系保持、几何及新条件组合的迁移。

## A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes

首次上线: 2026-04-06 · 发表／卷期: 2026 · Architectural Engineering and Design Management

[Paper](https://doi.org/10.1080/17452007.2026.2651208)

Xueliang Yang, Qian Chen

融合GAN与图注意力生成矢量布局，通过RevitAPI连接房间边界与参数化三维模型，并提供交互约束编辑原型。

RPLAN原型以生成真实性和工作流展示组织评价；图关系、矢量几何与BIM对象各有对应的有效性。

**比较设计。** 固定输入关系图，逐层保存矢量、房间边界及Revit对象，比较转换前后的邻接、开口和局部修改保持，并记录修复成本。

## Proactive health oriented residential floor plan generation via controllable multi agent deep reinforcement learning

发表／卷期: 2026-04 · Developments in the Built Environment

[Paper](https://doi.org/10.1016/j.dibe.2026.100934)

Yi Man, Hanhan Zhang, Ping Shu

Rein2Plan把主动健康因素映射为可计算空间奖励，通过多智能体深度强化学习控制住宅布局目标。

原研究以几何合规、房间连接、健康导向宜居性指标及专家评价检验奖励设计；各指标按空间目标分别解释。

**比较设计。** 固定任务书逐项消融奖励，分别记录几何、活动机会与独立行为评价，使空间代理目标和行为效果各有对应指标。

## Floorplan Generation by Alternating Geometry and Semantics Optimization

首次上线: 2026-03-30 · 发表／卷期: 2026-03-30 · Computer Graphics Forum 2026

[Paper](https://doi.org/10.1111/cgf.70370) · [Project](https://wutomwu.github.io/publications/2026-FloorplanGSO/paper.pdf)

Wenming Wu, Sizhe Hu, Ligang Liu, Liping Zheng, Xiao‐Ming Fu

交替细化房间包围盒与平面语义图，由二者共同构成矢量平面；边界、拓扑图和气泡图提供不同层次的生成条件。

几何位置与语义分区分别进入迭代优化，适合在相同条件下比较多样性、房间形状与关系保持。正式首次上线2026年3月30日。

**比较设计。** 对齐修正预算，对比固定语义和交替语义更新，逐轮测几何、标签、关系及修复次数。

## HouseTune: Two-Stage Floorplan Generation with LLM Assistance

首稿: 2024-11-19 · 发表／卷期: 2026 · AAAI 2026

[Paper](https://doi.org/10.1609/aaai.v40i16.38417) · [PDF](https://ojs.aaai.org/index.php/AAAI/article/download/38417/42379)

Ziyang Zong, Guanying Chen, Zhaohuan Zhan, Fengcheng Yu, Guang Tan

LLM通过分步提示生成结构化Layout-Init，双噪声先验保持扩散在加噪和去噪阶段持续使用初始布局，再生成Layout-Final。

正式AAAI论文用GPT-4o提取10000个初始方案，六房任务开展消融；FID、图编辑兼容度和IoU分别评价，单阶段/两阶段表与跨方法主表分开。

**比较设计。** 对相同初始布局替换修正器，再固定修正器比较语言模型，报告任务书保持及端到端耗时。

## Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

首稿: 2026-03-12 · CVPR 2026 主会

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_Tokenization_Allows_Multimodal_Large_Language_Models_to_Understand_Generate_and_CVPR_2026_paper.html) · [Project](https://housemind.github.io/) · [Data](https://cloud.tsinghua.edu.cn/f/7cbe9e7039f843e78236/)

Sizhong Qin, Ramon Elias Weber, Xinzheng Lu

通过房间实例离散 token，统一平面理解、生成与编辑。

房间实例token的理解、生成及编辑分别评价。可固定房间条件和编辑范围，联报解析、原始几何、后处理几何与未改实例保持，并按文本任务和补全任务分组。

**比较设计。** 采用相同房间编辑和补全遮挡，分别测token理解、原始几何、修复后几何及未改实例保持。

## Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning

首次上线: 2026-03-12 · 发表／卷期: 2026-03-12 · Architectural Intelligence

[Paper](https://doi.org/10.1007/s44223-026-00114-w)

Zhenyu Wang, Yufan Meng, Chen Xu, Fang Zheng

体育馆功能块与详细平面分两阶段生成；显式规则先筛选，CNN按与建成先例的拓扑及面积比例相似性排序，再由建筑师选定下一阶段输入。

200个收集案例筛为149个原始平面，增强后形成三组各434个样本；应用案例生成120个功能块候选。CNN输出为先例来源标签的分类分数，评价阶段另有功能、面积和颜色一致性检查。

**比较设计。** 先按原项目划分再增强，在同一生成来源内交叉构造功能缺陷与合格样本，比较规则、CNN和建筑师选择，并记录筛选前后候选覆盖与编辑成本。

## The application of a deep reinforcement learning method in performance-based building renovation

首次上线: 2026-03-12 · 发表／卷期: 2026-04 · Journal of Computational Design and Engineering

[Paper](https://doi.org/10.1093/jcde/qwag024)

Anqi Dai, Xinyi Zhang, Mingchun Hu, Xiaohu Liu

在固定房间边界内用单智能体PPO重新分配功能，动作掩码控制可选分配，人员活动模拟为能耗和人流目标提供输入。

香港教育楼一个标准层含25个房间、6类功能；房间数量、边界与功能数量保持。表3的PPO年度总负荷374577.67kWh、人流距离89868.00m与原方案、GA分别比较。

**比较设计。** 固定房间几何、功能数量和人员活动规则，匹配PPO与GA的模拟调用预算，分别测功能分配、噪声相邻代理、中心距离代理、能耗与真实通路距离。

## Why floor plan object detection breaks under real scans: a controlled study of robustness limits

[2026-03-09 · 上线] · 发表 2026-11 · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107193) · [Code](https://github.com/andreacar/floorplan-detection-scan-robustness) · [Project](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6378246) · [Data](https://doi.org/10.5281/zenodo.18890484)

Andrea Carrara, Stavros Nousias, André Borrmann

用同布局同标注的干净图与扫描图，以及目标区/背景组合实验，分离几何描绘变化和背景噪声对检测定位的影响。

诊断对象是平面目标检测；结果依赖类别、尺度和定位阈值，不能直接等同生成设计质量。

**比较设计。** 交叉干净、目标描绘变化和背景变化条件，配合原生与提取几何，追踪解析新增错误。

## Rethinking Floorplan Generation with Space Syntax: From Design Theory to Model Improvement

首稿: 2026-02-26 · arXiv

[Paper](https://arxiv.org/abs/2602.22507)

Zhuoyang Jiang, Dongqing Zhang, Qingxiang Liu, Yuxuan Liang

用空间句法提取通行图，以理论驱动的功能分布指标指导后训练。

v4以四个住宅语料、15个国家的功能分布建立比较，并在五个扩散骨干上评价后训练。可固定任务书扫描理论奖励，联合报告IPD、PIAD、门路径及独立使用反馈。

**比较设计。** 在同一任务书上扫描理论奖励权重，同时测图整合度、实际门连接路径及独立使用评价。

## Directly from Alpha to Omega: Controllable End-to-End Vector Floor Plan Generation

首稿: 2026-02-23 · 发表／卷期: 2026-07 · IEEE Transactions on Visualization and Computer Graphics

[Paper](https://doi.org/10.1109/tvcg.2026.3665422)

Shidong Wang, Renato Pajarola

端到端扩散联合拓扑和几何，减少预设多阶段流程的限制。

边界输入下分别评价拓扑、几何与用户控制。可对齐参数、条件和推理预算比较联合及分阶段生成，再按尺寸、门连接、覆盖与多样性分解误差。

**比较设计。** 对齐参数和推理预算比较联合与分阶段模型，按关系要求和几何要求分解错误。

## TLC‐Plan: A Two‐Level Codebook Based Network for End‐to‐End Vector Floorplan Generation

首稿: 2026-02-06 · 首次上线: 2026-03-30 · 发表／卷期: 2026-03-30 · Computer Graphics Forum 2026

[Paper](https://doi.org/10.1111/cgf.70360) · [Code](https://github.com/w695874/TLC-PLAN)

Biao Xiong, Zhen Peng, Ping Wang, Qiegen Liu, Xian Zhong

两层VQ-VAE先编码语义房间包围盒，再以多边形码细化局部几何；CodeTree统一层级，自回归Transformer按边界采样。

RPLAN与LIFULL分别评价层级生成；原摘要RPLAN FID1.84/MSE2.06保留各自指标定义。首稿2026年2月6日，正式首次上线3月30日。

**比较设计。** 固定码本容量和采样预算，把重构、房间位置、多边形形状和联合条件误差分别报告。

## Boundary-Constrained Diffusion Models for Floorplan Generation: Balancing Realism and Diversity

首稿: 2026-02-02 · 发表／卷期: 2026 · ESANN 2026

[Paper](https://doi.org/10.14428/esann/2026.es2026-75)

Leonardo Stoppani, Davide Bacciu, Shahab Mokarizadeh

边界交叉注意力改善边界服从，提出固定条件下的 Diversity Score。

固定边界条件下联合报告边界服从、FID和Diversity Score，并按训练时长及引导强度组织比较；留出轮廓用于检验数据先验对生成分布的影响。

**比较设计。** 固定边界和房间条件，扫描引导强度，同时报告有效性、FID、多样性与留出轮廓表现。

## Residential-ECG: AI-driven one-step generation of low-energy residential floor plans

发表／卷期: 2026-02-01 · Sustainable Cities and Society

[Paper](https://doi.org/10.1016/j.scs.2026.107134)

Pengyu Zeng, Yujian Huang, Jun Yin, Yi Zhang, Shuai Lu

将住宅能耗代理与生成模型连接，使能耗条件进入一步平面生成流程；预测器与生成器按各自任务评价。

能耗预测R²、候选资料筛选收益和生成结果的能耗变化属于不同评价环节，可分别追踪原候选、筛选集与生成方案。

**比较设计。** 固定天气、时程与平面来源，独立模拟随机和优化输出，并把离线数据构建与在线生成成本分列。

## Predicting building layout structure and features via planar duality and graph neural networks

[2026-02 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106681)

Kuntao Hu, Nannan Zhang, Tianning Yao, Ziqi Xu, Xing Chen, Liang Sun

DualGAT通过平面对偶构造节点—边—面表示，以面邻接传递信息，联合预测建筑布局特征与连接。

数据为九栋教育建筑的48张平面；节点特征和连接预测的准确率与最终几何布局合格率分别评价。

**比较设计。** 对齐数据和参数，比较节点边与节点边面模型，再接相同解码器和几何检查器。

## Automated generation of housing layouts using graph-rules

发表／卷期: 2026-02 · Computers & Graphics

[Paper](https://doi.org/10.1016/j.cag.2025.104506)

Shiksha, Rohit Lohani, Krishnendra Shekhawat, Arsh Singh, Karan Agrawal

将邻接、禁止邻接、内外房间位置与交通要求组织为图规则，生成房间关系图及带尺寸的矩形或正交住宅平面。

展示1BHK、2BHK和3BHK住房需求，生成边界为矩形，房间可为非矩形；生成后的外轮廓和房间形状定制由人工调整参与。

**比较设计。** 以相同房间清单、尺寸及允许邻接为输入，报告图枚举覆盖、几何实现率、首个可行解时间和人工修订量，再按约束冲突程度分组。

## FP-MAE: A Self-Supervised Model for Floorplan Generation with Incomplete Inputs

首次上线: 2026-01-29 · 发表／卷期: 2026-01-29 · Buildings

[Paper](https://doi.org/10.3390/buildings16030558)

Jing Zhong, Ran Luo, Peilin Li, Tianrui Li, Pengyu Zeng, Zhifeng Lei, Tianjing Feng, Jun Yin

将不完整线稿或色彩图分为patch，利用MAE与轻量ViT从可见区域预测缺失内容，比较随机及连续区域的多种掩码。

原方法在7000/500/500张图像上训练、验证和测试，颜色编码与几何增强分别处理；可见patch分布和缺失区域共同影响重建。

**比较设计。** 固定遮挡和可见信息，测试已有区域保持、重建房间连接及不同缺失面积比例的影响。

## A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary

首次上线: 2026-01-22 · 发表／卷期: 2026-01-22 · AI for Architecture · CDAC 2024 proceedings (2026)

[Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

Ximing Zhong, Jiadong Liang, Xianchuan Meng

RoomAgent把功能气泡图、建筑边界和语言请求转成房间特征，RoomGNN在网格节点间预测墙体类别，再实例化三维房间分隔；语言输入支持后续尺寸和位置修改。

Housegan-Grid衍生图用于墙类别学习；测试图重建平均交叉熵为0.41。生成示例的RAI均超过50%，其中图2.8(8)为RAI57%/REI43%；章节于2026年发表，会议归属CDAC 2024。

**比较设计。** 固定房间程序与边界，分别改变边界复杂度和修改指令，记录墙类别误差、房间围合、门路径连通及受保护房间的变化量，并分开报告重建测试与新布局生成。

## Multimodal integration for advanced floor plan symbol spotting

[2026-01 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106659)

Jici Xing, Guowei Gao, Tianyi Zeng, Jianga Shang, Yu Han, Zhenghua Tao, Guoying Liu

融合栅格、几何与文本语义，在预定义矢量和预测矢量两种条件下进行符号识别，研究上游几何误差的传播。

输出是符号类别和实例信息；完整门墙拓扑、尺寸和设计约束需再接独立检查。

**比较设计。** 固定图纸，把真值矢量替换为预测矢量，分别测符号错误及下游连接变化。

## Climate-adaptive building design through explainable AI: 3D spatial layout automation and evolutionary optimization across climate zones

首次上线: 2025-12-23 · 发表／卷期: 2026-01-15 · Journal of Building Engineering

[Paper](https://doi.org/10.1016/j.jobe.2025.115028) · [Project](https://www.cribelab.org/publications/climate-adaptive-building-design-through-explainable-ai-3d-spatial-layout-automation-and-evolutionary-optimization-across-climate-zones)

Peiying Huang, Yanxiang Yang, Wen Gao, Xing Zheng, Pengyuan Shen

对八层办公案例以网格/几何约束自动生成三维空间布局，接入能耗模拟及SPEA-2/HypE进化优化，再以RF和SHAP解释五气候区的空间特征。

同一八层办公原型在五城市气候下评价，采暖与制冷负荷分别计量。可固定运行条件比较气候响应，再留出建筑原型，并对SHAP提示的调整重新模拟。

**比较设计。** 先固定几何和运行条件只改变天气，再留出一种建筑原型，并对SHAP提出的空间调整做受控重新模拟。

## LayoutBridge: Anisotropic Brownian Bridges for Public Indoor Floorplan Generation

 · NeurIPS 2026 主会

[Paper](https://neurips.cc/virtual/2026/poster/152710) · [Code](https://github.com/lalalalaxxx/LayoutBridge)

Tongyang Dai, Ruipeng Gao, Feng Liu, Wenqiu Bai, Lingkun Li, Qiang Ni

从结构条件到目标布局建立潜空间布朗桥扩散，面向开放走廊和非曼哈顿公共空间；提出 PISF 数据集。

PISF的3517个公共空间平面与住宅基准分别评价。可按开放走廊、房间数量和非轴对齐形状分组，固定条件信息与采样预算，联合报告BIoU、FID、连接和几何。

**比较设计。** 按走廊开放程度、房间数和非轴对齐分层，在相同条件信息下测连接与几何。

## CG-Floor: Centroid-Guided Diffusion for Large-Scale Floorplan Generation

 · CVPR 2026 主会

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lian_CG-Floor_Centroid-Guided_Diffusion_for_Large-Scale_Floorplan_Generation_CVPR_2026_paper.html) · [Code](https://github.com/franklhj/CG-Floor) · [Project](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)

Hongjin Lian, Jian Ma, Hongjie Chen, Jia Li, Ruizhen Hu, Yu-Kun Lai, Kun Li

把房间位置与形状解耦，通过语义质心热图和潜空间扩散处理大量房间及复杂形状。

质心与尺寸、复杂房间形状、门窗生成和三维转换分阶段评价。比较可固定房间数及结构条件，分别消融SASCH、码本和潜扩散，并记录连接、几何及局部编辑保持。

**比较设计。** 固定房间数和输入信息，对比位置形状耦合与解耦生成，再检查物理尺度和转换的敏感性。

## Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming

发表／卷期: 2026 · KIISE Transactions on Computing Practices

[Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)

Sung Woo Hwang, In Kyu Park, Namhyuk Ahn

七个顺序语言智能体将自然语言整理为空间要求，混合整数规划求解布局，并以最小不可行子集回溯调整冲突条件。

30个家庭情景覆盖2–4个房间、65–137平方米；摘要报告OC100%、RA1.000、Adj0.967和PC0.933，分别对应开放空间连通、房间可达、邻接和提示遵循。

**比较设计。** 固定任务书、求解时限和语言模型预算，交叉比较需求结构化、MIP求解与冲突回溯，记录首次可行解、逐项条件满足与修改次数。

## LLM-based framework for automated and customized floor plan design

[2025-12 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106512)

Zijin Qiu, Jiepeng Liu, Yantao Wu, Pengkun Liu, Hongtuo Qi, Haobo Liang, Yi Xia

用语法树组织自然语言，双 LLM 分别负责识别增广和矢量平面生成，建立 Tell2Floorplan 数据。

自动增广标签可能共享识别模型偏差；语言鲁棒性与几何正确性要分开评估。

**比较设计。** 分开识别和生成，对比人工核验与自动增广指令，分别测语言鲁棒性与几何正确性。

## FlexPlan: High-flexibility interactive floorplan design based on ArchiGraph

[2025-12 · 发表] · Graphical Models · [Paper](https://doi.org/10.1016/j.gmod.2025.101303)

Zhan Wang, Junhao Wang, Zongpu Li, Hao Su, Pei Lv, Mingliang Xu

以ArchiGraph组织先例匹配、房间确定和布局生成，结合RelationNet邻接预测、BoxNet房间框及对齐/形状处理实现交互编辑。

最高20倍速度为特定论文内比较，不能外推端到端设计效率；环境特征输入不等于独立物理性能验证。

**比较设计。** 对固定的中途修改分别统计各阶段和人工修复，测非目标房间保持及最终约束满足。

## Automated simulation modeling and sustainable performance evaluation for flat layout design

[2025-12 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106556)

Wenli Liu, Zhaoji Wu, Xingyu Tao, Helen H.L. Kwok, Jack C.P. Cheng

用Image2Sim把RPLAN图像转换为模拟模型，以GAXGBoost按整套户型误差学习房间层级性能，为生成设计提供反馈。

这是性能评价接口，不是新的平面生成器；窗、阳台、墙厚和转换失败处理会影响模拟标签，需先核验几何再比较代理精度。

**比较设计。** 先比较人工和自动转换，再训练代理；保留映射误差、转换失败及候选排序一致性。

## GreenPlanner: Practical Floorplan Layout Generation via an Energy-Aware and Function-Feasible Generative Framework

首稿: 2025-11-29 · CVPR 2026 Findings

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)

Pengyu Zeng, Yuqin Dai, Jun Yin, Jing Zhong, Ziyang Han, Chaoyang Shi, ZhanXiang Jin, Maowei Jiang, Yuxing Han, Shuai Lu

把功能与能耗评价器、筛选数据集及反馈生成连接起来，推进性能导向的生成。

功能评价器、能耗代理与生成候选分层评价。PDE的回归一致性、训练集筛选和生成阶段的Rationality及ΔEUI分别报告，可在相同候选预算下独立模拟入选与随机方案。

**比较设计。** 对齐开口处理和候选预算，报告能耗与功能的Pareto关系，并独立模拟入选和随机平面。

## Controllable and flexible residential floor plan layout design based on multi-agent deep reinforcement learning with layout prior size and similar experience abandon

[2025-11 · 发表] · Advanced Engineering Informatics · [Paper](https://doi.org/10.1016/j.aei.2025.103702)

Gan Luo, Xuhong Zhou, Liang Feng, Jiepeng Liu, Pengkun Liu, Yunzhu Liao, Wenchen Shan, Hongtuo Qi

用布局先验尺寸和相似经验舍弃策略增强多智能体强化学习的住宅布局控制。

要将多智能体增益与先验、训练数据和经验筛选分别消融；不能把它归入 LLM 多智能体。

**比较设计。** 在相同训练交互下分别消融智能体协作、尺寸先验与经验筛选，并测试未见任务书。

## FloorplanSBS: Synthesizing Vector Floorplans by Patch-Based Floorplan Segmentation

[2025-10-27 · 发表] · ACM Multimedia 2025 · [Paper](https://doi.org/10.1145/3746027.3754556) · [Project](https://wutomwu.github.io/publications/2025-FloorplanSBS/paper.pdf)

Wenming Wu, Tianlei Sheng, Gaofeng Zhang, Liping Zheng

把平面生成转为边界相关分块与语义标记，使分区结构和房间语义可分阶段学习。

需区分学习到的分块收益与后续标签模型收益；复杂非正交边界应单列。

**比较设计。** 比较标签模型时固定分区，再固定标签改变分块方式，报告联合几何和语义有效性。

## Unified residential floor plan generation with multimodal inputs

[2025-10 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106408)

Pengyu Zeng, Jun Yin, Miao Zhang, Jizhizi Li, Yachao Zhang, Shuai Lu

将多模态输入整合进统一住宅平面生成流程。

必须按条件组合拆分测试，防止单一主导模态掩盖输入忽略。

**比较设计。** 交叉控制模态可见性并设置受控冲突，测各模态响应和联合条件满足。

## Eliminating Rasterization: Direct Vector Floor Plan Generation With DiffPlanner

[2025-10 · 发表] · IEEE Transactions on Visualization and Computer Graphics · [Paper](https://doi.org/10.1109/TVCG.2025.3559682) · [Code](https://github.com/shidong-wang/DiffPlanner)

Shidong Wang, Renato Pajarola

在矢量空间分阶段生成房间、邻接与分区，并通过训练期对齐机制增强可控性。

直接矢量不等于无后处理；作者实现仍有 post_processing.py，论文比较包含处理前后变体。

**比较设计。** 使用相同样本比较处理前后输出，记录拓扑、尺寸、修复改动和完整生成时间。

## Contrastive Diffusion Guidance for Spatial Inverse Problems

首稿: 2025-09-30 · 发表／卷期: 2026 · ICLR 2026 主会

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/895c0e207b1935768bf0187a48947fa5-Abstract-Conference.html) · [Code](https://github.com/coguide/coguide) · [Project](https://coguide.github.io/)

Sattwik Basu, Chaitanya Amballa, Zhongweiyang Xu, Jorge Vančo Sampedro, Srihari Nelakuditi, Romit Roy Choudhury

从行走轨迹反推室内平面，以对比学习的轨迹—布局嵌入构造平滑代理似然，引导扩散后验采样。

行走轨迹构成观测，平面恢复按轨迹覆盖与后验多样性评价。可固定前向过程和观测量，分别检查轨迹一致、未观测区域不确定性及样本几何，并比较代理似然的作用。

**比较设计。** 对齐观测覆盖，分别报告轨迹一致和后验变化，并检查采样布局的几何。

## Generating accessible multi-occupancy floor plans with fine-grained control using a diffusion model

[2025-09 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106332)

Haolan Zhang, Ruichuan Zhang

以 Transformer 扩散和房间/全局两级条件控制复杂多户布局，并接入无障碍检查修正。

无障碍取决于明确的检查规则和输出几何，不能只由高 FID/MIoU 判定。

**比较设计。** 固定规则和阈值，比较修正前后无障碍通过、门宽、路径、几何有效性及额外修复成本。

## AI-based generation and optimization of energy-efficient residential layouts controlled by contour and room number

[2025-08-26 · 发表] · Building Simulation · [Paper](https://doi.org/10.1007/s12273-025-1337-4)

Pengyu Zeng, Jun Yin, Yujian Huang, Jing Zhong, Shuai Lu

将房间块用作遗传搜索染色体，由扩散生成器与71,125个RPLAN模拟平面训练的预测器反馈迭代优化；摘要报告相同条件下比最佳基线节能17.5%。

17.5%属于完整迭代流程的论文内比较；摘要中的预测accuracy不能据此确认为分类准确率或R²，气候、工况与独立复核需查正文。

**比较设计。** 在相同物理条件下比较搜索和一步生成，把标签构建、训练、在线搜索及独立模拟分开计量。

## Prompts to layouts: Hybrid graph neural network and agent-based model for generative architectural design

[2025-08 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106253)

Yangpeng Xin, Ying Zhou, Yuanyuan Liu

将需求输入交给GraphSAGE生成空间关系，再由规则智能体组织房间，降低布局训练对大量样本的依赖。

摘要报告150个建筑样本；数据效率需要连同规则设计、参数设置和适用建筑类型一起评价。

**比较设计。** 固定样本、规则数量和人工投入，测试新建筑类型及最终有效布局产出。

## FloorplanQA: A Benchmark for Spatial Reasoning in LLMs using Structured Representations

首稿: 2025-07-10 · ICML 2026 主会

[Paper](https://proceedings.mlr.press/v306/rodionov26a.html) · [Code](https://github.com/OldDeLorean/FloorplanQA)

Fedor Rodionov, Abdelrahman Eldesokey, Michael Birsak, John Femiani, Bernard Ghanem, Peter Wonka

以 JSON/XML 布局诊断距离、可见性、放置和路径推理，为生成器提供能力层评测。

JSON/XML布局用于诊断距离、可见性、路径和放置推理。可固定布局与查询，比较自由代码及经过验证的几何工具，分别记录执行、数值、物理约束和调用成本。

**比较设计。** 使用相同布局比较自由Python与经过验证的几何或求解接口，分别测执行、数值、规划正确率及成本。

## FloorPlan-DeepSeek (FPDS): A multimodal approach to floorplan generation using vector-based next room prediction

首稿: 2025-06-12 · eCAADe 2025

[Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)

Jun Yin, Pengyu Zeng, Jing Zhong, Peilin Li, Han Zheng, Tiancheng Zeng, Miao Zhang, Jingxuan Li, Shuai Lu

将 next token prediction 改写为逐房间向量预测，用自回归生成贴合渐进设计过程。

eCAADe研究以逐房间向量预测连接渐进设计。可固定中途条件和已生成房间，分别报告后续生成、房间保持、图像指标与几何检查。

**比较设计。** 在生成中途加入条件，测后续房间成功、已生成房间保持、修复及交互时间。

## Generative AI in architectural design: Application, data, and evaluation methods

[2025-06 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2025.106174) · [Project](https://yonsei.elsevierpure.com/en/publications/generative-ai-in-architectural-design-application-data-and-evalua/)

Suhyung Jang, Hyunsung Roh, Ghang Lee

按模型、设计阶段/任务、输入输出数据和评价方式组织2014–2024年161篇期刊研究，连接建筑生成方法与评价选择。

覆盖建筑设计整体；其分布统计需按原综述口径解释，不能直接当作2026年平面生成的统计。

**比较设计。** 先把原始研究映射到任务、统计单位和评价阶段，再比较生成、语义转换和专业校验。

## A review of artificial intelligence methodologies in computational automated generation of high performance floorplans

[2025-04-16 · 发表] · npj Clean Energy · [Paper](https://doi.org/10.1038/s44406-025-00002-8)

Ahmed Meselhy, Amal Almalkawi

围绕生成、性能评价和优化组织高性能平面的研究链条。

适合搭建性能导向问题框架，2026 具体方法仍需追踪原论文。

**比较设计。** 沿生成、转换、评价三阶段归纳原始研究的输入、成本、物理校验及结果适用对象。

## FloorPlan-LLaMa: Aligning Architects’ Feedback and Domain Knowledge in Architectural Floor Plan Generation

[2025 · 书目年] · ACL 2025 主会 · [Paper](https://aclanthology.org/2025.acl-long.331/)

Jun Yin, Pengyu Zeng, Haoyuan Sun, Yuqin Dai, Han Zheng, Miao Zhang, Yachao Zhang, Shuai Lu

通过 ArchiMetricsNet 与 FloorPlan-MPS 将建筑师偏好用于生成模型 RLHF。

表 2–5 显示 RLHF 后图像相似度与专业合理性呈不同变化；ARS 是奖励模型评分，独立人工评价需另看第 6 节。

**比较设计。** 同一候选分别用几何规则、偏好模型和独立建筑师评分，并保留评价者及地区分组。

## CARD: Cross-modal Agent Framework for Generative and Editable Residential Design

[2025 · 书目年] · EMNLP 2025 主会 · [Paper](https://aclanthology.org/2025.emnlp-main.473/)

Pengyu Zeng, Jun Yin, Miao Zhang, Yuqin Dai, Jizhizi Li, ZhanXiang Jin, Shuai Lu

用专门化跨模态智能体、点表示与知识库连接生成、检查和编辑。

表 1/2/3 分别对应非文本、模板文本、自由文本，不能混排；语义相似度阈值不能替代确定性规范检查。

**比较设计。** 对齐可见信息和总迭代时间，分别在各输入类型下测几何有效性与需求满足。

## Generative design for complex floorplans in high-rise residential buildings: A Monte Carlo tree search-based self-organizing multi-agent system (MCTS-MAS) solution

[2024-12-15 · 发表] · Expert Systems with Applications · [Paper](https://doi.org/10.1016/j.eswa.2024.125167) · [Project](https://hub.hku.hk/handle/10722/382577)

Peiyang Su, Xiao Lin, Weisheng Lu, Feng Xiong, Ziyu Peng, Yang Lu

以自组织多智能体和蒙特卡洛树搜索处理房间数、面积、邻接及外边界约束；流程包括约束预处理与感知、规划、行动。

以高层住宅复杂平面为研究对象；扩展至办公或医院是作者提出的应用方向，尚需独立案例验证。

**比较设计。** 按房间数、边界凹度和邻接密度分层，在相同搜索预算下测联合有效、首次可行时间及多样性。

## WAFFLE: Multimodal Floorplan Understanding in the Wild

首稿: 2024-12-01 · 发表／卷期: 2025-02 · WACV 2025

[Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ganon_WAFFLE_Multimodal_Floorplan_Understanding_in_the_Wild_WACV_2025_paper.html) · [Code](https://github.com/TAU-VAILab/WAFFLE) · [Project](https://tau-vailab.github.io/WAFFLE/) · [Data](https://github.com/TAU-VAILab/WAFFLE#dataset)

Keren Ganon, Morris Alper, Rachel Mikulinsky, Hadar Averbuch-Elor

从Wikimedia Commons整理18,556张跨类型平面及文本元数据，支持语义理解、分割及类型/边界条件下的平面图像生成。

跨建筑类型的图像和自动整理文本分别记录来源。可按建筑身份及地区留出，联合检查理解、分割、图像生成、文字一致和几何拓扑；原图权利及数据版本分别管理。

**比较设计。** 按建筑身份和地区留出，在风格迁移下测类型文字一致、几何有效与拓扑。

## Cons2Plan: Vector Floorplan Generation from Various Conditions via a Learning Framework based on Conditional Diffusion Models

[2024-10-28 · 发表] · ACM Multimedia 2024 · [Paper](https://doi.org/10.1145/3664647.3680681)

Shibo Hong, Xuhong Zhang, Tianyu Du, Sheng Cheng, Xun Wang, Jianwei Yin

通过条件嵌入和条件扩散处理图、边界及其组合，分别建模节点与边。

其多条件框架仍包含专用子网络；不能与统一序列模型仅按一个 FID 比较架构优劣。

**比较设计。** 比较专用条件模块与统一序列表示时，对齐可见属性、参数和推理预算，并分解节点与边的错误。

## Floor plan generation: The interplay among data, machine, and designer

[2024-10-09 · 上线] · 发表 2025-06 · International Journal of Architectural Computing · [Paper](https://doi.org/10.1177/14780771241290649)

Fatemeh Mostafavi, Casper van Engelenburg, Seyran Khademi, Georg Vrachliotis

在 MSD 上结合定量和设计师定性评价，检验复杂平面的建筑品质。

2024 年先行在线、2025 年卷期；主观品质评价与自动相似度不能互相替代。

**比较设计。** 对同一候选使用自动指标和独立设计师评价，按规模、拓扑与功能缺陷分析分歧。

## FloorDiffusion: Diffusion model-based conditional floorplan image generation method using parameter-efficient fine-tuning and image inpainting

[2024-10 · 发表] · Journal of Building Engineering · [Paper](https://doi.org/10.1016/j.jobe.2024.110320) · [Code](https://github.com/JongHwa-Shim/FloorDiffusion) · [Data](https://github.com/JongHwa-Shim/FloorDiffusion/blob/master/datasets.zip)

Jonghwa Shim, Jaeuk Moon, Hyeonwoo Kim, Eenjun Hwang

以参数高效微调适配预训练扩散模型，再用图像修补完成轮廓/局部空间条件下的平面图，兼顾条件控制和多样输出。

图像质量、矢量可解析性、精确尺寸和房间连通分别评价。

**比较设计。** 固定随机种子和训练预算比较适配方式，独立提取几何，并把解析失败纳入评价分母。

## GSDiff: Synthesizing Vector Floorplans via Geometry-enhanced Structural Graph Generation

[2024-08-29 · 首稿] · 发表 2025-04-11 · AAAI 2025 · [Paper](https://doi.org/10.1609/aaai.v39i16.33904) · [Code](https://github.com/SizheHu/GSDiff)

Sizhe Hu, Wenming Wu, Yuntao Wang, Benzhu Xu, Liping Zheng

先扩散生成墙交点，再用 Transformer 预测墙段，以对齐损失与随机插值自监督增强结构几何。

不同条件采用交集测试子集；作者仓库注明拓扑 757 个、边界 378 个样本，各重复 5 次。

**比较设计。** 使用相同条件交集子集和重复次数，分别报告交点、边连接、最终几何及多次运行的变化。

## MSD: A Benchmark Dataset for Floor Plan Generation of Building Complexes

[2024-07-14 · 首稿] · 发表 2024-11-05 · ECCV 2024 · [Paper](https://doi.org/10.1007/978-3-031-73636-0_4) · [Code](https://github.com/caspervanengelenburg/msd) · [Project](https://caspervanengelenburg.github.io/msd-eccv24-page/) · [Data](https://www.kaggle.com/datasets/caspervanengelenburg/modified-swiss-dwellings)

Casper van Engelenburg, Fatemeh Mostafavi, Emanuel Kuhn, Yuntae Jeon, Michael Franzen, Matthias Standfest, Jan van Gemert, Seyran Khademi

把生成评测推进到建筑综合体与整层复杂布局，补充小户型基准。

场景规模和房间数不同，不能把跨数据集 FID 当成统一排行榜。

**比较设计。** 按房间数和整层复杂度分层，统一访问图语义，并单列非轴对齐条件。

## Quality assessment of residential layout designs generated by relational Generative Adversarial Networks (GANs)

[2024-02 · 发表] · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2023.105243) · [Project](https://bilab.engineering.nyu.edu/projects/ai-arch)

Keundeok Park, Semiha Ergan, Chen Feng

比较真实与House-GAN++生成住宅平面的共享/私密空间面积、可见性和连接，检验模型是否学到隐含建筑规则。

所选经验规则及规范项不能代表全部建筑品质；特定模型与RPLAN的发现需要在不同地区、类型和生成器上重新检验。

**比较设计。** 固定邻接和面积，改变门与视线组织，比较私密性评价、可达性及地区使用习惯。

## MaskPLAN: Masked Generative Layout Planning from Partial Input

 · CVPR 2024 主会

[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)

Hang Zhang, Anton Savov, Benjamin Dillenburger

图结构动态掩码自编码器在部分房间属性和邻接条件下补全布局。

部分属性与邻接条件共同定义可见输入。可固定掩码、属性种类和房间数，按缺失程度报告重构几何、已知输入保持及关系满足，分别记录补全和自由生成。

**比较设计。** 采用相同遮挡和可见属性，按缺失程度报告重构几何、输入保持与关系满足。

## HouseDiffusion: Vector Floorplan Generation via a Diffusion Model With Discrete and Continuous Denoising

[2023 · 书目年] · CVPR 2023 主会 · [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) · [Code](https://github.com/aminshabani/house_diffusion)

Mohammad Amin Shabani, Sepidehsadat Hosseini, Yasutaka Furukawa

对房间和门的角点进行连续与离散联合去噪，直接生成图条件矢量平面。

控制图与角点数的设定影响任务难度，不能与自由生成直接比较。

**比较设计。** 对齐关系图和角点数量条件后，比较平行、共角、门连接和几何有效性。

## WallPlan: Synthesizing Floorplans by Learning to Generate Wall Graphs

[2022-07-22 · 发表] · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3528223.3530135) · [Code](https://github.com/cgjiahui/WallPlan) · [Project](https://wutomwu.github.io/publications/2022-WallPlan/paper.pdf)

Jiahui Sun, Wenming Wu, Ligang Liu, Wenjie Min, Gaofeng Zhang, Liping Zheng

以带房间语义的墙图为原生表示，联合图遍历式生成和语义预测。

约束通过输入编码和训练学习满足，论文第7节明确缺少硬约束必满足的理论保证；同一输入下的多样采样仍受限制。

**比较设计。** 分别记录修复前后条件满足、墙连续、房间语义与采样多样性。

## Generative Layout Modeling using Constraint Graphs

[2021-10 · 发表] · ICCV 2021 主会 · [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Para_Generative_Layout_Modeling_Using_Constraint_Graphs_ICCV_2021_paper.html)

Wamiq Para, Paul Guerrero, Tom Kelly, Leonidas Guibas, Peter Wonka

先自回归生成元素和约束图，再通过线性规划求几何，早期明确分离约束生成与空间求解。

生成的约束本身可能无解；优化器不为任意生成约束集合保证可行性。

**比较设计。** 在相同条件下比较求解器接受率和被拒图类型，再报告可行解时间与几何目标。

## Graph2Plan: Learning Floorplan Generation from Layout Graphs

[2020-04-27 · 首稿] · 发表 2020-08-12 · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3386569.3392391) · [Code](https://github.com/HanHan55/Graph2plan) · [Data](https://github.com/HanHan55/Graph2plan)

Ruizhen Hu, Zeyu Huang, Yuhan Tang, Oliver Van Kaick, Hao Zhang, Hui Huang

把布局图与建筑边界联合输入网络，支持检索和人在环的稀疏条件。

图、边界与最终几何之间存在表示转换和修正环节。

**比较设计。** 固定检索图和边界，逐次表示转换后检查邻接、尺寸和保护房间。

## Data-driven interior plan generation for residential buildings

[2019-11-08 · 发表] · ACM Transactions on Graphics · [Paper](https://doi.org/10.1145/3355089.3356556) · [Project](https://wutomwu.github.io/publications/2019-DeepLayout/paper.pdf) · [Data](https://docs.google.com/forms/d/e/1FAIpQLSfwteilXzURRKDI5QopWCyOGkeb_CFFbRwtQ0SOPhEg0KGSfw/viewform)

Wenming Wu, Xiao-Ming Fu, Rui Tang, Yuhan Wang, Yu-Hao Qi, Ligang Liu

构建 RPLAN，以先房间后墙体的学习流程推动住宅平面从规则系统转向数据驱动。

住宅分布有地域偏好，光栅到矢量修正仍依赖规则。

**比较设计。** 按建筑来源划分，使用相同修正流程比较学习阶段，测房间位置、墙几何及迁移。
