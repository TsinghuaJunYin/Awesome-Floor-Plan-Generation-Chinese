# Research Insights

## 1. 空间表示：房间关系要传到门、墙和通路

- **从关系图到可用平面。** [Graph2Plan](https://doi.org/10.1145/3386569.3392391)把房间图与建筑边界联合建模，[HouseDiffusion](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html)联合生成房间与门的角点，[HomeWorld](https://doi.org/10.1007/978-3-032-37335-9_3)则将空间划分和门窗附件分开生成。比较这些表示，关键是房间邻接能否落实为门连接、净空和整屋可达性；局部编辑后仍需复查全局通路。
- **连通与平面嵌入各有代价。** [Graph Beta Diffusion](https://www.researchgate.net/publication/409416620_Single-Stage_Graph-Based_Floorplan_Generation)的5M参数模型断连率为9.5%，同表GSDiff为18.2%；交叉边样本率却为36.6%与2.3%。在1000步采样下，两者耗时13.25与12.65秒/样本。应同时报告连通、交叉、房间围合及修复后结果，保留采样和修复成本。
- **约束需要跨表示保持。** [C²Plan](https://ieeexplore.ieee.org/document/11582704/)在去噪中投影边界与面积约束；矢量布局转Revit、连续场转图纸时，还要追踪面积、开口和通行的变化。生成输出、转换结果和修复结果应成对保存。

## 2. 规则与求解：把违反条件变成具体修改

- **分清学习、求解与反馈的职责。** [Neural-Guided Layout](https://doi.org/10.1016/j.autcon.2023.104962)用网络预测拓扑和几何，再通过优化完成正交绘图；[Floor-Plan-RLVR](https://aclanthology.org/2026.findings-acl.1326/)将连通、尺寸和面积写入可验证奖励；[LayoutGen](https://link.springer.com/article/10.1007/s44163-026-02481-9)检索先例与规则，再用确定性检查修订SVG。共同的比较对象是各项满足率、全部约束同时满足率和首次可行时间。
- **冲突反馈应指出改什么。** [七智能体与MIP](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)通过最小不可行子集回溯需求，[ComplyScan](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)返回元素级规则反馈。每次修改保留触发条款、受影响空间和原要求保持率，才能比较求解器、代理与人工修改的实际作用。

## 3. 偏好与评价器：评分提高要说明提高了什么

- **专业功能与图像分布可能向不同方向变化。** [FloorPlan-LLaMa](https://aclanthology.org/2025.acl-long.331/)的类别条件实验中，RLHF后FID由15.92变为16.72，功能评分由6.27升至7.18。几何检查、奖励分数和建筑师盲评应在同一候选集上分别报告。
- **筛选信号受标签来源影响。** [视觉隐私生成](https://doi.org/10.1080/13467581.2026.2686914)用AHP权重与入口视域筛选训练样本；[体育馆评价器](https://doi.org/10.1007/s44223-026-00114-w)以建成先例和存在功能缺陷的生成图构造类别。独立项目测试和来源均衡的缺陷样本，有助于分清性能学习与来源识别。
- **可行性与偏好排序分开处理。** [VALGEN](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)将七项几何性能映射到利益相关方权重。[走廊型公寓研究](https://doi.org/10.1108/ECAM-06-2026-1251)的1400平方米案例中，户型组合目标改变带来A2与A3的优选切换。先保留可行候选，再扫描权重，才能解释选案变化来自设计改进还是目标调整。

## 4. 数据与条件：输入信息量和训练量要分别比较

- **输入信息量的收益随指标变化。** [TextPLAN](https://doi.org/10.1016/j.autcon.2026.107037)的结构化提示实验中，60%输入的FID为5.39，100%为5.84；协议固定北向，512像素对应20米。应同时看条件兑现率、位置精度和图像分布，并记录训练时的掩码分布。
- **中间图本身携带监督。** [形状语法基准](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)在固定pix2pix和划分下比较五档训练量，约1000对后出现SSIM平台。墙门窗中间图提前给出了开口与分隔；两阶段比较应分别使用真值和预测中间图，并报告功能评价与级联错误。
- **多样性取决于等价关系。** [平面形状聚类研究](https://doi.org/10.1016/j.autcon.2017.03.017)在72个EPSAP平面上比较四种描述，并保留旋转和镜像差别。固定北向与允许对齐会得到不同分组，拓扑多样性、外轮廓变化和朝向性能应分别统计。

## 5. 性能驱动：把布局变化追踪到结构、行为与模拟

- **先检查转换，再解释物理收益。** [AURA](https://doi.org/10.1016/j.buildenv.2026.115387)在三个公寓案例中，经svg2plan修复几何、plan2eplus生成含Airflow Network的EnergyPlus模型。布局、热区和开口映射应逐层核对，天气、材料与时程保持一致。
- **不同专业接口需要不同输出。** [RC-GNN](https://doi.org/10.1016/j.autcon.2026.107189)从房间邻接生成初步剪力墙，办公ABM引入人员行为；[模块化多性能流程](https://doi.org/10.1016/j.enbuild.2026.117818)还联合布局、窗尺寸和围护材料。应区分布局单独变化与联合调参的收益，保留结构响应、交通行为和各物理目标的独立结果。

## 6. 任务与编辑：用共同需求和允许改动范围验收

- **统一任务书，检查具体缺陷。** [HouseBench](https://arxiv.org/abs/2612.01873)把300个住宅组织为隐藏参考平面的任务书，结合几何拓扑检查与缺陷级评审，覆盖需求、房间、功能组织、交通和采光通风。缺陷位置与建筑师复核应保留下来，便于形成局部编辑指令。
- **改造自由度决定比较难度。** [教育楼PPO重排](https://doi.org/10.1093/jcde/qwag024)在25个既有房间中重新分配功能；允许移动边界或局部拆改的任务具有更大的设计空间。比较时明确允许的动作，并分别报告房间中心距离、门路径距离、人员总行程和实际修改量。
