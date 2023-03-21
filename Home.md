
初识d2l，是从VX公众号@李rumor小姐姐那里看到的推荐，到datawhale这个开源学习深度学习的大家庭，知道了大牛李沐老师，也是那时决定系统的学习一下深度学习，以此做一个笔记，记录下学习路上的种种，希望入坑还不算晚~

硬件：i7-11700@2.50GHz T600(4G) 32G 1T SSD  

23/03/21
环境配置没赶上直播，看了录像回放，分别是Linux和Windows下的配置，感觉略麻烦，索性跟着李沐老师直接配了 

环境配置教程：https://www.bilibili.com/video/BV18K411w7Vs

【环境配置】

1.win+r dxdiag.exe 确定显卡T600是N卡 

2.安装CUDA 

win+r cmd nvidia-smi 确定CUDA版本为12.1 

下载链接：https://developer.nvidia.com/cuda-downloads 

3.安装miniconda 

下载链接：https://docs.conda.io/en/latest/miniconda.html

4.安装pytorch

在Anaconda Powershell Prompt(miniconda3)中键入安装所需pytorch版本的代码

下载链接：https://pytorch.org/

【d2l资料下载】

下载链接：https://github.com/d2l-ai/d2l-zh/releases

【正式学习】

1.Anaconda Powershell Prompt(miniconda3)中键入 jupyter notebook 

2.Datawhale课程任务

Task02

（1）数据处理 Path → http://localhost:8888/notebooks/Downloads/d2l-zh-2.0.0/pytorch/chapter_preliminaries/ndarray.ipynb

（2）数据预处理 Path → http://localhost:8888/notebooks/Downloads/d2l-zh-2.0.0/pytorch/chapter_preliminaries/pandas.ipynb

（3）线性代数 Path → http://localhost:8888/notebooks/Downloads/d2l-zh-2.0.0/pytorch/chapter_preliminaries/linear-algebra.ipynb

（4）矩阵计算 Path → 与（3）相同

（5）自动微分 Path → http://localhost:8888/notebooks/Downloads/d2l-zh-2.0.0/pytorch/chapter_preliminaries/autograd.ipynb


3.为了加深印象，在idle中复现了一遍，代码如下

