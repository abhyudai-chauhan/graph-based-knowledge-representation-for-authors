# ScholarlyKG: Graph-Based Knowledge Graph for Research Collaboration Analysis
**Academic Project Title 34: End-to-End Implementation & Research Repository**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![NetworkX](https://img.shields.io/badge/NetworkX-3.0%2B-orange.svg)](https://networkx.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-5.x-008CC1.svg)](https://neo4j.com/)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Status: Fully Validated](https://img.shields.io/badge/Project_Status-100%25_Completed-brightgreen.svg)]()

- **Author & Maintainer:** **Abhyudai Chauhan** (`abhyudai.cse.dev@gmail.com`)
- **GitHub Repository:** [https://github.com/abhyudai-chauhan/graph-based-knowledge-representation-for-authors](https://github.com/abhyudai-chauhan/graph-based-knowledge-representation-for-authors)
- **Live Local Dashboard:** `http://127.0.0.1:8000` (via 1-click `run project file.bat` or `python app.py`)

---

## 📖 What is this Project in 30 Seconds?

When searching for research partners or tracking scientific trends, traditional websites (like Google Scholar or PubMed) only show flat lists of papers and co-authors. They miss the bigger picture:
- *What subfields do researchers specialize in?*
- *Which institutions are collaborating across borders?*
- *Who are the central thought leaders and interdisciplinary academic brokers?*
- *Who should a researcher collaborate with next?*

This project solves these challenges by constructing a **Heterogeneous Scholarly Knowledge Graph** of **22,185 researchers** and **4,989 top AI/ML publications (2016–2025)** extracted from OpenAlex. It models rich relationships across authors, universities, topics, and journals, performs Newman-weighted co-authorship analytics, detects 1,431 research communities, and deploys a **Hybrid AI Collaborator Recommender (Hits@10 = 61.6%)** inside an interactive, zero-setup web dashboard.

---

## 📑 Table of Contents
1. [Semester-by-Semester Workflows](#-semester-by-semester-workflows)
2. [Quick Start: Run the Project in 1 Click](#-quick-start-run-the-project-in-1-click)
3. [System Architecture](#-system-architecture)
4. [Interactive Dashboard Features](#-interactive-dashboard-features)
5. [Summary of Verified Scientific Findings](#-summary-of-verified-scientific-findings)
6. [Repository Structure](#-repository-structure)
7. [Step-by-Step Command Line Reproduction](#-step-by-step-command-line-reproduction)
8. [Optional Neo4j Graph Database Deployment](#-optional-neo4j-graph-database-deployment)
9. [Citations & License](#-citations--license)

---

## 🚀 Semester-by-Semester Workflows

The project strictly fulfills and exceeds the three-semester academic curriculum brief (**Project Title 34**). Detailed, dedicated workflow reports have been prepared for each phase:

| Phase | Milestone Name | What Was Achieved | Detailed Report |
|---|---|---|:---:|
| **Project - I** | **Data Acquisition & Graph Modeling** | • Harvested 5,000 real AI/ML works (2016–2025) from OpenAlex API.<br>• Normalized into 8 relational tables with **100% referential integrity**.<br>• Designed Neo4j Labeled Property Graph (LPG) schema with indexes. | 📄 [PROJECT_1_WORKFLOW.md](PROJECT_1_WORKFLOW.md) |
| **Project - II** | **Graph Analytics & Community Detection** | • Projected Newman-weighted co-authorship graph (22,037 nodes, 221,903 edges).<br>• Extracted Giant Connected Component (67.5% coverage).<br>• Computed PageRank & Betweenness Centrality.<br>• Multi-resolution Louvain community detection ($Q = 0.9261$).<br>• Tracked 10-year longitudinal team size doubling (4.21 $\to$ 9.42 authors). | 📄 [PROJECT_2_WORKFLOW.md](PROJECT_2_WORKFLOW.md) |
| **Project - III** | **AI Recommender & Interactive Web UI** | • Evaluated link prediction on a strict temporal split (Train: 2016–2021 vs. Test: 2022–2025) with zero data leakage.<br>• Developed **Hybrid Recommender** (Adamic-Adar + Topic Cosine: **MRR = 0.3418**, **Hits@10 = 61.6%**).<br>• Built & deployed interactive FastAPI web dashboard with SVG force graph. | 📄 [PROJECT_3_WORKFLOW.md](PROJECT_3_WORKFLOW.md) |

*(For a consolidated audit report of all empirical metrics and findings, see [PROJECT_CONTEXT_AND_RESULTS.md](PROJECT_CONTEXT_AND_RESULTS.md))*.

---

## ⚡ Quick Start: Run the Project in 1 Click

The interactive web dashboard runs completely in-memory on your laptop and **does not require Neo4j or Docker to run**.

### Option A: The 1-Click Way (Windows)
In File Explorer, simply **double-click**:
👉 **`run project file.bat`** *(or `run_dashboard.bat`)*

A console window will launch, start the background server, and automatically open your default browser at:  
👉 **`http://127.0.0.1:8000`**

### Option B: The Command Line Way
Open your PowerShell or Command Prompt in this folder and run:
```powershell
python app.py
```
Then navigate to `http://127.0.0.1:8000` in your web browser.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Data_Acquisition ["1. Data Harvesting (Project - I)"]
        OA["OpenAlex Works API (Subfield 1702: AI)"]
        RAW["data/raw/openalex_raw_5000.json (173.9 MB)"]
        CSV["8 Relational CSV Tables (data/processed/)\n4,989 Works | 22,185 Authors | 2,738 Insts | 519 Topics"]
        OA --> RAW --> CSV
    end

    subgraph Graph_Layer ["2. Dual Graph Representation"]
        LPG["Neo4j Labeled Property Graph (LPG)\n(:Author)-[:AUTHORED]->(:Work)-[:HAS_TOPIC]->(:Topic)"]
        PROJ["Newman Weighted Co-Authorship Projection\n|V| = 22,037 Nodes | |E| = 221,903 Edges\nw(u,v) = Σ 1 / (|Authors| - 1)"]
        CSV --> LPG
        CSV --> PROJ
    end

    subgraph Analytics_Layer ["3. Graph Analytics (Project - II)"]
        GCC["Giant Connected Component\n14,879 Researchers (67.5% Network)"]
        CENT["Centrality Leaderboards\nPageRank (Luke Zettlemoyer) | Betweenness (Alex Davies)"]
        COMM["Multi-Resolution Louvain Communities\nQ = 0.9261 (1,431 Subfield Clusters)"]
        TEMP["10-Year Collaboration Dynamics\nTeam Size: 4.21 -> 9.42 authors (+124%)"]
        PROJ --> GCC & CENT & COMM & TEMP
    end

    subgraph Recommendation_Layer ["4. Prospective Recommender (Project - III)"]
        SPLIT["Strict Temporal Train/Test Split\nTrain: 2016-2021 | Test: 2022-2025"]
        TOPOLOGY["Topological Score (Adamic-Adar)\nHits@1 = 18.2% | Hits@10 = 31.3%"]
        SEMANTIC["Semantic Score (Topic Cosine)\nHits@1 = 10.6% | Hits@10 = 58.2%"]
        HYBRID["Hybrid Recommender\nMRR = 0.3418 | Hits@10 = 61.6% (+39% gain)"]
        SPLIT --> TOPOLOGY & SEMANTIC --> HYBRID
    end

    subgraph UI_Layer ["5. Interactive Web Dashboard"]
        DASH["FastAPI Server (app.py) @ http://127.0.0.1:8000\nAuthor Search | SVG Ego-Network | Explainability | Communities"]
        HYBRID --> DASH
        COMM --> DASH
    end
```

---

## 🖥️ Interactive Dashboard Features

The local web application offers a complete analytical workbench:

1. **Instant Author Search:**  
   Search across 22,185 researchers (e.g. *Luke Zettlemoyer, Demis Hassabis, Yoshua Bengio, Percy Liang*).
2. **Interactive SVG Ego-Network Graph:**  
   Renders an interactive force-directed visualizer:
   - **Green nodes:** Historical verified co-authors (link thickness indicates Newman collaboration strength).
   - **Purple nodes:** AI-recommended future collaborators (dashed links).
3. **Transparent Recommendation Explainability:**  
   Click any recommended researcher to view why they were suggested:
   - **Adamic-Adar Score:** Topological strength (number and rarity of mutual co-authors).
   - **Topic Cosine Similarity:** Shared semantic research keywords.
   - **Hybrid Score:** Combined prospective collaboration potential.
4. **Community Explorer:**  
   Inspect the top 10 Louvain-detected research divisions (NLP/LLMs, Robotics, Medical Imaging, Deep RL, GNNs) with leading scientists and core publishing venues.
5. **Analytical Chart Viewer:**  
   View all 4 generated publication-quality PNG charts directly in your browser.

---

## 📊 Summary of Verified Scientific Findings

### 1. Corpus Statistics (Project - I)
- **Total Publications:** 4,989 unique papers (2016–2025, 500/year impact-stratified).
- **Total Authors:** 22,185 unique researchers (70.3% verified ORCIDs; emails excluded for privacy).
- **Total Institutions:** 2,738 universities & labs (with ROR IDs and ISO country codes).
- **Referential Integrity:** **100.0%** (0 broken foreign keys across 79,307 relationship edges).

### 2. Network Topology & Small-World Structure (Project - II)
- **Active Author Nodes:** 22,037 researchers (148 single-author isolated nodes).
- **Weighted Edges:** 221,903 collaboration partnerships.
- **Giant Connected Component (GCC):** **14,879 researchers (67.5% of the active network)**, resolving fragmentation observed in smaller pilot datasets.
- **Global Transitivity:** $C = 0.7726$, confirming dense triadic closure in research teams.
- **Louvain Modularity:** $Q = 0.9261$ at $\gamma = 1.0$ across 1,431 communities.
- **Top 3 PageRank Prestige:** Luke Zettlemoyer (0.000672), Zhiyuan Liu (0.000596), Seyedali Mirjalili (0.000557).
- **Top 3 Academic Brokers (Betweenness):** Alex Davies (0.1430), Demis Hassabis (0.1210), Samuel Albanie (0.1184).

### 3. 10-Year Collaboration Dynamics (2016–2025)
- **Team Size Expansion:** Mean co-author team size doubled from **4.21 authors/paper in 2016** to **9.42 authors/paper in 2025 (+124%)**, driven by large-scale foundation model consortia.
- **Cross-Institutional Integration:** Publications involving multiple independent institutions increased from **53.9% in 2016** to **72.8% in 2025**.

### 4. Collaborator Recommendation Benchmark (Project - III)
Evaluated across 1,000 deterministic test queries against 100 negative candidate non-collaborators per query:

| Model | Model Class | MRR | Hits@1 | Hits@5 | Hits@10 | Recall@10 |
|---|---|:---:|:---:|:---:|:---:|:---:|
| **Jaccard** | Topological | 0.2311 | 15.8% | 28.8% | 32.8% | 0.3280 |
| **Adamic-Adar** | Topological | 0.2458 | 18.2% | 29.3% | 31.3% | 0.3130 |
| **Topic Cosine** | Semantic Content | 0.2504 | 10.6% | 40.7% | 58.2% | 0.5820 |
| **Hybrid Model** | **Topology + Semantic** | **0.3418** | **22.1%** | **45.9%** | **61.6%** | **0.6160** |

**Why the Hybrid Model Wins:**  
Adamic-Adar achieves high precision for nearby peers, but hits a hard ceiling at Hits@10 = 31.3% because **66.0% of future collaborators share zero mutual co-authors ($d \ge 3$)**. Topic Cosine bridges disconnected subgraphs, allowing the Hybrid model to achieve a **+39.1% gain in MRR** over pure topology.

---

## 📂 Repository Structure

```
├── app.py                                # Root entrypoint for the FastAPI web server
├── run_dashboard.py                      # Smart launcher: checks open ports & launches browser
├── run project file.bat                  # 1-Click Windows launcher (or run_dashboard.bat)
├── PROJECT_1_WORKFLOW.md                 # Detailed Project-I report (Data extraction & schema)
├── PROJECT_2_WORKFLOW.md                 # Detailed Project-II report (Topology, PageRank, Louvain)
├── PROJECT_3_WORKFLOW.md                 # Detailed Project-III report (Recommender & web UI)
├── PROJECT_CONTEXT_AND_RESULTS.md        # Comprehensive academic audit & empirical metrics
├── README.md                             # Main repository documentation
├── requirements.txt                      # Dependencies (networkx, scikit-learn, fastapi, uvicorn...)
├── docker-compose.yml                    # Turnkey local Neo4j 5.x container configuration
│
├── data/
│   ├── raw/
│   │   ├── openalex_raw_5000.json        # 5,000 raw OpenAlex API records (173.9 MB, 2016-2025)
│   │   ├── openalex_raw_5000.json.gz     # Compressed raw corpus archive (21.6 MB)
│   │   └── openalex_collection_log.json  # Ingestion logs & query provenance
│   ├── processed/                        # 8 normalized relational CSV tables
│   │   ├── works.csv (4,989 rows)        # Unique research publications
│   │   ├── authors.csv (22,185 rows)     # Unique researchers (emails stripped, ORCIDs kept)
│   │   ├── institutions.csv (2,738 rows) # Universities and research labs with ROR IDs
│   │   ├── venues.csv (904 rows)         # Journals and conferences with ISSNs
│   │   ├── topics.csv (519 rows)         # OpenAlex canonical research topics
│   │   ├── authorships.csv (30,930 rows) # Author-paper contribution edges
│   │   ├── affiliations.csv (33,410 rows)# Author-institution affiliation edges
│   │   ├── work_topics.csv (14,967 rows) # Paper-topic classification edges
│   │   ├── coauthorship_edges.csv        # 221,903 Newman-weighted collaboration edges
│   │   ├── coauthorship_nodes.csv        # 22,037 active author nodes
│   │   ├── project_ii_results.json       # Graph metrics, PageRank rankings, Louvain clusters
│   │   └── project_iii_recommendation_results.json # Link prediction benchmark metrics
│   └── graph_ready/                      # Synced CSV files formatted for Neo4j LOAD CSV
│
├── src/
│   ├── harvest/
│   │   └── collect_openalex_corpus.py    # Stratified harvester for OpenAlex API
│   ├── preprocess/
│   │   └── process_openalex_5000.py      # Relational normalizer & inverted-index abstract rebuilder
│   ├── audit/
│   │   └── audit_project_i_quality.py    # Integrity auditor (0 broken foreign keys)
│   ├── validate_project_1.py             # Master validation test harness
│   ├── graph/
│   │   ├── build_coauthorship_graph.py   # Newman-weighted collaboration edge builder
│   │   └── project_ii_network_analysis.py# Topology, PageRank, Louvain modularity & figures
│   ├── recommendation/
│   │   └── collaborator_recommender.py   # Strict temporal split link prediction engine
│   └── dashboard/
│       ├── app.py                        # FastAPI backend server with embedded responsive UI
│       └── test_dashboard.py             # Automated endpoint test suite
│
├── neo4j/
│   ├── schema.cypher                     # Constraints and B-tree indexes for Neo4j 5.x
│   ├── load_data.cypher                  # Idempotent LOAD CSV import script
│   └── sample_queries.cypher             # Analytical Cypher queries for Neo4j Browser
│
└── docs/
    ├── final_project_report.md           # Full academic thesis report
    ├── final_report_and_presentation_outline.md # Slide-by-slide viva presentation outline
    ├── data_dictionary.md                # Data dictionary for all table columns
    ├── graph_schema.md                   # Heterogeneous Graph Schema definitions
    └── figures/                          # 4 publication-quality PNG charts
        ├── fig1_degree_distribution.png
        ├── fig2_community_sizes_and_topics.png
        ├── fig3_temporal_collaboration_trends.png
        └── fig4_top_centrality_researchers.png
```

---

## 🔬 Step-by-Step Command Line Reproduction

If you wish to re-run the research pipeline from scratch:

### 1. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 2. Verify Data Integrity & Quality (Project - I)
```powershell
python src/audit/audit_project_i_quality.py
python src/validate_project_1.py
```
*Confirms 100% referential integrity (0 orphan edges) across all 31,335 entity nodes and 79,307 relationship edges.*

### 3. Run Network Analytics & Figure Generation (Project - II)
```powershell
python src/graph/project_ii_network_analysis.py
```
*Computes PageRank, Betweenness Centrality on GCC, multi-resolution Louvain modularity ($Q = 0.9261$), and outputs 4 publication figures into `docs/figures/`.*

### 4. Run Collaborator Recommendation Evaluation (Project - III)
```powershell
python src/recommendation/collaborator_recommender.py
```
*Executes candidate ranking across 1,000 queries, validating the Hybrid model at **MRR = 0.3418 and Hits@10 = 61.6%**.*

### 5. Launch the Web Dashboard
```powershell
python app.py
```
*Opens interactive UI at `http://127.0.0.1:8000`.*

---

## 🗄️ Optional Neo4j Graph Database Deployment

The Python analysis scripts and web dashboard run **100% independently in-memory**. However, if you or your evaluator wish to explore the graph in Neo4j Browser:

1. **Start Neo4j with Docker:**
   ```powershell
   docker compose up -d
   ```
2. **Access Neo4j Browser:**  
   Open `http://localhost:7474` (Username: `neo4j`, Password: `password123`).
3. **Execute Ingestion Scripts:**
   - Run [neo4j/schema.cypher](neo4j/schema.cypher) to create constraints and indexes.
   - Run [neo4j/load_data.cypher](neo4j/load_data.cypher) to import the relational CSVs.
4. **Run Analytical Cypher Queries:**  
   Sample queries are available in [neo4j/sample_queries.cypher](neo4j/sample_queries.cypher).

---

## 📚 Citations & Literature Attribution

1. **Newman, M. E. J. (2001).** *Scientific collaboration networks. II. Shortest paths, weighted networks, and centrality.* Physical Review E, 64(1), 016132.
2. **Newman, M. E. J. (2004).** *Coauthorship networks and patterns of scientific collaboration.* PNAS, 101(suppl_1), 5200–5205.
3. **Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008).** *Fast unfolding of communities in large networks.* Journal of Statistical Mechanics, 2008(10), P10008.
4. **Traag, V. A., Waltman, L., & van Eck, N. J. (2019).** *From Louvain to Leiden: guaranteeing well-connected communities.* Scientific Reports, 9(1), 5233.
5. **Liben-Nowell, D., & Kleinberg, J. (2007).** *The link-prediction problem for social networks.* JASIST, 58(7), 1019–1031.
6. **Priem, J., Piwowar, H., & Orr, R. (2022).** *OpenAlex: A fully-open index of scholarly works, authors, venues, institutions, and concepts.* arXiv:2205.01833.

---

## 📜 License & Privacy Terms

- **Source Metadata:** Extracted from the official OpenAlex API under the **Creative Commons CC0 1.0 Universal Public Domain Dedication**.
- **Privacy Compliance:** Author email addresses have been permanently excluded from all tables and API responses to enforce responsible privacy standards. Canonical ORCID, ROR, and OpenAlex persistent identifiers are preserved throughout.
