# Project - II Workflow: Co-Authorship Projection, Centrality Analytics & Community Detection

**Project Title:** Graph-Based Knowledge Graph for Research Collaboration Analysis  
**Phase:** Project - II (Network Analytics & Structural Characterization)  
**Author & Maintainer:** Abhyudai Chauhan (`abhyudai.cse.dev@gmail.com`)  
**Status:** Completed & Validated (22,037 Nodes, 221,903 Edges, Modularity Q = 0.9261)

---

## 1. Executive Summary & Objective

The primary objective of **Project - II** is to extract macroscopic structural insights and detect collaborative clusters from the scholarly Knowledge Graph. 
While Project-I modeled multi-entity relationships in Neo4j, Project-II projects the bipartite Author-Paper relationship into a **weighted co-authorship collaboration network** using Newman's scientific collaboration formulation, computes topological centralities, detects multi-resolution communities, and analyzes a 10-year longitudinal evolution in research team dynamics.

```
       [Heterogeneous Knowledge Graph]
       (:Author) ──[:AUTHORED]──> (:Work)
                        │
                        ▼  Newman Weighted Projection (src/graph/build_coauthorship_graph.py)
       [Co-Authorship Network G = (V, E, W)]
       |V| = 22,037 Active Researchers | |E| = 221,903 Weighted Edges
                        │
       ┌────────────────┴───────────────────────────────┐
       ▼                                                ▼
  [Global Network Topology]                    [Centrality Leaderboards]
  - Giant Component (GCC): 14,879 nodes        - PageRank Prestige (Luke Zettlemoyer)
  - Transitivity: C = 0.7726                   - Academic Brokerage (Betweenness on GCC)
  - Density: 0.000914                          - Newman Collaboration Strength
       │                                                │
       └────────────────┬───────────────────────────────┘
                        ▼
  [Multi-Resolution Louvain Communities]
  - Calibrated across γ ∈ {0.5, 1.0, 1.5}
  - Optimal at γ = 1.0 (Q = 0.9261, 1,431 communities)
  - Subfield delineation: LLMs, Robotics, Medical Imaging, Deep RL
                        │
                        ▼
  [10-Year Temporal Dynamics (2016–2025)]
  - Mean Team Size: 4.21 -> 9.42 authors/paper (+124%)
  - Cross-Institutional Collaboration: 53.9% -> 72.8%
```

---

## 2. Co-Authorship Graph Projection: Newman Collaboration Weighting

### 2.1 Why Newman's Weighting Is Necessary
In a naive co-authorship projection, any co-authored paper simply adds an unweighted edge or an increment of $+1.0$. This severely skews the network:
- A paper co-authored by **2 researchers** represents a deep, intimate collaboration.
- A paper co-authored by **100 researchers** (e.g. consortium benchmarks or open-source foundation models) would produce $\frac{100 \times 99}{2} = 4,950$ edges of equal strength, completely drowning out small-team relationships.

### 2.2 Newman's Mathematical Formulation
We implement Newman's scientific collaboration weighting (Newman, 2001, 2004) via `src/graph/build_coauthorship_graph.py`:
$$w(u, v) = \sum_{p \in P_u \cap P_v} \frac{1}{|Authors(p)| - 1}$$
Where $|Authors(p)|$ is the number of co-authors on paper $p$. Under this formula:
- If author $u$ and $v$ are the sole two authors on a paper, the weight increment is $\frac{1}{2 - 1} = 1.0$.
- If author $u$ and $v$ are on a 10-author paper, the weight increment is $\frac{1}{10 - 1} \approx 0.111$.

### 2.3 Graph Construction Rules
- **Single-Author Papers:** Papers with $|Authors| = 1$ produce 0 edges. Authors who *only* published single-author papers become isolated nodes ($N = 148$).
- **Multi-Author Papers:** 4,841 papers produced collaborative edges.
- **Undirected Representation:** Edges are guaranteed unique and canonical ($u < v$), saved to [data/processed/coauthorship_edges.csv](file:///c:/Users/abhyu/Desktop/BIT%20PROJECT%20ABHYUDAI/graph-based-knowledge-representation-for-authors/data/processed/coauthorship_edges.csv) (221,903 edges) and `coauthorship_nodes.csv` (22,037 nodes).

---

## 3. Macroscopic Network Topology Findings

Executed via `src/graph/project_ii_network_analysis.py`:

```
================================================================================
PROJECT - II: GRAPH TOPOLOGY METRICS
================================================================================
Active Co-Authorship Nodes       : 22,037
Isolated Authors (Degree 0)      : 148
Total Author Entities            : 22,185
Undirected Weighted Edges        : 221,903
Connected Components             : 1,377
Giant Connected Component (GCC)  : 14,879 nodes (67.5% of active network)
2nd Largest Component            : 155 nodes
Average Degree (Collaborators)   : 20.14 (Median: 8.0, Max: 467)
Average Collaboration Strength   : 1.392 (Max: 40.000)
Network Density                  : 0.000914
Global Transitivity (Clustering) : 0.7726
```

### Key Interpretations:
1. **The Giant Connected Component (67.5%):**  
   In small pilot samples (100–500 works), academic graphs often appear severely fragmented. At $N=5,000$ works, a robust Giant Connected Component emerges spanning **14,879 researchers**, proving the existence of an interconnected global AI research core.
2. **High Global Transitivity ($C = 0.7726$):**  
   Unlike random graphs (where clustering is near 0), academic collaboration exhibits dense **triadic closure**: if researcher A collaborates with B, and B collaborates with C, there is a very high probability that A and C also collaborate in the same laboratory.

---

## 4. Centrality Leaderboards: Prestige vs. Academic Brokerage

### 4.1 PageRank Centrality ($\alpha = 0.85$)
PageRank measures recursive academic prestige (being connected to well-connected researchers):

| Rank | Researcher | Institution Context | PageRank | Degree | Newman Strength |
|:---:|---|---|:---:|:---:|:---:|
| **1** | **Luke Zettlemoyer** | University of Washington / Meta | **0.000672** | 260 | 40.00 |
| **2** | **Zhiyuan Liu** | Tsinghua University | **0.000596** | 172 | 28.00 |
| **3** | **Seyedali Mirjalili** | Torrens University Australia | **0.000557** | 71 | 31.00 |
| **4** | **Quoc Viet Le** | Google Brain / DeepMind | **0.000534** | 174 | 26.00 |
| **5** | **Philip S. Yu** | University of Illinois Chicago | **0.000532** | 131 | 23.00 |
| **6** | **Maosong Sun** | Tsinghua University | **0.000521** | 157 | 24.00 |
| **7** | **Percy Liang** | Stanford University | **0.000498** | 129 | 26.00 |
| **8** | **Pieter Abbeel** | UC Berkeley | **0.000490** | 111 | 21.00 |
| **9** | **Christopher D. Manning** | Stanford University | **0.000478** | 206 | 23.00 |
| **10** | **Yoshua Bengio** | Mila / Université de Montréal | **0.000474** | 127 | 22.00 |

### 4.2 Academic Brokerage (Betweenness Centrality on GCC)
Betweenness measures researchers who sit on the shortest paths between disparate academic communities, acting as essential bridges for interdisciplinary knowledge transfer. Computed on the GCC via randomized $k$-sampling ($k=200$):

| Rank | Academic Broker | Primary Subfields Bridged | Betweenness |
|:---:|---|---|:---:|
| **1** | **Alex Davies** | DeepMind AI $\leftrightarrow$ Pure Mathematics & Biology | **0.1430** |
| **2** | **Demis Hassabis** | Deep Reinforcement Learning $\leftrightarrow$ Structural Biology | **0.1210** |
| **3** | **Samuel Albanie** | Computer Vision $\leftrightarrow$ Multimodal AI | **0.1184** |
| **4** | **Arman Cohan** | Natural Language Processing $\leftrightarrow$ Biomedical Informatics | **0.0919** |
| **5** | **Greg S. Corrado** | Machine Learning $\leftrightarrow$ Clinical Healthcare | **0.0894** |

---

## 5. Multi-Resolution Louvain Community Detection

### 5.1 Resolution Calibration
To ensure detected research clusters are not artifacts of arbitrary scale, Louvain modularity optimization was benchmarked across three resolution values $\gamma$:
- **$\gamma = 0.5$ (Macro-communities):** Modularity $Q = 0.9214$ (1,409 communities).
- **$\gamma = 1.0$ (Standard Newman resolution):** Modularity $Q = 0.9266$ (1,432 communities) $\implies$ **Optimal delineation**.
- **$\gamma = 1.5$ (Micro-communities):** Modularity $Q = 0.9258$ (1,455 communities).

### 5.2 Algorithmic Note: Louvain vs. Leiden
The Leiden algorithm (Traag et al., 2019) improves upon Louvain by guaranteeing well-connected communities. However, `leidenalg` relies on native C++ compilers that are unavailable in standard Windows Python distributions. Louvain with multi-resolution tuning serves as the validated, reproducible implementation.

### 5.3 Characterization of Top Communities ($\gamma = 1.0$)
1. **Community #01 (1,484 authors | 13,828 internal edges):**  
   - *Core Topics:* Large Language Models, Natural Language Processing, Domain Adaptation, Few-Shot Learning.
   - *Leading Researchers:* Luke Zettlemoyer, Noah A. Smith, Hannaneh Hajishirzi.
2. **Community #04 (513 authors | 4,204 internal edges):**  
   - *Core Topics:* Reinforcement Learning in Robotics, Artificial Intelligence in Games, Deep RL.
   - *Leading Researchers:* David Silver, Demis Hassabis, Timothy Lillicrap.
3. **Community #05 (494 authors | 13,585 internal edges):**  
   - *Core Topics:* AI in Cancer Detection, Radiomics, Medical Image Analysis.
   - *Leading Researchers:* Bram van Ginneken, Pheng-Ann Heng, Geert Litjens.
4. **Community #06 (489 authors | 2,218 internal edges):**  
   - *Core Topics:* Robot Manipulation, Vision-Language Learning.
   - *Leading Researchers:* Sergey Levine, Pieter Abbeel, Trevor Darrell.

---

## 6. Longitudinal Temporal Dynamics (2016–2025)

By evaluating internal collaborative structures across the 10-year observation window:

```
Year 2016: Avg Team Size = 4.21 authors | Cross-Institutional Rate = 53.9%
Year 2017: Avg Team Size = 4.37 authors | Cross-Institutional Rate = 60.1%
Year 2018: Avg Team Size = 4.86 authors | Cross-Institutional Rate = 58.6%
Year 2019: Avg Team Size = 5.54 authors | Cross-Institutional Rate = 59.4%
Year 2020: Avg Team Size = 5.34 authors | Cross-Institutional Rate = 64.0%
Year 2021: Avg Team Size = 6.32 authors | Cross-Institutional Rate = 69.1%
Year 2022: Avg Team Size = 6.50 authors | Cross-Institutional Rate = 63.2%
Year 2023: Avg Team Size = 7.21 authors | Cross-Institutional Rate = 61.4%
Year 2024: Avg Team Size = 8.19 authors | Cross-Institutional Rate = 64.0%
Year 2025: Avg Team Size = 9.42 authors | Cross-Institutional Rate = 72.8%
```

**Empirical Conclusion:**  
1. **Team Size Doubled:** Mean co-author team size surged from **4.21 to 9.42 authors/paper (+124%)**, reflecting the transition from small lab experiments to massive frontier model research consortia.
2. **Rise of Multi-Institutional Collaboration:** Research involving multiple independent universities/labs rose from **53.9% to 72.8%**, driven by the need to pool distributed compute infrastructure and interdisciplinary datasets.

---

## 7. Generated Figure Deliverables (`docs/figures/`)

All publication charts are saved in [docs/figures/](file:///c:/Users/abhyu/Desktop/BIT%20PROJECT%20ABHYUDAI/graph-based-knowledge-representation-for-authors/docs/figures):
- **`fig1_degree_distribution.png`:** Linear and log-log co-authorship degree distribution demonstrating power-law heavy-tail scaling.
- **`fig2_community_sizes_and_topics.png`:** Louvain community size distribution with topical word distributions.
- **`fig3_temporal_collaboration_trends.png`:** 10-year longitudinal team size and cross-institutional collaboration trajectories.
- **`fig4_top_centrality_researchers.png`:** Comparative scatter plot of PageRank vs. Newman collaboration strength for top researchers.

---

## 8. How to Run Project - II Locally

```powershell
python src/graph/project_ii_network_analysis.py
```
- **Execution Time:** ~25 seconds on a laptop.
- **Outputs Created:** `data/processed/project_ii_results.json` and 4 PNG charts in `docs/figures/`.
