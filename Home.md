大家好，今天为大家带来的文章CamLiFlow: Bidirectional Camera-LiDAR Fusion for Joint Optical Flow and Scene Flow Estimation。

本文研究了2D和3D数据联合估计光流和场景流的问题。以前的方法要么采用复杂的框架将联合任务分成独立的阶段，要么采用“早期融合”或“后期融合”的方式融合2D和3D信息。这种一刀切的方法面临着不能充分利用每一种方式的特点或不能最大限度地发挥各方式之间的互补性的困境。为了解决这个问题，我们提出了一个新的端到端框架，称为CamLiFlow。它由二维和三维分支组成，它们之间在特定的层中有多个双向连接。与以往的工作不同，我们采用基于点的三维分支来更好地提取几何特征，并设计了对称的可学习算子来融合密集的图像特征和稀疏的点特征。实验表明，CamLiFlow在参数较少的情况下具有较好的性能。我们的方法在KITTI场景流基准测试中排名第一，以1/7的参数超过了之前的最先进方法.

Github:  https://github.com/MCG- NJU/CamLiFlow 

图片
主要工作与贡献

图片
综上所述，我们的主要贡献和与现有工作的不同之处是:

1.我们引入了一种用于联合光流和场景流估计的深度神经网络CamLiFlow。它由二维和三维分支组成，它们之间在特定的层中有多个双向连接。

2.实验表明，CamLiFlow在参数更少的情况下，性能优于前一种方法。

https://mp.weixin.qq.com/s?__biz=MzIxOTczOTM4NA==&mid=2247549068&idx=2&sn=ba5cdc6576ea0b7f21460e6340b1d1e9&chksm=97d4e51ba0a36c0d28ef6fa01f9d398ff9c7583b6fb7f61357eb3f0baea91247a1b618246fba&mpshare=1&scene=1&srcid=0707ZEPIsy6ei2mAEAqRk8JA&sharer_sharetime=1657171108253&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd