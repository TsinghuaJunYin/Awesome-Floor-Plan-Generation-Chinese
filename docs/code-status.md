# 实现接口与几何尺度

## CG-Floor：训练、生成与三维转换

[CG-Floor](https://github.com/franklhj/CG-Floor)提供[VQ-VAE训练](https://raw.githubusercontent.com/franklhj/CG-Floor/main/cgfloor/train_vqvae.py)、[平面生成](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/test_generate.py)和[三维转换](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/to3d/to3d.py)入口。

转换脚本对真值样本读取info.json中的dmax，并除以512得到尺度。生成样本可以通过--scale指定尺度，也可以由图的节点总数及九类房间计数预测尺度。[尺度预测及样本加载代码](https://raw.githubusercontent.com/franklhj/CG-Floor/main/scripts/to3d/to3d.py#L721-L753)

真实尺度、预测尺度和用户指定尺度提供了三组可对照的几何接口。在相同平面上比较边长误差、面积误差、门净宽及后续模拟结果，可以研究尺度恢复如何影响设计评价。尺度放大10%对应面积放大21%，这一平方关系可用于设计敏感性实验。

## FloorDiffusion：领域适配与图像修补

[FloorDiffusion](https://github.com/JongHwa-Shim/FloorDiffusion)提供LoRA、预处理与基线实现，连接少量参数适配和局部平面修补。

## TLC-PLAN与先例检索

[TLC-PLAN](https://github.com/w695874/TLC-PLAN)提供矢量平面生成实现。[AIBIM_House-Finder](https://github.com/andWHISKEY/AIBIM_House-Finder)提供相邻的先例检索工具。更多资源见[代码与数据](software.md)。
