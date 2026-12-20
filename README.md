# KDMRec: Knowledge-Enhanced Dual-View Medication Recommendation


## 📢 开源声明（Open Source Commitment）

> 本仓库为论文《*KDMRec: Knowledge-Enhanced Dual-View Medication Recommendation*》的代码仓库。**我们承诺：论文正式录用并公开发表后，将第一时间公开完整源代码、数据处理脚本、模型权重与实验配置**，供学界同行复现与研究使用。
>
> 在论文录用之前，本仓库暂不公开代码，仅保留项目结构。



## 📁 项目目录架构


```
KDMRec/
├── README.md                   # 项目说明文档（本文件）
├── main.py                     # 主函数：训练与评估入口
├── utils.py                    # 通用工具函数
├── figures/                    # 模型框架图、目录架构图
├── data/                       # 数据集目录
│   ├── mimic3/                 # MIMIC-III 数据集
│   ├── mimic4/                 # MIMIC-IV 数据集
│   └── TTD/                    # 知识图谱
├── preprocess/                 # 数据预处理
│   └── data_load.py            # 数据加载与训练集划分
├── models/                     # 模型文件
│   ├── context_subgraph.py     # 上下文子图构建模块
│   ├── graph_encoder.py        # 上下文感知图编码器
│   ├── dual_view_fusion.py     # 双视图协同融合
│   └── kdmrec.py               # KDMRec 主模型
├── baselines/                  # 基线模型
├── logs/                       # 训练日志
└── output/                     # 输出结果（指标、模型权重）
```


