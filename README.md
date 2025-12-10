# Retrieval-based vs Supervised Genomic Sequence Classification

This repository contains the code and experiments for our study on **retrieval-based genomic sequence classification** using dense and sparse DNA representations.

We compare **supervised learning** and **dense retrieval** on three viral genotyping tasks, using multiple sequence encodings and index structures.

---

## 1. Overview

We frame genotype prediction in two ways:

1. **Supervised classification**  
   - Models: XGBoost, Random Forest, Decision Tree  
   - Input: fixed-dimensional sequence encodings  
   - Output: class probabilities / labels

2. **Dense retrieval–based classification (new task)**  
   - Represent sequences as vectors  
   - Index them with FAISS (Flat, IVF, HNSW, IVFPQ, OPQ)  
   - Classify a query by **similarity-weighted k-NN** over the retrieved neighbours

We evaluate these paradigms across **three datasets**:

- **HPV** genotyping  
- **COVID-19 vs non-COVID-19** discrimination  
- **HCV** genotyping  

and across **five representation families**:

- **One-hot positional encoding**
- **TF-IDF k-mers**
- **FCGR (Chaos Game Representation)**
- **dna2vec embeddings**
- **DNABERT embeddings**

We report:

- Classification metrics (accuracy, macro/micro/weighted F1)
- Runtime (vectorization, index/train, search/prediction)
- Memory / index size
- Clustering quality (e.g., Dunn index, inter-/intra-class distances)
