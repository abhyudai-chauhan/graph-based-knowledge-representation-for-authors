# Project - III Workflow: Prospective Collaborator Recommendation & Interactive Web Dashboard

**Project Title:** Graph-Based Knowledge Graph for Research Collaboration Analysis  
**Phase:** Project - III (AI Recommendation Engine & Prototype Deployment)  
**Author & Maintainer:** Abhyudai Chauhan (`abhyudai.cse.dev@gmail.com`)  
**Status:** Completed & Validated (Hybrid Model MRR = 0.3418, Hits@10 = 61.6%)

---

## 1. Executive Summary & Objective

The primary objective of **Project - III** is to build and evaluate an AI-driven **prospective collaborator recommendation engine** and deploy a production-ready, interactive web dashboard.
While Project-I handled data extraction and Project-II analyzed historical network topology, Project-III formulates the future collaboration discovery problem under a **strict temporal evaluation setup** (Train: 2016–2021 vs. Test: 2022–2025) with zero data leakage, and delivers an in-browser graphical workbench.

```
       [Historical Data (2016–2021)]                   [Future Test Ground Truth (2022–2025)]
       G_train = (V_train, E_train)                    3,326 True New Collaborative Partnerships
       Author Historical Topic Profiles                Formed Between Established Researchers
                         │                                                │
                         └───────────────────────┬────────────────────────┘
                                                 ▼
                         [Strict Candidate Ranking Protocol (N=1,000 Queries)]
                         1 True Partner vs. 100 Non-Connected Negative Candidates
                                                 │
                         ┌───────────────────────┴───────────────────────┐
                         ▼                                               ▼
               [Topological Scorers]                           [Semantic Scorers]
               - Adamic-Adar (Hits@1: 18.2%)                   - Topic Cosine (Hits@10: 58.2%)
               - Jaccard Coefficient                           - Overcomes d >= 3 graph distance
                         │                                               │
                         └───────────────────────┬───────────────────────┘
                                                 ▼
                         [Hybrid Collaborator Recommender]
                         Score = 0.4 * Norm(AA) + 0.6 * TopicCosine
                         MRR = 0.3418 | Hits@1 = 22.1% | Hits@10 = 61.6%
                                                 │
                                                 ▼
                         [Interactive FastAPI Web Dashboard]
                         app.py @ http://127.0.0.1:8000
                         Search, SVG Ego-Networks, Explainability, Communities
```

---

## 2. Experimental Setup: Zero-Data-Leakage Temporal Evaluation

A major failure in published link prediction literature is evaluating models on **random edge splits**. Randomly withholding 10% of edges allows models to peek into the future, creating severe data leakage.

### 2.1 Strict Temporal Partitioning
We implement a realistic chronological evaluation protocol in `src/recommendation/collaborator_recommender.py`:
- **Training Window (2016–2021):** 2,983 publications used to build:
  - Training graph $G_{\text{train}} = (V_{\text{train}}, E_{\text{train}})$ with **$|V_{\text{train}}| = 11,288$ authors** and **$|E_{\text{train}}| = 89,040$ edges**.
  - Historical author topic frequency profiles derived *strictly* from $\le 2021$ papers.
- **Testing Window (2022–2025):** 1,998 publications used to extract ground truth.
- **Ground Truth Definition:** True positive pairs $(u, v)$ must satisfy:
  1. Both $u \in V_{\text{train}}$ and $v \in V_{\text{train}}$ (established active researchers).
  2. $u$ and $v$ co-authored at least one paper in 2022–2025.
  3. $(u, v) \notin E_{\text{train}}$ ($u$ and $v$ **never collaborated** during 2016–2021).
  - **Identified ground truth pairs:** **3,326 new collaborative partnerships**.

### 2.2 Candidate Ranking Protocol
From the 3,326 test pairs, a statistically representative evaluation set of **$N = 1,000$ test queries** was sampled deterministically (seed = 42):
- For each test pair $(u, v_{\text{true}})$, we randomly sampled **$N_{\text{neg}} = 100$ negative candidates** $v_{\text{neg}} \in V_{\text{train}}$ who never collaborated with $u$ in either train or test periods.
- Each model ranks $v_{\text{true}}$ among the **101 candidate researchers** (1 true positive + 100 negative candidates).

---

## 3. Mathematical Recommendation Models

### 3.1 Model 1: Adamic-Adar Index (Topological)
Adamic-Adar measures the overlap of mutual co-authors, weighting each shared acquaintance $z$ inversely by the logarithm of $z$'s degree to penalize popular academic hubs:
$$\text{Score}_{\text{AA}}(u, v) = \sum_{z \in \Gamma(u) \cap \Gamma(v)} \frac{1}{\log |\Gamma(z)|}$$

### 3.2 Model 2: Jaccard Coefficient (Topological)
Computes the normalized intersection over union of co-authorship neighborhoods:
$$\text{Score}_{\text{Jaccard}}(u, v) = \frac{|\Gamma(u) \cap \Gamma(v)|}{|\Gamma(u) \cup \Gamma(v)|}$$

### 3.3 Model 3: Topic Cosine Similarity (Semantic Content)
Each author $u \in V_{\text{train}}$ is represented by a historical topic vector $\vec{T}_u \in \mathbb{R}^{519}$, where component $T_{u, t}$ is the frequency of topic $t$ across $u$'s 2016–2021 publications. The similarity is computed using precomputed $L_2$ normalized vectors:
$$\text{Score}_{\text{Topic}}(u, v) = \frac{\vec{T}_u \cdot \vec{T}_v}{\|\vec{T}_u\|_2 \|\vec{T}_v\|_2}$$

### 3.4 Model 4: Hybrid Recommender
Combines min-max normalized topological proximity with semantic topic alignment:
$$\text{Score}_{\text{Hybrid}}(u, v) = 0.4 \times \frac{\text{Score}_{\text{AA}}(u, v)}{\max \text{AA}} + 0.6 \times \text{Score}_{\text{Topic}}(u, v)$$

---

## 4. Empirical Evaluation Results & Benchmark Metrics

Evaluated across the 1,000 deterministic test queries:

| Model | MRR | Hits@1 | Hits@5 | Hits@10 | Prec@5 | Prec@10 | Recall@10 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Jaccard** | 0.2311 | 15.8% | 28.8% | 32.8% | 0.0576 | 0.0328 | 0.3280 |
| **Adamic-Adar** | 0.2458 | 18.2% | 29.3% | 31.3% | 0.0586 | 0.0313 | 0.3130 |
| **Topic Cosine** | 0.2504 | 10.6% | 40.7% | 58.2% | 0.0814 | 0.0582 | 0.5820 |
| **Hybrid (AA + Topic)** | **0.3418** | **22.1%** | **45.9%** | **61.6%** | **0.0918** | **0.0616** | **0.6160** |

*All results verified and written to [data/processed/project_iii_recommendation_results.json](file:///c:/Users/abhyu/Desktop/BIT%20PROJECT%20ABHYUDAI/graph-based-knowledge-representation-for-authors/data/processed/project_iii_recommendation_results.json)*.

---

## 5. Critical Research Insights: The Topological Bottleneck

### Why Pure Topology Fails in Academic Collaboration:
1. **The Graph Distance Bottleneck:**  
   Adamic-Adar achieves high precision for the immediate neighborhood (Hits@1 = 18.2%), but hits a hard ceiling at Hits@10 = 31.3%.  
   **Empirical analysis revealed why:** **66.0% of true future collaborators share zero mutual co-authors in training (distance $d \ge 3$)**. Because they share no common neighbors, Adamic-Adar returns a score of $0.0$, making them indistinguishable from random candidates.
2. **Semantic Generalization:**  
   Topic Cosine similarity operates across the entire graph, regardless of topological distance. It bridges disparate subgraphs and identifies shared disciplinary interests, reaching **Hits@10 = 58.2%**.
3. **The Hybrid Advantage:**  
   The Hybrid model combines local triadic closure precision with global topical breadth, achieving **MRR = 0.3418** and **Hits@10 = 61.6%** (a **+39.1% relative MRR increase** over Adamic-Adar alone).

---

## 6. Interactive Web Dashboard Prototype

To make the knowledge graph accessible without requiring Cypher or Python knowledge, an interactive web application was developed and deployed.

### 6.1 System Architecture
- **Backend Framework:** FastAPI (`src/dashboard/app.py`).
- **High Performance In-Memory Graph:** Loads the 22,185 authors and co-authorship graph into pre-indexed hash maps upon server startup, enabling **sub-5ms response times**.
- **Frontend Architecture:** Embedded responsive HTML5 / modern JavaScript application with CSS variables and SVG vector rendering.

### 6.2 Key Features & Capabilities
1. **Author Search Engine (`/api/search`):** Real-time debounced prefix and full-name search across all 22,185 researchers.
2. **Interactive Ego-Network Visualizer (`/api/authors/{id}/graph`):**  
   - Center node: The queried researcher.
   - **Green nodes:** Verified historical co-authors with edge thickness proportional to Newman collaboration strength.
   - **Purple nodes:** AI-recommended prospective collaborators with dashed edges.
3. **Explainable Recommendations (`/api/authors/{id}/recommendations`):** Transparently reveals the exact Adamic-Adar score, Topic Cosine similarity, and shared research keywords for every recommendation.
4. **Community Explorer (`/api/communities`):** Browse the top 10 Louvain-detected research divisions (NLP/LLMs, Robotics, Medical Imaging, etc.) with key venues and leading researchers.
5. **Analytics Figure Viewer (`/api/figures/{figure_name}`):** View the 4 high-resolution network analysis charts.

---

## 7. How to Run & Verify Project - III

### 1. Run the Recommendation Benchmark:
```powershell
python src/recommendation/collaborator_recommender.py
```
- **Execution Time:** ~6 seconds.
- **Output:** Validates MRR = 0.3418 and Hits@10 = 61.6%.

### 2. Launch the Web Dashboard:
- **1-Click:** Double-click [run_dashboard.bat](file:///c:/Users/abhyu/Desktop/BIT%20PROJECT%20ABHYUDAI/graph-based-knowledge-representation-for-authors/run_dashboard.bat).
- **Command Line:** Run `python app.py`.
- **Open in Browser:** **`http://127.0.0.1:8000`**
