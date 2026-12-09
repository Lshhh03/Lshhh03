# 你好，我是 Lshhh03

![](assets/profile-banner.png)

这里分享显微三维重建项目的图像、聚焦曲线和实验结果。

[<img src="assets/badge-repository.png" alt="打开 SFF 仓库" width="108">](https://github.com/Lshhh03/SFF)
[<img src="assets/badge-method.png" alt="跳到技术流程" width="108">](#技术流程)
[<img src="assets/badge-materials.png" alt="跳到公开资料" width="108">](#公开资料)

## SFF · 显微表面形貌重建

**Shape from Focus（SFF）** 利用同一视场在不同焦平面上的显微图像估计样品表面的深度。对同一像素来说，它在哪一层最清晰，这一层的位置就为估计该点深度提供了依据。项目关注如何获得信噪比较高的聚焦响应，使曲线峰值更容易定位。

## 技术流程

1. **采集图像序列** · 沿 Z 轴逐层扫描，记录同一视场在不同焦平面上的图像。
2. **测量局部聚焦度** · 对每层图像，在各像素的邻域内计算清晰程度。
3. **构建聚焦响应曲线** · 将同一像素在各 Z 位置的聚焦度按顺序连成曲线。
4. **估计深度并重建形貌** · 利用响应峰值所在的 Z 位置估计深度，将各点的深度汇总为深度图或点云。

<details>
<summary><strong>展开技术流程图</strong></summary>

[![SFF 技术流程示意图](assets/sff-workflow.png)](assets/sff-workflow.png)

图中的聚焦响应曲线和深度曲面均为示意。

</details>

## 公开资料

| 资料 | 内容 |
| --- | --- |
| [材料 1 · 聚焦曲线](https://github.com/Lshhh03/SFF/tree/main/%E8%BE%85%E5%8A%A9%E6%9D%90%E6%96%991) | 带标注和未标注的聚焦曲线矩阵（MAT），以及带标注曲线的索引（CSV）。 |
| [材料 2 · IFFT 结果](https://github.com/Lshhh03/SFF/tree/main/%E8%BE%85%E5%8A%A9%E6%9D%90%E6%96%992/Good_IFFT) | `Good_IFFT` 曲线图（FIG、PNG）和 MAT 数据，[结果汇总](https://github.com/Lshhh03/SFF/tree/main/%E8%BE%85%E5%8A%A9%E6%9D%90%E6%96%992/Good_IFFT/Summary)包含汇总 CSV 和曲线数据。 |
| [材料 3 · 显微图像](https://github.com/Lshhh03/SFF/tree/main/%E8%BE%85%E5%8A%A9%E6%9D%90%E6%96%993) | 按 50、100、150 μm 组织的图像目录。 |
| [材料 4 · 量化结果](https://github.com/Lshhh03/SFF/tree/main/%E8%BE%85%E5%8A%A9%E6%9D%90%E6%96%994) | 对应图 16 的原始量化结果（XLSX）。 |
