# Project Context and Empirical Results
**Project Title:** Graph-Based Knowledge Graph for Research Collaboration Analysis  
**Repository Owner & Maintainer:** Abhyudai Chauhan (`abhyudai.cse.dev@gmail.com`)  
**Repository URL:** `https://github.com/abhyudai-chauhan/graph-based-knowledge-representation-for-authors`  
**Execution Environment:** Python 3.13 / FastAPI / NetworkX / Scikit-Learn / Neo4j 5.x  

---

## 1. Executive Summary & Problem Context

In modern scientific research, scientific publication volume is expanding exponentially. Traditional bibliometrics represent collaborations as flat, unweighted author-to-author links or isolated citation counts. This approach loses crucial contextual information:
- **Topical context:** What subfields and concepts do researchers actually work on?
- **Institutional context:** Which universities and research institutes are partnering?
- **Venue context:** Where is high-impact work published?
- **Collaboration intensity:** Does a paper with 2 co-authors represent the same strength of connection as a paper with 100 co-authors?

### The Solution Developed in this Project
This repository implements an end-to-end framework across three core phases:
1. **Project - I (Knowledge Graph Modeling & Extraction):** Harvesting 5,000 top AI/ML works (2016–2025) from OpenAlex, normalizing them into 8 relational tables with 100% referential integrity, and defining a Neo4j Labeled Property Graph (LPG) schema.
2. **Project - II (Network Analytics & Community Detection):** Projecting a Newman-weighted co-authorship graph (22,037 nodes, 221,903 edges), extracting the Giant Connected Component (GCC: 67.5% coverage), computing PageRank and Betweenness Centrality, identifying 1,431 Louvain communities, and tracking 10-year longitudinal collaboration trends.
3. **Project - III (Prospective Collaborator Recommender):** Formulating link prediction under a strict temporal split (Train: 2016–2021 vs. Test: 2022–2025) with zero data leakage. Combining topological Adamic-Adar with semantic Topic Cosine into a Hybrid Recommender (**MRR = 0.3418**, **Hits@10 = 61.6%**).
4. **Interactive Dashboard:** A local, zero-setup FastAPI web application (`run_dashboard.bat` or `python app.py`) with search, ego-network visualizer, explainable recommendations, and community inspection.

---

## 2. Dataset Provenance & Corpus Statistics (Project - I)

### Data Source
Harvested directly from the official **OpenAlex Works API**:
- **Subject Filter:** Primary Topic Subfield `1702` (*Artificial Intelligence*).
- **Time Window:** 2016 through 2025 inclusive (10 calendar years).
- **Sampling Scheme:** Deterministic year-stratified sampling harvesting 500 top-impact publications per year ($N = 5,000$ raw records).
- **License & Privacy:** Released under Creative Commons CC0 1.0 Universal. Author email addresses are strictly excluded to protect privacy. Persistent identifiers (OpenAlex IDs, ORCID, ROR) are preserved.

### Verified Relational Table Counts (`data/processed/`)
| Table Name | Entity / Edge Type | Record Count | Data Integrity / Status |
|---|---|:---:|---|
| `works.csv` | Publications / Papers | **4,989** | 11 duplicates resolved; 100% unique primary keys |
| `authors.csv` | Researchers / Authors | **22,185** | 0 null IDs; 70.3% verified ORCIDs |
| `institutions.csv` | Universities & Labs | **2,738** | ROR persistent identifiers & ISO country codes |
| `venues.csv` | Journals & Conferences | **904** | Venues with ISSN and publishers |
| `topics.csv` | Research Topics | **519** | OpenAlex canonical research topics |
| `authorships.csv` | `(:Author)-[:AUTHORED]->(:Work)` | **30,930** | 100% referential integrity (0 orphan foreign keys) |
| `affiliations.csv` | `(:Author)-[:AFFILIATED_WITH]->(:Inst)` | **33,410** | 100% referential integrity (0 orphan foreign keys) |
| `work_topics.csv` | `(:Work)-[:HAS_TOPIC]->(:Topic)` | **14,967** | 100% referential integrity (0 orphan foreign keys) |

---

## 3. Knowledge Graph Architecture: Heterogeneous vs. Monopartite Projection

A crucial distinction in this project's architecture:

```
[Heterogeneous Knowledge Graph] (Neo4j LPG Schema)
  (:Author) ──[:AUTHORED]──> (:Work) ──[:PUBLISHED_IN]──> (:Venue)
     │                           │
  [:AFFILIATED_WITH]         [:HAS_TOPIC]
     ▼                           ▼
  (:Institution)              (:Topic)

                     │  Newman Co-Authorship Projection
                     ▼
[Monopartite Weighted Graph] (NetworkX In-Memory Analytics)
  (:Author) <───[:CO_AUTHORED_WITH {weight: w_uv}]───> (:Author)
```

1. **Heterogeneous Knowledge Graph (Neo4j):**
   - Stored via `neo4j/schema.cypher` and `neo4j/load_data.cypher`.
   - Preserves all 5 entity types and 4 relationship types for multi-hop graph querying.
2. **Newman Weighted Co-Authorship Projection (NetworkX):**
   - Weighted according to Newman's scientific collaboration formula:
     $$w(u, v) = \sum_{p \in P_u \cap P_v} \frac{1}{|Authors(p)| - 1}$$
   - This prevents hyper-collaborative papers (e.g. 100 authors) from disproportionately dominating relationship weights over focused 2-author papers.

---

## 4. Empirical Graph Analytics Findings (Project - II)

### 4.1 Global Network Topology
- **Active Author Nodes ($|V|$):** 22,037 researchers (148 isolated authors with strictly single-author papers).
- **Weighted Edges ($|E|$):** 221,903 collaboration partnerships.
- **Giant Connected Component (GCC):** 14,879 nodes (**67.5% of active network**), confirming a strongly interconnected scientific core.
- **Average Degree:** 20.14 collaborators per researcher (Median: 8.0, Max: 467).
- **Average Collaboration Strength:** 1.392 (Max: 40.00).
- **Network Density:** $0.000914$ (sparse overall network).
- **Global Transitivity:** $C = 0.7726$ (very high clustering, indicating intense triadic closure within laboratory teams).

### 4.2 Centrality Leaderboard & Academic Brokerage
- **Top 5 by PageRank Prestige ($\alpha = 0.85$):**
  1. **Luke Zettlemoyer:** PageRank = 0.000672 | Degree = 260 | Strength = 40.00
  2. **Zhiyuan Liu:** PageRank = 0.000596 | Degree = 172 | Strength = 28.00
  3. **Seyedali Mirjalili:** PageRank = 0.000557 | Degree = 71 | Strength = 31.00
  4. **Quoc Viet Le:** PageRank = 0.000534 | Degree = 174 | Strength = 26.00
  5. **Philip S. Yu:** PageRank = 0.000532 | Degree = 131 | Strength = 23.00

- **Top 5 Academic Brokers (Betweenness Centrality on GCC):**
  1. **Alex Davies:** Betweenness = 0.1430 (bridges DeepMind AI with pure mathematics/sciences)
  2. **Demis Hassabis:** Betweenness = 0.1210
  3. **Samuel Albanie:** Betweenness = 0.1184
  4. **Arman Cohan:** Betweenness = 0.0919
  5. **Greg S. Corrado:** Betweenness = 0.0894

### 4.3 Multi-Resolution Louvain Community Detection
Louvain modularity was calibrated across three resolution parameters $\gamma$:
- $\gamma = 0.5$: Modularity $Q = 0.9214$ | 1,409 communities
- $\gamma = 1.0$: Modularity $Q = 0.9266$ | 1,432 communities *(Optimal calibration)*
- $\gamma = 1.5$: Modularity $Q = 0.9258$ | 1,455 communities

**Top Community Profiles ($\gamma = 1.0$):**
- **Community #01 (1,484 authors):** NLP, Large Language Models, Domain Adaptation (Luke Zettlemoyer, Noah A. Smith, Hannaneh Hajishirzi).
- **Community #04 (513 authors):** Reinforcement Learning in Robotics, Game AI (David Silver, Demis Hassabis, Timothy Lillicrap).
- **Community #05 (494 authors):** Medical Image Analysis, Cancer Detection, Radiomics (Bram van Ginneken, Pheng-Ann Heng, Geert Litjens).
- **Community #06 (489 authors):** Robot Manipulation and Learning, Vision-Language (Sergey Levine, Pieter Abbeel, Trevor Darrell).

### 4.4 Longitudinal Collaboration Dynamics (2016–2025)
| Year | Papers Sampled | Mean Team Size | Mean Institutions/Paper | Cross-Institutional Rate |
|:---:|:---:|:---:|:---:|:---:|
| **2016** | 497 | 4.21 authors | 1.83 | 53.9% |
| **2017** | 499 | 4.37 authors | 1.98 | 60.1% |
| **2018** | 500 | 4.86 authors | 1.95 | 58.6% |
| **2019** | 497 | 5.54 authors | 2.01 | 59.4% |
| **2020** | 497 | 5.34 authors | 2.14 | 64.0% |
| **2021** | 499 | 6.32 authors | 2.37 | 69.1% |
| **2022** | 500 | 6.50 authors | 2.21 | 63.2% |
| **2023** | 500 | 7.21 authors | 2.24 | 61.4% |
| **2024** | 500 | 8.19 authors | 2.37 | 64.0% |
| **2025** | 500 | **9.42 authors** | **2.68** | **72.8%** |

*Key finding:* Average research team size in AI/ML more than doubled over the decade (from 4.21 to 9.42 authors/paper, +124%), driven by large foundation model consortia and extensive cross-institutional resource sharing.

---

## 5. Collaborator Recommendation Engine (Project - III)

### 5.1 Strict Temporal Experimental Setup
To eliminate **temporal data leakage**:
- **Training Period (2016–2021):** 2,983 papers used to build training graph $G_{\text{train}}$ ($|V_{\text{train}}| = 11,288$ nodes, $|E_{\text{train}}| = 89,040$ edges) and historical topic vectors.
- **Testing Period (2022–2025):** 1,998 papers used to discover 3,326 ground-truth new collaborative relationships formed strictly between established researchers in $V_{\text{train}}$.
- **Candidate Pool Constraint:** Candidate set $C(u)$ strictly excludes historical co-authors ($(u, v) \notin E_{\text{train}}$).
- **Negative Sampling:** For each true test pair $(u, v_{\text{true}})$, 100 non-collaborators are sampled, creating a 101-candidate ranking pool evaluated across 1,000 deterministic test queries.

### 5.2 Evaluated Models
1. **Adamic-Adar (Topological):**
   $$\text{Score}_{\text{AA}}(u, v) = \sum_{z \in \Gamma(u) \cap \Gamma(v)} \frac{1}{\log |\Gamma(z)|}$$
2. **Jaccard Coefficient (Topological):**
   $$\text{Score}_{\text{Jaccard}}(u, v) = \frac{|\Gamma(u) \cap \Gamma(v)|}{|\Gamma(u) \cup \Gamma(v)|}$$
3. **Topic Cosine Similarity (Semantic):**
   $$\text{Score}_{\text{Topic}}(u, v) = \frac{\vec{T}_u \cdot \vec{T}_v}{\|\vec{T}_u\|_2 \|\vec{T}_v\|_2}$$
4. **Hybrid Recommender:**
   $$\text{Score}_{\text{Hybrid}}(u, v) = 0.4 \times \frac{\text{Score}_{\text{AA}}(u, v)}{\max \text{AA}} + 0.6 \times \text{Score}_{\text{Topic}}(u, v)$$

### 5.3 Benchmarked Results
| Model | MRR | Hits@1 | Hits@5 | Hits@10 | Prec@5 | Prec@10 | Recall@10 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Jaccard** | 0.2311 | 15.8% | 28.8% | 32.8% | 0.0576 | 0.0328 | 0.3280 |
| **Adamic-Adar** | 0.2458 | 18.2% | 29.3% | 31.3% | 0.0586 | 0.0313 | 0.3130 |
| **Topic Cosine** | 0.2504 | 10.6% | 40.7% | 58.2% | 0.0814 | 0.0582 | 0.5820 |
| **Hybrid (AA + Topic)** | **0.3418** | **22.1%** | **45.9%** | **61.6%** | **0.0918** | **0.0616** | **0.6160** |

### 5.4 Why the Hybrid Model Wins
- **The Topological Bottleneck:** Pure topological metrics (Adamic-Adar) have high precision when common neighbors exist (Hits@1 = 18.2%), but suffer from a hard structural ceiling: **66.0% of future collaborators share zero mutual co-authors** (distance $d \ge 3$). Adamic-Adar assigns a score of 0 to all of them.
- **The Semantic Generalization:** Topic Cosine bridges disconnected subgraphs, finding researchers with matching technical expertise even if they have no shared acquaintances (Hits@10 = 58.2%).
- **Hybrid Synergy:** The Hybrid model leverages local triadic closure when available and falls back on topic alignment when graph distance is high, achieving a **+39.1% gain in MRR** over Adamic-Adar alone.

---

## 6. Senior Engineer Audit & Reality Check

| Component | In Proposal / Roadmap | Actual Implementation Status | Technical Reality & Details |
|---|---|:---:|---|
| **Data Harvest** | OpenAlex 5,000 works | **100% Implemented** | Real API records stored in `openalex_raw_5000.json` |
| **Relational Model** | 8 tabular CSVs | **100% Implemented** | Works, Authors, Insts, Venues, Topics + 3 join tables |
| **Neo4j DB** | Schema & LOAD CSV | **100% Implemented** | `schema.cypher` & `load_data.cypher` ready |
| **Co-Authorship Graph** | Newman-weighted | **100% Implemented** | 22,037 nodes, 221,903 edges |
| **Graph Analytics** | PageRank, Betweenness | **100% Implemented** | NetworkX implementations on full graph & GCC |
| **Community Detection** | Louvain multi-res | **100% Implemented** | Calibrated at $\gamma \in \{0.5, 1.0, 1.5\}$ |
| **Leiden Algorithm** | Proposed alternative | *Documented limitation* | Requires C++ compilers for `leidenalg`; Louvain used |
| **Link Prediction** | Strict temporal split | **100% Implemented** | 2016-2021 train vs 2022-2025 test |
| **Topic Embeddings** | SciBERT / KeyBERT | *Heuristic fallback* | OpenAlex canonical topics used (TF/IDF cosine) |
| **GNNs (GraphSAGE/GAT)**| Conceptual future goal | *Future Work* | Not implemented; classical Hybrid model evaluated |
| **Web Dashboard** | Interactive prototype | **100% Implemented** | FastAPI + responsive SVG force graph UI |

---

## 7. How to Push this Repository to Your Own GitHub

To ensure you push directly to your own account without being prompted to create a Pull Request to anyone else:

1. **Create a fresh repository on your GitHub account:**
   - Go to: [github.com/new](https://github.com/new)
   - Repository name: `graph-based-knowledge-representation-for-authors`
   - Set to Public or Private.
   - **Do NOT check "Initialize with README"** (the repo must be empty).

2. **Verify your local git config:**
   ```powershell
   git remote -v
   ```
   *Expected output:*
   ```text
   origin  https://github.com/abhyudai-chauhan/graph-based-knowledge-representation-for-authors.git (fetch)
   origin  https://github.com/abhyudai-chauhan/graph-based-knowledge-representation-for-authors.git (push)
   ```

3. **Push to your GitHub repository:**
   ```powershell
   git push -u origin main --force
   ```
   All 63 commits will appear under your name (`abhyudai-chauhan`), and your branch will be the default main branch of your own repository.
