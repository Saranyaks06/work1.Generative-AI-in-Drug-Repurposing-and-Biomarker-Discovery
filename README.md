HAMGNN: Heterogeneous Attention-based Meta-learning Graph Neural Network

1. Project Overview
This repository contains the official implementation of HAMGNN (Heterogeneous Attention-based Meta-learning Graph Neural Network), a disease-adaptive graph learning framework for drug–disease association prediction. The model is designed to address cold-start and rare-disease scenarios by combining heterogeneous graph neural networks with meta-learning.

2. Key Contributions
- Disease-centric meta-learning for cold-start drug repurposing
- Relation-aware heterogeneous attention over biomedical knowledge graphs
- Explicit modeling of drug–gene–disease–pathway interactions
- Interpretable predictions using attention weights and integrated gradients

3. Dataset Description
The framework operates on a large heterogeneous biomedical knowledge graph constructed from:
- DrugBank (drug–target interactions)
- DisGeNET (gene–disease associations)
- Hetionet (integrated biomedical relationships)
- Gene Ontology, UMLS, and SIDER for functional and phenotypic annotations

Graph Statistics:
- Drugs: ~1,500
- Genes: ~21,000
- Diseases: 70
- Pathways & biological processes: ~14,000
- Total edges: >2.25 million multi-relational edges

4. Methodology Summary
HAMGNN consists of:
- Type-specific node feature initialization and normalization
- Heterogeneous attention-based message passing
- Disease-adaptive meta-learning using first-order MAML
- Optional generative module (CVAE) for exploratory therapeutic analysis

Each disease defines a meta-learning task constructed from a disease-centered k-hop heterogeneous subgraph.

5. Experimental Setup
- Disease-disjoint data split: 70% training, 15% validation, 15% testing
- Negative sampling ratio: 1:1 during training
- Evaluation metrics: ROC-AUC, Precision, Recall
- Early stopping based on validation ROC-AUC

6. Hyperparameters
- Latent dimension: 256
- Number of attention layers: 3
- Dropout rate: 0.3
- Optimizer: Adam
- Inner-loop learning rate: 0.01
- Outer-loop learning rate: 0.001

7. Software and Hardware
- Python 3.9
- PyTorch Geometric (v2.0.4)
- NVIDIA A100 GPU (40 GB)

8. How to Run
1. Prepare the heterogeneous knowledge graph and feature files.
2. Configure hyperparameters in the training script.
3. Run the main training notebook or script.
4. Evaluate results on the disease-disjoint test set.

9. Reproducibility
All experiments use fixed random seeds and disease-disjoint splits. Results are averaged over five independent runs. All figures and results are generated from source code without screenshots.

10. License and Usage
This repository is intended for academic and research purposes only. Please cite the corresponding manuscript when using this code.

