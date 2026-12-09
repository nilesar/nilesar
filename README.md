<div align="center">

<a href="https://github.com/SilentCoderNil">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=780&lines=Hi%2C+I'm+Nilendu+Adhikary+%E2%80%94+CSE+%40+IIT+(BHU)+Varanasi;Building+Distributed+Systems+%26+Graph+Engines+(Go+%7C+C%2B%2B20);Empirical+ML+%26+Multimodal+Research+(ACM+ICMI+%7C+ACL+LT-EDI);Learning+Systems+%26+Algorithms+from+First+Principles" alt="Typing SVG" />
</a>

<p align="center">
  <a href="https://linkedin.com/in/nilendu-adhikary"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/scholar?q=%22Nilendu+Adhikary%22"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://codeforces.com/profile/nilesar"><img src="https://img.shields.io/badge/Codeforces_Expert_(1715)-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"/></a>
  <a href="mailto:adhikarynilendu73@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

</div>

---

### `whoami`

```yaml
name: Nilendu Adhikary
education: Integrated Dual Degree (B.Tech + M.Tech), CSE @ IIT (BHU) Varanasi (CPI: 8.41/10)
focus:
  - Distributed Storage & Concurrent Graph Engines (Go, C++20)
  - Empirical Security, Data Pipelines & Reproducible Analysis (Python)
  - Multimodal ML, Graph Reasoning & Low-Resource IR (PyTorch)
philosophy: "Build it from scratch first — LSM-trees, HNSW, graph stores, transformers — then scale it."
currently:
  building: "MeshGraph (MemoryStore) — Concurrent in-memory property graph engine in Go"
  studying: "Designing Data-Intensive Applications (Kleppmann) & Distributed Computing"
```

---

### Engineering & Research Timeline

| Period | Milestone | Focus & Key Outcome |
| :--- | :--- | :--- |
| **Nov 2026 – Present** | **[MemoryStore (MeshGraph)](https://github.com/SilentCoderNil/meshgraph)** *(Go)* | Thread-safe in-memory property graph engine (`sync.RWMutex`, adjacency indexing, BFS/DFS, defensive cloning, cascading deletes, verified with `go test -race`). |
| **Nov 2026** | **Sentinel MLOps Copilot** *(Python)* | Local root-cause analysis pipeline combining KS-test/PSI drift detection, MLflow, self-healing SQLite agent, and Hybrid RAG (Qdrant + BM25 RRF). |
| **Oct 2026 – Nov 2026** | **CRAFT-IR & DeepJSCC-RL** *(Research)* | Code-mixed Benglish retrieval pipeline (ColBERT MaxSim + LambdaMART) and RL-powered wavelet semantic communication (35.06 dB AWGN PSNR). |
| **May 2026 – Oct 2026** | **Published at ACL LT-EDI & ACM ICMI 2026** | Two peer-reviewed papers on bias-aware RAG generation (`JustGen`) and GATv2 graph reasoning for multimodal memes (`GraphFusion`). |
| **Jan 2026 – Jun 2026** | **AetherDB** *(C++20, from scratch)* | ~1,800-LOC dependency-free distributed KV & vector DB: LSM-tree, CRC32 WAL, Bloom filters, consistent hashing (64 vnodes), N=3/W=2/R=2 quorum + HLCs. |
| **Dec 2025 – May 2026** | **AdaptANN** *(C++20, from scratch)* | HNSW vector search with 64B-aligned arena allocator, AVX2/FMA kernels (2.6x speedup), and UCB1 contextual bandit (-25% latency @ equal recall@10). |
| **2024 – 2025** | **Foundations & Community** | 10.0 SPI branch change to CSE • Codeforces Expert (1715) • Shipped Kids Magazine Android App on Google Play • Volunteer @ FIRE 2025. |

---

### Tech Stack & Built-In Skills

<div align="center">

**Systems, Languages & Backend**  
<img src="https://skillicons.dev/icons?i=cpp,go,py,c,js,sqlite,mysql,mongodb,fastapi,flask,django" alt="Systems & Languages" />

**ML, Data & Developer Infrastructure**  
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,git,github,githubactions,docker,linux,react,flutter,latex" alt="ML & Infra" />

</div>

<details>
<summary><b>View Detailed Technical Breakdown</b></summary>
<br/>

| Domain | Core Technologies & Techniques |
| :--- | :--- |
| **Systems & Storage** | C++20, Go, C, LSM-Trees, WAL + CRC32, SSTables, Bloom Filters, Consistent Hashing, Quorum Replication, HLCs, `sync.RWMutex`, TCP RPC |
| **Graphs & Algorithms** | Property Graph Indexing, HNSW, GATv2 / PyTorch Geometric, BFS/DFS, Tarjan's, DSU, MST, Tree DP, Graph Analysis |
| **Data & ML Pipelines** | Python, Pandas, NumPy, PyTorch, scikit-learn, FAISS, Qdrant, MLflow, Statistical Drift Testing (KS-test, PSI), LightGBM, LangGraph |
| **Tooling & Workflows** | Git, GitHub Actions, Docker, Linux/CLI, SQLite, REST APIs (FastAPI/Flask), LaTeX |

</details>

---

### Systems Study & First-Principles Reading Shelf

I treat textbooks and papers as build specs—implementing core concepts from scratch as I study them:

| Book / Topic | Status | Core Concepts Studied | Applied Directly In |
| :--- | :---: | :--- | :--- |
| ***Designing Data-Intensive Applications*** — Martin Kleppmann | ![Active](https://img.shields.io/badge/Deep_Study-0EA5E9?style=flat-square) | Storage engines (LSM vs B-Tree), Replication & Quorums, Logical Clocks, Consistency, Partitioning | **`AetherDB`** (WAL, SSTables, N=3/W=2/R=2, HLC, read repair) |
| ***Distributed Computing*** *(Principles, Algorithms & Systems)* | ![Active](https://img.shields.io/badge/Deep_Study-0EA5E9?style=flat-square) | Failure detectors, Consensus, Vector/Hybrid Clocks, Fault tolerance, Concurrency invariants | **`AetherDB`** & **`MemoryStore`** (chaos & race-detector testing) |
| **Compiler Design** *(LALR(1) & SDT)* | ![Done](https://img.shields.io/badge/Implemented-10B981?style=flat-square) | Lexical/Syntax analysis, LALR(1) parsing, Intermediate codegen, Stack/Heap runtime | Custom C/Yacc SDT parser for 3D row-major array addressing |
| **Stochastic Processes & Statistical Analysis** | ![Active](https://img.shields.io/badge/Studying-8B5CF6?style=flat-square) | Discrete/Continuous Markov chains, Renewal & Branching processes, Distribution shift | **`Sentinel MLOps`** (KS-test, PSI) & **`AdaptANN`** (UCB1 bandit) |
| **Deep Learning from Scratch** | ![Ongoing](https://img.shields.io/badge/Ongoing-F59E0B?style=flat-square) | Manual backprop, Tokenizers, Inverted dropout, Contrastive loss, Sinkhorn OT, Transformers | **`GraphFusion`**, **`JustGen`**, & NumPy/PyTorch scratch builds |

---

### Featured Systems & Publications

<table>
<tr>
<td width="50%" valign="top">

#### [`MemoryStore (MeshGraph)`](https://github.com/SilentCoderNil/meshgraph) — Go
Concurrent in-memory property graph engine guarded by `sync.RWMutex` with adjacency indexing, BFS/DFS traversals, monotonic versioning, defensive cloning, cascading deletes, and full `go test -race` compliance.

#### `AetherDB` — C++20
~1,800-LOC dependency-free Dynamo-style distributed KV & vector database with LSM-tree, Bloom filters (124/124 absent-key rejections), consistent-hash ring, and self-healing quorum read repair verified via chaos tests.

</td>
<td width="50%" valign="top">

#### `AdaptANN` — C++20
From-scratch HNSW vector engine with a 64B-aligned arena allocator (524 B/vec), AVX2/FMA kernels (2.6x faster than scalar), and a UCB1 contextual bandit cutting latency by ~25% at equal recall@10.

#### Peer-Reviewed Publications (2026)
- **ACM ICMI 2026** — *GraphFusion*: GATv2 graph reasoning & contradiction-aware fusion for multimodal hateful meme understanding.
- **ACL Workshop LT-EDI 2026** — *JustGen*: Multilingual RAG pipeline for controlled, bias-aware inclusive language generation.

</td>
</tr>
</table>

---

### Live Activity & Contribution Graph

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SilentCoderNil/SilentCoderNil/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SilentCoderNil/SilentCoderNil/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/SilentCoderNil/SilentCoderNil/output/github-contribution-grid-snake-dark.svg" />
</picture>

<br/>

<a href="https://github.com/SilentCoderNil">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=SilentCoderNil&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SilentCoderNil&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Top Languages" />
</a>

<br/>

<a href="https://github.com/SilentCoderNil">
  <img src="https://streak-stats.demolab.com?user=SilentCoderNil&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak" />
</a>

</div>
