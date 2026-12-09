<div align="center">

# Hi there, I'm Aakash S S 👋

### Machine Learning & MLOps Engineer · LLM Tooling Maintainer · Open-Source Contributor

**B.Tech CSE (AI & Data Science) · Vel Tech, Chennai**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aakash-s-s-88b91a301)
&nbsp;&nbsp;
[![Portfolio](https://img.shields.io/badge/Portfolio-0A101F?style=for-the-badge&logo=vercel&logoColor=white)](https://aakash1552005.github.io/)
&nbsp;&nbsp;
[![Gmail](https://img.shields.io/badge/Gmail-0A101F?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:aakash1552005@gmail.com)
</div>

---

## 🧑‍💻 About Me

- 🎓 Final-year **CSE (AI & Data Science)** student at **Vel Tech, Chennai**, focused on **production ML pipelines, MLOps, LLM tooling, and full-stack AI systems**.
- 📼 **Author & Maintainer of [`rerunner`](https://github.com/aakash1552005/rerunner)** ([PyPI v0.3.9](https://pypi.org/project/rerunner/) · [GitHub Marketplace](https://github.com/marketplace/actions/rerunner-ci-replay-cost-reporter)) — Deterministic record-and-replay flight recorder for LLMs & AI agents (`$0` offline CI replay).
- 🌐 **Open Source (13 Merged Upstream PRs)**: **`kedro-plugins`** (10 merged: [#1566](https://github.com/kedro-org/kedro-plugins/pull/1566), [#1564](https://github.com/kedro-org/kedro-plugins/pull/1564), [#1561](https://github.com/kedro-org/kedro-plugins/pull/1561), [#1560](https://github.com/kedro-org/kedro-plugins/pull/1560), [#1546](https://github.com/kedro-org/kedro-plugins/pull/1546), [#1543](https://github.com/kedro-org/kedro-plugins/pull/1543), [#1539](https://github.com/kedro-org/kedro-plugins/pull/1539), [#1538](https://github.com/kedro-org/kedro-plugins/pull/1538), [#1536](https://github.com/kedro-org/kedro-plugins/pull/1536), [#1532](https://github.com/kedro-org/kedro-plugins/pull/1532)) · **`sktime`** (2 merged: [#11701](https://github.com/sktime/sktime/pull/11701), [#11445](https://github.com/sktime/sktime/pull/11445)) · **`zenml`** (1 merged: [#5432](https://github.com/zenml-io/zenml/pull/5432)) · **`litellm`** (credited in merged [#55158](https://github.com/BerriAI/litellm/pull/55158)).
  - *Also actively contributing and reviewing PRs across* `strawberry-graphql`, `morluto/rea`, `Arize-ai/phoenix`, `huggingface/datasets`, `ag2ai/ag2`, `kedro-viz`, `cleanlab`, `Flagsmith`, `cognee`, `mteb`, `pipeshub-ai`, and `corsair` *(details below)*.
- 🏆 **Kaggle Spaceship Titanic**: **Ranked 314 / 2,432 (Top 13% globally)** with a **0.8094 test score** using 5-Fold Stratified LightGBM + CatBoost ensembling.
- 🚀 **IEEE Publication (ICACT 2026)**: Published *"Smart Public Nutrition Deficiency Tracking System: A Cloud-Based AI Platform for Child Malnutrition Surveillance"* ([IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11748707) · [DOI](https://doi.org/10.1109/ICACT70625.2026.11748707)) — soft-voting ensemble reaching 86.4% risk accuracy (70% high-risk recall), load-tested at 500 req/s with 0% failures.
- 📜 **Certifications**: Databricks *Generative AI Fundamentals* · Microsoft *Azure AI & Power BI Data Analysis* · RapidMiner (Altair) *Data Engineering Master*.
- 📍 Chennai, India · 📬 `aakash1552005@gmail.com`

---

## 📦 Featured Project: `rerunner` (v0.3.9)

<div align="center">

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Rerunner_CI_Action-blue?style=flat-square&logo=github-actions&logoColor=white)](https://github.com/marketplace/actions/rerunner-ci-replay-cost-reporter)
[![PyPI Version](https://img.shields.io/pypi/v/rerunner?style=flat-square&color=blue&logo=pypi&logoColor=white)](https://pypi.org/project/rerunner/)
[![Release](https://img.shields.io/github/v/release/aakash1552005/rerunner?style=flat-square&color=blue)](https://github.com/aakash1552005/rerunner/releases)
[![Docs](https://img.shields.io/badge/docs-mkdocs--material-526CFE?style=flat-square)](https://aakash1552005.github.io/rerunner/)
[![License](https://img.shields.io/github/license/aakash1552005/rerunner?style=flat-square&color=green)](https://github.com/aakash1552005/rerunner/blob/main/LICENSE)
[![Python Versions](https://img.shields.io/pypi/pyversions/rerunner?style=flat-square)](https://pypi.org/project/rerunner/)

</div>

> **[rerunner](https://github.com/aakash1552005/rerunner)** records external AI/LLM and MCP interactions into deterministic cassettes for `$0` offline CI replay, cost-regression gating, and time-travel debugging.

- ⚡ **Zero-Token CI Replay & Proxy**: 1-line wrappers (`OpenAI`, `Anthropic`, `Groq`, `Mistral`, `httpx`, `requests`, `aiohttp`) plus a cross-language `rerunner serve` HTTP/SSE proxy for Python, TypeScript, Go, and Rust agents.
- 🧠 **AI-Agent-Native MCP, Fuzzing & TUI**: Built-in `rerunner mcp` server, deterministic `rerunner fuzz` fault injection (`rate-limit`, `context-spill`, `corrupt-json`, `stream-abort`), `rerunner setup` (Claude Code, Cursor, Codex, Windsurf, Cline), interactive `rerunner tui`, and `rerunner doctor`.
- 💰 **Cost, Caching & Parallel CI**: Model-aware USD/token accounting (including OpenAI Responses API SSE & Anthropic prompt-caching), `pytest-xdist` shard merging, and sticky PR cost reports.
- 🛡️ **Enterprise Security & Cloud Storage**: Format-preserving PII pseudonymization, SHA-256 / HMAC / Ed25519 + Merkle integrity signing, and cached S3 / GCS / Azure Blob backends.

```bash
pip install rerunner && rerunner setup --clients claude,cursor,codex,windsurf,cline
```

---

## 🌐 Merged Upstream Contributions

| Project | Merged | Highlights |
| :--- | :---: | :--- |
| **[`kedro-org/kedro-plugins`](https://github.com/kedro-org/kedro-plugins)** | **10 PRs** | ASV benchmark CI ([#1566](https://github.com/kedro-org/kedro-plugins/pull/1566)), lazy `IncrementalDataset` ([#1560](https://github.com/kedro-org/kedro-plugins/pull/1560)), `GeneratorVideo` ([#1561](https://github.com/kedro-org/kedro-plugins/pull/1561)), `os.PathLike` support ([#1546](https://github.com/kedro-org/kedro-plugins/pull/1546), [#1532](https://github.com/kedro-org/kedro-plugins/pull/1532)), `calamine` Excel loader ([#1539](https://github.com/kedro-org/kedro-plugins/pull/1539)), and dataset/docs fixes ([#1564](https://github.com/kedro-org/kedro-plugins/pull/1564), [#1543](https://github.com/kedro-org/kedro-plugins/pull/1543), [#1538](https://github.com/kedro-org/kedro-plugins/pull/1538), [#1536](https://github.com/kedro-org/kedro-plugins/pull/1536)). |
| **[`sktime/sktime`](https://github.com/sktime/sktime)** | **2 PRs** | NaN/Inf detection in global pooling forecasters ([#11701](https://github.com/sktime/sktime/pull/11701)) & forecasting horizon API modernization ([#11445](https://github.com/sktime/sktime/pull/11445)). |
| **[`zenml-io/zenml`](https://github.com/zenml-io/zenml)** | **1 PR** | Copilot CLI skill YAML quoting fix ([#5432](https://github.com/zenml-io/zenml/pull/5432)). |
| **[`BerriAI/litellm`](https://github.com/BerriAI/litellm)** | **Credited Fix** | `/v1/completions` `extra_body` forwarding ([#55158](https://github.com/BerriAI/litellm/pull/55158)). |

<details>
<summary><strong>Active Open PRs & Code Reviews (34 Open PRs)</strong></summary>

| Project | Open PRs | Focus Areas |
| :--- | :---: | :--- |
| **[`strawberry-graphql/strawberry`](https://github.com/strawberry-graphql/strawberry)** | **9** | `@oneOf` fragment/variable validation ([#4862](https://github.com/strawberry-graphql/strawberry/pull/4862)), shared codegen fragments ([#4854](https://github.com/strawberry-graphql/strawberry/pull/4854)), deterministic sort ([#4853](https://github.com/strawberry-graphql/strawberry/pull/4853)), generic subclass `TypeVar`s ([#4852](https://github.com/strawberry-graphql/strawberry/pull/4852)), scalar mapping ([#4851](https://github.com/strawberry-graphql/strawberry/pull/4851)), docstrings ([#4850](https://github.com/strawberry-graphql/strawberry/pull/4850)), OTel filter ([#4849](https://github.com/strawberry-graphql/strawberry/pull/4849)), WS validation ([#4848](https://github.com/strawberry-graphql/strawberry/pull/4848)), docs ([#4847](https://github.com/strawberry-graphql/strawberry/pull/4847)). |
| **[`sktime/sktime`](https://github.com/sktime/sktime)** · **[`zenml-io/zenml`](https://github.com/zenml-io/zenml)** | **12** | Pretrained compositors, `BaseDetector.update`, Hampel panel, doctests & test guardrails ([#12134](https://github.com/sktime/sktime/pull/12134), [#12101](https://github.com/sktime/sktime/pull/12101), [#12100](https://github.com/sktime/sktime/pull/12100), [#12099](https://github.com/sktime/sktime/pull/12099), [#11742](https://github.com/sktime/sktime/pull/11742), [#11657](https://github.com/sktime/sktime/pull/11657), [#11617](https://github.com/sktime/sktime/pull/11617), [#11730](https://github.com/sktime/sktime/pull/11730)) · SIGTERM handling, retry backoff, atomic backup, materializer ([#5517](https://github.com/zenml-io/zenml/pull/5517), [#5346](https://github.com/zenml-io/zenml/pull/5346), [#5431](https://github.com/zenml-io/zenml/pull/5431), [#5347](https://github.com/zenml-io/zenml/pull/5347)). |
| **[`morluto/rea`](https://github.com/morluto/rea)** · **[`kedro-org/kedro-viz`](https://github.com/kedro-org/kedro-viz)** · **[`kedro-org/kedro-plugins`](https://github.com/kedro-org/kedro-plugins)** | **8** | `.deps.json` NuGet lookup, `DebArtifactReader`, typed refusals ([#15793](https://github.com/morluto/rea/pull/15793), [#15790](https://github.com/morluto/rea/pull/15790), [#15553](https://github.com/morluto/rea/pull/15553)) · PySpark stats, tag counts, param dedup ([#2822](https://github.com/kedro-org/kedro-viz/pull/2822), [#2824](https://github.com/kedro-org/kedro-viz/pull/2824), [#2823](https://github.com/kedro-org/kedro-viz/pull/2823)) · Ibis & SQLQuery ([#1553](https://github.com/kedro-org/kedro-plugins/pull/1553), [#1563](https://github.com/kedro-org/kedro-plugins/pull/1563)). |
| **[`BerriAI/litellm`](https://github.com/BerriAI/litellm)** · **[`Arize-ai/phoenix`](https://github.com/Arize-ai/phoenix)** · **[`huggingface/datasets`](https://github.com/huggingface/datasets)** · **[`ag2ai/ag2`](https://github.com/ag2ai/ag2)** | **5** | FLUX 2 HTTP 400 ([#52549](https://github.com/BerriAI/litellm/pull/52549)) · Delete dialogs & LangGraph docs ([#18357](https://github.com/Arize-ai/phoenix/pull/18357), [#18322](https://github.com/Arize-ai/phoenix/pull/18322)) · Empty interleave `ValueError` ([#9078](https://github.com/huggingface/datasets/pull/9078)) · `MemoryRuntime.execute` ([#3694](https://github.com/ag2ai/ag2/pull/3694)). |

</details>

---

## 🛠️ Tech Stack

<div align="center">

[![Tech Stack](https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,fastapi,flask,nextjs,postgres,supabase,docker,kubernetes,githubactions,jenkins,prometheus,grafana,aws,git,js,ts&perline=10)](https://skillicons.dev)

![XGBoost](https://img.shields.io/badge/XGBoost-242938?style=flat-square&logo=xgboost&logoColor=EC4E20)
![LightGBM](https://img.shields.io/badge/LightGBM-242938?style=flat-square&color=242938)
![CatBoost](https://img.shields.io/badge/CatBoost-242938?style=flat-square&color=242938)
![MLflow](https://img.shields.io/badge/MLflow-242938?style=flat-square&logo=mlflow&logoColor=0194E2)
![DVC](https://img.shields.io/badge/DVC-242938?style=flat-square&logo=dvc&logoColor=945DD6)
![ChromaDB](https://img.shields.io/badge/ChromaDB-242938?style=flat-square&color=242938)
![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG-242938?style=flat-square&color=242938)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-242938?style=flat-square&logo=opentelemetry&logoColor=F5A800)
![MCP](https://img.shields.io/badge/MCP-242938?style=flat-square&color=242938)

</div>

---

<div align="center">

*"Building reproducible ML systems, deterministic AI tooling, and open-source infrastructure."*

</div>
