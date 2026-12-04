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

- 🎓 Final-year **CSE (AI & ML)** student at **Vel Tech, Chennai**, focused on **production ML pipelines, MLOps, LLM tooling, and full-stack AI systems**.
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
- 🧠 **AI-Agent-Native MCP & TUI**: Built-in `rerunner mcp` server, `rerunner setup` (Claude Code, Cursor, Codex, Windsurf, Cline), interactive `rerunner tui` debugger, and `rerunner doctor` CI checks.
- 💰 **Cost, Caching & Parallel CI**: Model-aware USD/token accounting (including OpenAI Responses API SSE & Anthropic prompt-caching), `pytest-xdist` shard merging, and sticky PR cost reports.
- 🛡️ **Enterprise Security & Cloud Storage**: Format-preserving PII pseudonymization, SHA-256 / HMAC / Ed25519 + Merkle integrity signing, and cached S3 / GCS / Azure Blob backends.

```bash
pip install rerunner && rerunner setup --clients claude,cursor,codex,windsurf,cline
```

---

## 🌐 Open Source Contributions

| Project | Status | Highlights |
| :--- | :---: | :--- |
| **[`kedro-org/kedro-plugins`](https://github.com/kedro-org/kedro-plugins)** | **10 Merged · 2 Open** | **Merged:** ASV benchmark CI ([#1566](https://github.com/kedro-org/kedro-plugins/pull/1566)), lazy `IncrementalDataset` ([#1560](https://github.com/kedro-org/kedro-plugins/pull/1560)), `GeneratorVideo` ([#1561](https://github.com/kedro-org/kedro-plugins/pull/1561)), `os.PathLike` support ([#1546](https://github.com/kedro-org/kedro-plugins/pull/1546), [#1532](https://github.com/kedro-org/kedro-plugins/pull/1532)), `calamine` Excel loader ([#1539](https://github.com/kedro-org/kedro-plugins/pull/1539)), and ([#1564](https://github.com/kedro-org/kedro-plugins/pull/1564), [#1543](https://github.com/kedro-org/kedro-plugins/pull/1543), [#1538](https://github.com/kedro-org/kedro-plugins/pull/1538), [#1536](https://github.com/kedro-org/kedro-plugins/pull/1536)).<br/>**Open:** Ibis `TableDataset` `create_only_args` ([#1553](https://github.com/kedro-org/kedro-plugins/pull/1553)) & `SQLQueryDataset` args ([#1563](https://github.com/kedro-org/kedro-plugins/pull/1563)). |
| **[`sktime/sktime`](https://github.com/sktime/sktime)** | **2 Merged · 4 Open** | **Merged:** NaN/Inf detection in global pooling forecasters ([#11701](https://github.com/sktime/sktime/pull/11701)) & forecasting horizon modernization ([#11445](https://github.com/sktime/sktime/pull/11445)).<br/>**Open:** Pretrained compositors ([#11742](https://github.com/sktime/sktime/pull/11742)), `BaseDetector.update` ([#11657](https://github.com/sktime/sktime/pull/11657)), Hampel panel support ([#11617](https://github.com/sktime/sktime/pull/11617)), and test memory guardrails ([#11730](https://github.com/sktime/sktime/pull/11730)). |
| **[`zenml-io/zenml`](https://github.com/zenml-io/zenml)** | **1 Merged · 4 Open** | **Merged:** Copilot CLI skill YAML quoting ([#5432](https://github.com/zenml-io/zenml/pull/5432)).<br/>**Open:** `LocalOrchestrator` SIGTERM handling ([#5517](https://github.com/zenml-io/zenml/pull/5517)), `StepRetryConfig` backoff ([#5346](https://github.com/zenml-io/zenml/pull/5346)), atomic backup staging ([#5431](https://github.com/zenml-io/zenml/pull/5431)), and `CloudpickleMaterializer` ([#5347](https://github.com/zenml-io/zenml/pull/5347)). |
| **[`BerriAI/litellm`](https://github.com/BerriAI/litellm)** | **Credited Fix · 2 Open** | **Merged Fix Credit:** `/v1/completions` `extra_body` forwarding ([#55158](https://github.com/BerriAI/litellm/pull/55158)).<br/>**Open:** Gemini `tool_call_id` thought-signature fix ([#55659](https://github.com/BerriAI/litellm/pull/55659)) & FLUX 2 HTTP 400 validation ([#52549](https://github.com/BerriAI/litellm/pull/52549)). |
| **[`strawberry-graphql/strawberry`](https://github.com/strawberry-graphql/strawberry)** | **8 Open** | Shared codegen fragments ([#4854](https://github.com/strawberry-graphql/strawberry/pull/4854)), deterministic codegen sort ([#4853](https://github.com/strawberry-graphql/strawberry/pull/4853)), generic subclass `TypeVar` resolution ([#4852](https://github.com/strawberry-graphql/strawberry/pull/4852)), custom scalar mapping ([#4851](https://github.com/strawberry-graphql/strawberry/pull/4851)), schema docstrings ([#4850](https://github.com/strawberry-graphql/strawberry/pull/4850)), OTel `record_exception_filter` ([#4849](https://github.com/strawberry-graphql/strawberry/pull/4849)), WS validation ([#4848](https://github.com/strawberry-graphql/strawberry/pull/4848)), docs ([#4847](https://github.com/strawberry-graphql/strawberry/pull/4847)). |
| **[`morluto/rea`](https://github.com/morluto/rea)** | **3 Open** | `.deps.json` NuGet lookup ([#15793](https://github.com/morluto/rea/pull/15793)), `DebArtifactReader` ([#15790](https://github.com/morluto/rea/pull/15790)), and typed `limit` refusals ([#15553](https://github.com/morluto/rea/pull/15553)). |
| **[`kedro-org/kedro-viz`](https://github.com/kedro-org/kedro-viz)** | **3 Open** | PySpark dataset stats ([#2822](https://github.com/kedro-org/kedro-viz/pull/2822)), modular pipeline tag counts ([#2824](https://github.com/kedro-org/kedro-viz/pull/2824)), and duplicate parameter fix ([#2823](https://github.com/kedro-org/kedro-viz/pull/2823)). |
| **[`Arize-ai/phoenix`](https://github.com/Arize-ai/phoenix)** · **[`huggingface/datasets`](https://github.com/huggingface/datasets)** · **[`ag2ai/ag2`](https://github.com/ag2ai/ag2)** | **4 Open** | Phoenix delete dialogs & LangGraph docs ([#18357](https://github.com/Arize-ai/phoenix/pull/18357), [#18322](https://github.com/Arize-ai/phoenix/pull/18322)) · Datasets empty interleave `ValueError` ([#9078](https://github.com/huggingface/datasets/pull/9078)) · AG2 `MemoryRuntime.execute` ([#3694](https://github.com/ag2ai/ag2/pull/3694)). |

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0A101F?style=for-the-badge&logo=xgboost&logoColor=EC4E20)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

</div>

---

<div align="center">

⭐ *"Turning data into decisions, one model at a time."*

</div>
