# KDMRec: Knowledge-Enhanced Dual-View Medication Recommendation


## 📢 Open Source Commitment

> This repository hosts the code for the paper *KDMRec: Knowledge-Enhanced Dual-View Medication Recommendation*. **We are committed to releasing the complete source code, data processing scripts, model weights, and experimental configurations as soon as the paper is accepted and published**, enabling the community to reproduce and build upon our work.
>
> Prior to paper acceptance, this repository does not publish code and only preserves the project structure.



## 📁 Project Structure


```
KDMRec/
├── README.md                   # Project documentation (this file)
├── main.py                     # Main entry point: training and evaluation
├── utils.py                    # Common utility functions
├── data/                       # Dataset directory
│   ├── mimic3/                 # MIMIC-III dataset
│   ├── mimic4/                 # MIMIC-IV dataset
│   └── TTD/                    # Knowledge graph
├── preprocess/                 # Data preprocessing
│   └── data_load.py            # Data loading and split
├── models/                     # Model files
│   ├── context_subgraph.py     # Context subgraph construction module
│   ├── graph_encoder.py        # Context-aware graph encoder
│   ├── dual_view_fusion.py     # Dual-view collaborative fusion
│   └── kdmrec.py               # KDMRec main model
├── baselines/                  # Baseline models
├── logs/                       # Training logs
└── output/                     # Output results (metrics, model weights)
```
