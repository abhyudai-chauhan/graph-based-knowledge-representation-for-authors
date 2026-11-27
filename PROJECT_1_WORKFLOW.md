# Project - I Workflow: Data Acquisition, Preprocessing & Graph Schema Design

**Project Title:** Graph-Based Knowledge Graph for Research Collaboration Analysis  
**Phase:** Project - I (Foundation & Graph Construction)  
**Author & Maintainer:** Abhyudai Chauhan (`abhyudai.cse.dev@gmail.com`)  
**Status:** Completed & Validated (100% Referential Integrity, 0 Orphan Records)

---

## 1. Executive Summary & Objective

The primary objective of **Project - I** is to solve the foundational data engineering challenge:
1. Transition from fragmented bibliographic data to a unified scholarly database.
2. Extract research entities (Papers, Authors, Institutions, Venues, Topics) and their relational connections.
3. Eliminate duplicate entities, normalize identifiers, and enforce strict privacy (zero email exposure).
4. Construct an **Enterprise Labeled Property Graph (LPG)** database schema in **Neo4j 5.x** with constraints and indexes ready for analytical traversal.

```
                     ┌───────────────────────────────────────────────┐
                     │          OpenAlex Works API (v1)             │
                     │  - Subfield: 1702 (Artificial Intelligence)   │
                     │  - Window: 2016–2025 (500 works/year)         │
                     └───────────────────────┬───────────────────────┘
                                             │ HTTP REST Ingestion
                                             ▼
                     ┌───────────────────────────────────────────────┐
                     │ data/raw/openalex_raw_5000.json (173.9 MB)    │
                     │  - 5,000 raw JSON objects with full metadata  │
                     └───────────────────────┬───────────────────────┘
                                             │ Relational Normalization
                                             ▼
                     ┌───────────────────────────────────────────────┐
                     │ Normalized Relational Tables (data/processed/)│
                     │  - works.csv (4,989 rows)                     │
                     │  - authors.csv (22,185 rows)                  │
                     │  - institutions.csv (2,738 rows)              │
                     │  - venues.csv (904 rows)                      │
                     │  - topics.csv (519 rows)                      │
                     │  - authorships.csv (30,930 edges)             │
                     │  - affiliations.csv (33,410 edges)            │
                     │  - work_topics.csv (14,967 edges)             │
                     └───────────────────────┬───────────────────────┘
                                             │ LOAD CSV Ingestion
                                             ▼
                     ┌───────────────────────────────────────────────┐
                     │ Neo4j 5.x Labeled Property Graph (LPG)        │
                     │  - Node Constraints & B-tree Range Indexes   │
                     │  - 31,335 Nodes | 79,307 Directed Edges       │
                     └───────────────────────────────────────────────┘
```

---

## 2. Data Extraction: Where and How the Data Was Extracted

### 2.1 Why OpenAlex Was Selected (Over Legacy DBLP / CrossRef Scrapes)
In our initial pilot study, we evaluated the DBLP Discovery Dataset (D3). However, an empirical audit revealed severe limitations:
- **Domain Dilution:** 52% of papers were non-AI/ML false positives.
- **Temporal Truncation:** Data collection ceased abruptly in 2021.
- **Identifier Fragmentation:** Lack of persistent institution identifiers (ROR) and author ORCIDs.

To provide a modern, production-grade dataset, we extracted directly from **OpenAlex**:
- OpenAlex is a fully open bibliographic catalog aggregating **CrossRef, ORCID, ROR (Research Organization Registry), PubMed, and institutional repositories**.
- Released globally under **Creative Commons CC0 1.0 Universal** (Public Domain), enabling unrestricted academic research.

### 2.2 Extraction Parameters & Harvester Implementation
Extraction was automated via `src/harvest/collect_openalex_corpus.py`:
- **API Endpoint:** `https://api.openalex.org/works`
- **Disciplinary Filter:** `primary_topic.subfield.id:1702` (*Artificial Intelligence*).
- **Time Window:** 2016 through 2025 inclusive (10 consecutive calendar years).
- **Sampling Frame:** Deterministic year-stratified sampling: exactly 500 top-impact works harvested per calendar year, ranked by global citation count (`sort=cited_by_count:desc`).
- **Publication Types:** Peer-reviewed journal articles, conference proceedings, and scholarly book chapters (`type:article|conference-paper|book-chapter`).
- **Quality Filters:** Excluded retracted works (`is_retracted:false`) and paratext (`is_paratext:false`).
- **Polite Rate Limiting:** 120 ms sleep between pagination requests adhering to OpenAlex API guidelines.
- **Raw Storage:** Saved as [data/raw/openalex_raw_5000.json](file:///c:/Users/abhyu/Desktop/BIT%20PROJECT%20ABHYUDAI/graph-based-knowledge-representation-for-authors/data/raw/openalex_raw_5000.json) (173.9 MB, 5,000 records).

---

## 3. Data Preprocessing & Relational Entity Normalization

The raw corpus was processed via `src/preprocess/process_openalex_5000.py` into 8 clean, normalized CSV tables:

### 3.1 Key Preprocessing Steps
1. **Identifier Normalization:**  
   OpenAlex URIs (`https://openalex.org/W2282821441`) are stripped into clean canonical keys (`W2282821441`).
2. **DOI Sanitization:**  
   URLs (`https://doi.org/...`) are cleaned to lowercase raw DOIs (`10.1145/2939672.2939778`).
3. **De-duplication:**  
   11 cross-year duplicate papers were detected and resolved, yielding **4,989 unique works**.
4. **Abstract Reconstruction:**  
   OpenAlex stores abstracts as inverted index dictionaries to save space. We implemented an inverted-index token re-assembler to reconstruct coherent prose abstracts.
5. **Responsible Privacy Protection:**  
   All author email addresses were permanently excluded from tabular outputs to ensure strict privacy adherence.
6. **Persistent Linkage:**  
   70.3% of authors have verified ORCID URIs; institutions preserve canonical ROR IDs and ISO alpha-2 country codes.

### 3.2 Extracted Entity & Relationship Counts (`data/processed/`)
| File Name | Schema Entity / Edge | Rows | Uniqueness / Quality |
|---|---|:---:|---|
| `works.csv` | Publications / Papers | **4,989** | 100% Unique PK (`paper_id`) |
| `authors.csv` | Researchers / Authors | **22,185** | 100% Unique PK (`author_id`) |
| `institutions.csv` | Universities & Labs | **2,738** | 100% Unique PK (`institution_id`) |
| `venues.csv` | Journals & Conferences | **904** | 100% Unique PK (`venue_id`) |
| `topics.csv` | Canonical Research Concepts | **519** | 100% Unique PK (`topic_id`) |
| `authorships.csv` | `(:Author)-[:AUTHORED]->(:Work)` | **30,930** | Zero broken foreign keys |
| `affiliations.csv` | `(:Author)-[:AFFILIATED_WITH]->(:Inst)` | **33,410** | Zero broken foreign keys |
| `work_topics.csv` | `(:Work)-[:HAS_TOPIC]->(:Topic)` | **14,967** | Zero broken foreign keys |

---

## 4. Graphical Schema Implementation in Neo4j

### 4.1 Heterogeneous Knowledge Graph Ontology (LPG)

```mermaid
classDiagram
    direction LR
    class Work {
        string paper_id PK
        string doi
        string title
        int publication_year
        int citation_count
        string type
        string abstract
    }
    class Author {
        string author_id PK
        string name
        string orcid
    }
    class Institution {
        string institution_id PK
        string name
        string country_code
        string ror
        string type
    }
    class Venue {
        string venue_id PK
        string name
        string type
        string issn
        string publisher
    }
    class Topic {
        string topic_id PK
        string name
        string subfield
        string field
        string domain
    }

    Author --> Work : AUTHORED
    Author --> Institution : AFFILIATED_WITH
    Work --> Venue : PUBLISHED_IN
    Work --> Topic : HAS_TOPIC
```

### 4.2 Constraints and Indexes (`neo4j/schema.cypher`)
Before loading data, we enforce schema integrity and fast lookup indexing:

```cypher
// 1. Primary Key Uniqueness Constraints
CREATE CONSTRAINT unique_paper_id IF NOT EXISTS FOR (p:Paper) REQUIRE p.paper_id IS UNIQUE;
CREATE CONSTRAINT unique_author_id IF NOT EXISTS FOR (a:Author) REQUIRE a.author_id IS UNIQUE;
CREATE CONSTRAINT unique_institution_id IF NOT EXISTS FOR (i:Institution) REQUIRE i.institution_id IS UNIQUE;
CREATE CONSTRAINT unique_venue_id IF NOT EXISTS FOR (v:Venue) REQUIRE v.venue_id IS UNIQUE;
CREATE CONSTRAINT unique_topic_id IF NOT EXISTS FOR (t:Topic) REQUIRE t.topic_id IS UNIQUE;

// 2. Query Optimization Indexes
CREATE INDEX index_author_name IF NOT EXISTS FOR (a:Author) ON (a.name);
CREATE INDEX index_author_orcid IF NOT EXISTS FOR (a:Author) ON (a.orcid);
CREATE INDEX index_paper_year IF NOT EXISTS FOR (p:Paper) ON (p.publication_year);
CREATE INDEX index_paper_citations IF NOT EXISTS FOR (p:Paper) ON (p.citation_count);
CREATE INDEX index_inst_country IF NOT EXISTS FOR (i:Institution) ON (i.country_code);
CREATE INDEX index_topic_name IF NOT EXISTS FOR (t:Topic) ON (t.name);
```

### 4.3 Idempotent Data Ingestion (`neo4j/load_data.cypher`)
Data is ingested using transactional, idempotent `LOAD CSV` commands with `MERGE`:

```cypher
// Ingest Publications
LOAD CSV WITH HEADERS FROM 'file:///works.csv' AS row
MERGE (p:Paper {paper_id: row.paper_id})
ON CREATE SET 
    p.doi = row.doi,
    p.title = row.title,
    p.publication_year = toInteger(row.publication_year),
    p.citation_count = toInteger(row.citation_count),
    p.type = row.type,
    p.abstract = row.abstract;

// Ingest Authors
LOAD CSV WITH HEADERS FROM 'file:///authors.csv' AS row
MERGE (a:Author {author_id: row.author_id})
ON CREATE SET a.name = row.name, a.orcid = row.orcid;

// Ingest Authorship Relationships
LOAD CSV WITH HEADERS FROM 'file:///authorships.csv' AS row
MATCH (a:Author {author_id: row.author_id})
MATCH (p:Paper {paper_id: row.paper_id})
MERGE (a)-[:AUTHORED {author_position: row.author_position}]->(p);

// Ingest Affiliations
LOAD CSV WITH HEADERS FROM 'file:///affiliations.csv' AS row
MATCH (a:Author {author_id: row.author_id})
MATCH (i:Institution {institution_id: row.institution_id})
MERGE (a)-[:AFFILIATED_WITH]->(i);

// Ingest Paper-Topic Classifications
LOAD CSV WITH HEADERS FROM 'file:///work_topics.csv' AS row
MATCH (p:Paper {paper_id: row.paper_id})
MATCH (t:Topic {topic_id: row.topic_id})
MERGE (p)-[:HAS_TOPIC {score: toFloat(row.score)}]->(t);
```

---

## 5. Verification & Automated Quality Audit

To guarantee 100% academic reliability, two automated test suites were developed and executed:

### Test 1: Referential Integrity & Thematic Quality Audit
```powershell
python src/audit/audit_project_i_quality.py
```
**Results:**
- Primary Key Uniqueness: **100.0%** (0 duplicate keys across 31,335 total entities).
- Foreign Key Orphans: **0 broken links** in `authorships.csv`, `affiliations.csv`, and `work_topics.csv`.
- AI/ML Thematic Precision: **100.0%** across stratified samples.

### Test 2: Master Validation Suite
```powershell
python src/validate_project_1.py
```
**Results:**
```text
>>> ALL PROJECT - I VALIDATION CHECKS PASSED PERFECTLY (100% COMPLETE & CLEAN) <<<
Total Unique Entity Nodes: 31,335
Total Relationship Edges : 79,307
```

---

## 6. How to Run Project - I Locally

1. **Decompress raw corpus snapshot (if starting from git clone):**
   ```powershell
   python -c "import gzip, shutil; shutil.copyfileobj(gzip.open('data/raw/openalex_raw_5000.json.gz', 'rb'), open('data/raw/openalex_raw_5000.json', 'wb'))"
   ```
2. **Re-generate relational tables:**
   ```powershell
   python src/preprocess/process_openalex_5000.py
   ```
3. **Execute quality verification:**
   ```powershell
   python src/validate_project_1.py
   ```
4. **(Optional) Load into Neo4j with Docker:**
   ```powershell
   docker compose up -d
   # Open http://localhost:7474 and execute neo4j/schema.cypher followed by neo4j/load_data.cypher
   ```
