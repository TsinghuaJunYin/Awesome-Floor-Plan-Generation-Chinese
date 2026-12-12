# 从平面生成到可验证建筑设计

[关键实验与证据](evidence.md)列出偏好对齐、跨模态迭代、性能反馈、渐进生成、工具推理与人体工学引导的实验条件、表格和数值。以下方法脉络与研究假设应结合该页阅读。

## 方法演化：每一步解决了什么

| 阶段 | 代表工作 | 关键变化 | 尚未解决的问题 |
| --- | --- | --- | --- |
| 2006–2018：显式约束与编辑 | [OCP，2012](https://doi.org/10.1016/j.aei.2012.01.002)、[图形条件，2016](https://doi.org/10.1016/j.autcon.2016.09.009)、[GADG，2018](https://doi.org/10.1016/j.autcon.2018.07.017) | 关系求解、图形偏好与先例图变换形成多条可控生成路线 | 正交/不规则几何、拓扑存在性与尺寸可行性应分别比较 |
| 2010–2014：概率与性能生成 | [Computer-Generated Residential Building Layouts](https://doi.org/10.1145/1882261.1866203)、[生成与热评估](https://doi.org/10.1016/j.enbuild.2014.06.016) | 功能程序、随机优化和物理评价已形成早期设计闭环 | 新模型需与显式求解和物理计算基线比较，不能把闭环本身当成全新概念 |
| 数据驱动布局 | [RPLAN，2019](https://doi.org/10.1145/3355089.3356556) | 大规模住宅平面使学习布局分布成为可行路线 | 数据中的居住习惯与设计缺陷也可能被学习 |
| 拓扑条件与交互 | [Graph2Plan，2020](https://doi.org/10.1145/3386569.3392391)、[House-GAN，2020](https://doi.org/10.1007/978-3-030-58452-8_10) | 把房间关系和用户条件显式交给模型 | 相邻关系不等于门可通行，也不保证几何能实现 |
| 原生矢量与墙图 | [WallPlan，2022](https://doi.org/10.1145/3528223.3530135)、[HouseDiffusion，2023](https://openaccess.thecvf.com/content/CVPR2023/html/Shabani_HouseDiffusion_Vector_Floorplan_Generation_via_a_Diffusion_Model_With_Discrete_CVPR_2023_paper.html) | 生成对象从像素转向墙图和角点，几何关系更易计算 | 拓扑、尺寸和边界之间仍可能冲突 |
| 语言、部分条件与偏好 | [Tell2Design，2023](https://aclanthology.org/2023.acl-long.820/)、[MaskPLAN，2024](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_MaskPLAN_Masked_Generative_Layout_Planning_from_Partial_Input_CVPR_2024_paper.html)、[FloorPlan-LLaMa，2025](https://aclanthology.org/2025.acl-long.331/) | 设计输入逐渐贴近语言需求、未完成草图和建筑师评价 | 主观偏好与客观合法性的责任边界仍需明确 |
| 统一任务与多尺度 | [FMLM，2026](https://arxiv.org/abs/2604.04859)、[CG-Floor，2026](https://cic.tju.edu.cn/faculty/likun/projects/CG-Floor/index.html)、[FreeLayout，2026](https://doi.org/10.1016/j.aei.2026.105110) | 表示统一、复杂房间数量与整层层级进入核心问题 | 单模型多任务仍需证明跨类型、跨地区和高复杂度泛化 |
| 可验证与性能导向 | [GreenPlanner，2026 Findings](https://openaccess.thecvf.com/content/CVPR2026F/html/Zeng_GreenPlanner_Practical_Floorplan_Layout_Generation_via_an_Energy-Aware_and_Function-Feasible_CVPRF_2026_paper.html)、[RLVR，2026 Findings](https://aclanthology.org/2026.findings-acl.1326/)、[FloorSight，预印本](https://arxiv.org/abs/2611.38814) | 把评价与约束检查接入生成、奖励或认证 | 保证通常局限于特定表示和已定义约束，不能自动传递到真实建筑 |

## 关键证据及其适用边界

**渐进交互有清晰的前序。** [iPLAN，CVPR 2022](https://openaccess.thecvf.com/content/CVPR2022/html/He_iPLAN_Interactive_and_Procedural_Layout_Planning_CVPR_2022_paper.html)已经研究阶段式人在环布局；[FloorPlan-DeepSeek，eCAADe 2025](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_128.pdf)则以逐房间向量预测连接语言模型。可比较的增量是条件表达、修改保持率和交互成本，而不能仅用“可以交互”概括突破。

**统一语法解决任务接口，不包办自然语言理解。** FMLM 把边界、房间和门统一编码为标记序列，但论文仍将接入自然语言 LLM 和多层设计列为未来工作。因此，不能仅因模型使用 Transformer，就把它描述为通用建筑语言智能体。[论文方法与局限](https://arxiv.org/html/2604.04859)

**可验证奖励可以改善明确目标，但目标集合仍不完整。** Floor-plan RLVR 明确指出，其奖励没有完整覆盖疏散、无障碍、采光、结构和地方建筑规范。评价应同时保留原始候选合格率、多次采样预算与最终筛选结果；只展示成功样本会隐藏推理成本。[正文及 Limitations](https://arxiv.org/html/2605.14117)

**图上的保证会在几何落地时流失。** FloorSight 只生成房间图，其精确状态适用于定义内的单调要求；面积、窗与地块边界不在保证范围。论文还观察到，后续布局生成会丢失部分已认证需求。这里的突破是可行状态和认证的组合，不能概括为完整平面已经得到形式化保证。[方法与第 8 节](https://arxiv.org/html/2611.38814)

**更接近居住合理性的评测仍有地域边界。** HouseBench 用隐藏参考的任务书和缺陷级评价补充参考相似度。它覆盖二维单层住宅，以中国居住习惯为主，明确未评价能耗。因此，相关排行榜适合检查平面合理性，不能直接作为低碳、跨地区或可施工能力的证据。[评测与 Limitations](https://arxiv.org/html/2612.01873)

## 可检验的研究洞见

以下研究问题沿表示转换、反馈分工、代理优化、跨地区迁移和先例适应组织具体对照。

### 1. 检查约束在哪一步失效，比增加一个生成模块更有解释力

将同一需求依次追踪为「自然语言 → 房间图 → 门与墙 → 矢量几何」。每一步用独立检查器测量保留率，并把上一阶段已通过、下一阶段失败的需求列为失败类型。比较只在最终输出检查、在图阶段检查、以及每次表示转换后检查三种方案，保持相同采样预算。

[FMLM的统一表示](https://arxiv.org/html/2604.04859)与[FloorSight的图到几何实验](https://arxiv.org/html/2611.38814)共同提供阶段检查接口。逐阶段失败分布可帮助确定生成器、几何求解器和转换模块各自需要改进的环节。

### 2. 硬约束、专业偏好与物理性能宜使用不同反馈

可将边界越界、重叠和门连接交给确定性检查；把空间体验和偏好交给建筑师或校准后的偏好模型；把能耗与采光交给有明确工况的物理评价。比较三类反馈混成一个分数和分层处理的结果，报告约束合格率、偏好胜率及性能 Pareto 前沿。

这一假设连接 FloorPlan-LLaMa 的偏好对齐、RLVR 的显式约束与 GreenPlanner 的性能反馈。真正的增量应体现为同样预算下减少不可用方案，并保留可用方案的多样性。

### 3. 优化后的低能耗，需要比随机样本更严格的代理误差检验

固定气候、围护结构和使用时程，将候选分为随机生成、代理优化、以及加入独立模拟复核三组。比较代理排序与 EnergyPlus 等物理模拟排序的一致性、最佳候选的真实节能幅度，以及不同气候下的误差。

GreenPlanner 与 Residential-ECG 提供生成和性能连接的研究入口；这里进一步提出的是检验优化过程是否偏向代理模型的弱点。不能仅用训练分布上的平均预测误差替代这项检验。

### 4. 跨地区数据应按建筑和来源划分

使用相同模型，在 RPLAN、Swiss Dwellings、MagicPlan 等来源间进行迁移，并按整栋建筑或来源分组去重。分别测几何合格率、通行拓扑、功能组织和审美偏好，避免把某地区习惯当成全球唯一标准。[2026 域迁移研究](https://arxiv.org/abs/2607.06483)和 HouseBench 的地域局限共同说明了这项评测的必要性。

### 5. 先例检索应该作为强基线

[Spatial Precedent，2026 预印本](https://arxiv.org/abs/2612.00528)使检索、变形和可追溯先例成为替代路线。对比时应加入检索适配与人工修正时间，检查新生成模型是否在拓扑复杂度、局部修改成本和域外需求上提供了额外价值，而非只在图片分布指标上胜出。

## 进展汇报与专题阅读

[六项进展判断](research-brief.md)将方法前序、实验分歧与下一步研究问题组织成可直接阅读的简报。

| 阅读方向 | 证据与分析 |
| --- | --- |
| 性能设计 | [迭代搜索、低能耗数据与独立模拟](performance-evidence.md) |
| 设计交互 | [编辑成本、形状范围与符号到图片的条件保持](interaction-and-shape.md) |
| 部分输入 | 补全任务、版本与真实草图的评价边界 |
| 显式约束与改造 | [前序求解、模块表示与空间—结构协调](constraints-and-reuse.md) |


## 2026：隐私标签与表示转换

- [2026-04-06 · 公开时间] **[A hybrid GAN–GAT workflow to automate floor plan generation and improve early-stage building design processes](https://doi.org/10.1080/17452007.2026.2651208)** · Architectural Engineering and Design Management · [Paper](https://doi.org/10.1080/17452007.2026.2651208)

- [2026-05 · 公开时间] **[C²Plan: Vector Floorplan Generation via Conditional Constrained Diffusion Model](https://ieeexplore.ieee.org/document/11582704/)** · CSCWD 2026 · [Paper](https://ieeexplore.ieee.org/document/11582704/)

- [2026-07-11 · 公开时间] **[A visual privacy-aware plan layout generation framework](https://doi.org/10.1080/13467581.2026.2686914)** · Journal of Asian Architecture and Building Engineering · [Paper](https://doi.org/10.1080/13467581.2026.2686914) · [Data](https://data.mendeley.com/datasets/3rsr9jj8wv/1)

- [2026-09-08 · 公开时间] **[Gradient-based representation for open-plan residential layout generation with architectural evaluation](https://doi.org/10.1016/j.foar.2026.07.013)** · Frontiers of Architectural Research · [Paper](https://doi.org/10.1016/j.foar.2026.07.013)


## 2026：需求求解、拓扑与选择

- [2026 · 发表／卷期] **[Automatic Residential Floorplan Generation Combining LLM Multi-Agent Pipeline and Mixed-Integer Programming](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)** · KIISE Transactions on Computing Practices · [Paper](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003381130)
- [2026-06-04 · 首稿] · 发表 2026-09-13 **[HomeWorld: A Unified Floorplan-to-Furnished Framework for Generating Controllable, Densely Interactive Whole-Home Scenes](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3)** · ECCV 2026 · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37335-9_3) · [Code](https://github.com/Kairos-HomeWorld/HomeWorld) · [Project](https://kairos-homeworld.github.io/) · [Data](https://huggingface.co/datasets/Kairos-HomeWorld/HomeWorld-Data)
- [2026-08-07 · 首次上线] **[A Multiagent Large Language Model–Based System for Early-Stage Building Layout Planning](https://doi.org/10.1061/JCCEE5.CPENG-7723)** · Journal of Computing in Civil Engineering · [Paper](https://doi.org/10.1061/JCCEE5.CPENG-7723)
- [2026-10-01 · 发表／卷期] **[Cascaded generative design framework for modular prefabricated buildings involving multi-performance response](https://doi.org/10.1016/j.enbuild.2026.117818)** · Energy and Buildings · [Paper](https://doi.org/10.1016/j.enbuild.2026.117818)
- [2026-10-16 · 首次上线] **[Optimizing corridor-type apartment floor layouts under regulatory constraints: a hybrid GA–SA–PSO and SWARA–CoCoSo approach](https://doi.org/10.1108/ECAM-06-2026-1251)** · Engineering, Construction and Architectural Management · [Paper](https://doi.org/10.1108/ECAM-06-2026-1251)
- [2026-12 · 发表／卷期] **[Multi-stage diffusion models for accessible multi-occupancy layout generation and human-in-the-loop refinement](https://doi.org/10.1016/j.compind.2026.104527)** · Computers in Industry · [Paper](https://doi.org/10.1016/j.compind.2026.104527)


## 2026：搜索、改造与评价

- [2026-02 · 发表／卷期] **[Automated generation of housing layouts using graph-rules](https://doi.org/10.1016/j.cag.2025.104506)** · Computers & Graphics · [Paper](https://doi.org/10.1016/j.cag.2025.104506)
- [2026-03-12 · 首次上线] **[Intelligence assessment for diffusion-based generation of gymnasium field-level plans using deep learning](https://doi.org/10.1007/s44223-026-00114-w)** · Architectural Intelligence · [Paper](https://doi.org/10.1007/s44223-026-00114-w)
- [2026-03-12 · 首次上线] **[The application of a deep reinforcement learning method in performance-based building renovation](https://doi.org/10.1093/jcde/qwag024)** · Journal of Computational Design and Engineering · [Paper](https://doi.org/10.1093/jcde/qwag024)
- [2026-04-26 · 会期] **[Climate-Aware Adaptive Regeneration of Ageing Housing Stock: An Agent-Based Framework for Residential Layout Design and Optimisation](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/404030040_Climate-Aware_Adaptive_Regeneration_of_Ageing_Housing_Stock_An_Agent-based_Framework_for_Residential_Layout_Design_and_Optimisation)
- [2026-06-05 · 首次上线] **[Text-conditioned irregular floorplan generation via composable inpainting diffusion](https://doi.org/10.1016/j.autcon.2026.107037)** · Automation in Construction · [Paper](https://doi.org/10.1016/j.autcon.2026.107037) · [Code](https://github.com/HangZhangZ/TextPLAN)
- [2026-09-07 · 会期] **[Enhancing generative graph-based optimisation: evaluating the impact of simulated annealing on genetic algorithm efficiency](https://orca.cardiff.ac.uk/id/eprint/187075/)** · eCAADe 2026 · [Paper](https://orca.cardiff.ac.uk/id/eprint/187075/)


## 2026：规则反馈、语法基准与联合墙图

- [2026-01-22 · 首次上线] **[A Cross-Modal AI Approach to Spatial Layout Generation: Fusing Graph, Text, and Boundary](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2)** · AI for Architecture · CDAC 2024 proceedings (2026) · [Paper](https://link.springer.com/chapter/10.1007/978-981-95-0974-4_2) · [PDF](https://link.springer.com/content/pdf/10.1007/978-981-95-0974-4_2.pdf?pdf=inline+link)

RoomAgent把功能气泡图、建筑边界和语言请求转成房间特征，RoomGNN在网格节点间预测墙体类别，再实例化三维房间分隔；语言输入支持后续尺寸和位置修改。

- [2026-04-26 · 会期] **[Benchmarking pix2pix on Floor Plans: Shape Grammar as a Deterministic Standard for Model Limits](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)** · CAADRIA 2026 · [Paper](https://www.researchgate.net/publication/403581693_Benchmarking_pix2pix_on_Floor_Plans_Shape_Grammar_as_a_Deterministic_Standard_for_Model_Limits)

用确定性形状语法生成parti、墙门窗图和带家具平面的对应序列，固定模型与数据划分，比较直接生成和两阶段生成；SSIM与专家FPVI分别记录外观、功能和制图质量。

- [2026-05-26 · 首次上线] **[Automated Building Layout Generation and Evaluation through Stakeholder Values](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/)** · Journal of Architectural Engineering · [Paper](https://research.aalto.fi/en/publications/automated-building-layout-generation-and-evaluation-through-stake/) · [Code](https://github.com/svijaya16/Values-driven-Automated-Layout-Generation-and-Evaluation-VALGEN-)

VALGEN先用力导向方法生成建筑布局，再计算七项几何设计性能指标，最后按利益相关方的权重映射为价值分数，通过交互界面比较方案。

- [2026-07-13 · 首次上线] **[Single-Stage Graph-Based Floorplan Generation](https://doi.org/10.1109/ACCESS.2026.3712766)** · IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3712766)

单阶段Graph Beta Diffusion联合生成墙交点坐标和连边，以交点数作为输入条件；噪声调度下的Manhattan对齐损失为几何正交提供训练信号。

- [2026-09-07 · 会期] **[Regulated Creativity: A Hierarchical Parametric Graph for Regulation-Aware Algorithmic Layout Design](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/)** · eCAADe 2026 · [Paper](https://researchportal.ulisboa.pt/en/publications/regulated-creativity-a-hierarchical-parametric-graph-for-regulati/) · [PDF](https://web.ist.utl.pt/antonio.menezes.leitao/ADA/documents/publications_docs/2026_RegulatedCreativity.pdf)

ComplyScan将空间、邻接和包含关系组织为层级参数图，规则函数从建筑根节点查询所需属性；设计工具把修改后的布局送入Julia验证引擎，再将元素级反馈返回界面。
