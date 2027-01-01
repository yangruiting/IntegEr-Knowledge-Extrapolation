# IntegEr: Knowledge_Extrapolation_Unseen_Entities_Relations

> **Note:** This repository hosts an unpublished personal research manuscript adapted from work completed during my Master's studies at Hebei University of Engineering.

## Overview

Knowledge graph completion (KGC) and extrapolation aim to predict missing links involving unseen entities and relations. In this work, we propose **IntegEr**, a model designed to handle inductive and extrapolative link prediction tasks across dynamic or emerging knowledge graphs.

- **Paper (PDF):** [Download Manuscript (PDF)](Manuscript_IntegEr.pdf) 


![Framework Overview](framework.png)

## Key Highlights

- **Type-Aware Knowledge Extrapolation:** Proposes **IntegEr**, a GNN-based model that incorporates entity type information to construct relational correlation graphs and initializes entities, relations, and entity types using a pre-trained model, enabling link prediction for triplets containing both unseen entities and unseen relations.
- **Node–Edge Message Propagation:** Introduces a novel GNN message propagation mechanism that facilitates message transmission between entities and edges, representing edge information through both entity types and relations alongside node aggregation and updates.
- **Superior Open-World Performance:** Demonstrates on link prediction benchmark datasets that IntegEr outperforms baseline models in most open-world settings.
## Repository Structure

```text
.
├── README.md                  # Project overview and manuscript link
├── Manuscript_IntegEr.pdf     # Full manuscript (PDF)
└── framework.png              # (Optional) Figures for README display
```