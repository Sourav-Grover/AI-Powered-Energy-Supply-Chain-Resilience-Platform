<div align="center">

# 🛢️ AI-Powered Energy Supply Chain Resilience Platform

### Geopolitical risk intelligence, disruption war-gaming and procurement planning for India's crude oil security

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open-000000?style=for-the-badge&logo=vercel&logoColor=white)](YOUR_VERCEL_URL)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-9--Node_Pipeline-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)

[![ChromaDB](https://img.shields.io/badge/ChromaDB-RAG-FF6F00?style=flat-square)](https://www.trychroma.com/)
[![Gemini](https://img.shields.io/badge/Gemini_2.0_Flash-4285F4?style=flat-square&logo=google&logoColor=white)](https://aistudio.google.com)
[![Leaflet](https://img.shields.io/badge/Leaflet.js-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

<br/>

<img src="docs/demo.gif" alt="Platform demo" width="90%"/>

<sub>▲ Full workflow: threat scan → risk intelligence → Hormuz closure war-game → procurement and reserve response</sub>

</div>

---

## 📑 Table of Contents

[The Problem](#-the-problem) · [The Solution](#-the-solution) · [Demo & Screenshots](#-demo--screenshots) · [Architecture](#%EF%B8%8F-architecture) · [Metrics](#-supply-security-metrics) · [Engineering Highlights](#-engineering-highlights) · [Tech Stack](#%EF%B8%8F-tech-stack) · [Data & Transparency](#-data-sources--transparency) · [Quick Start](#-quick-start) · [Structure](#-project-structure) · [Limitations & Roadmap](#%EF%B8%8F-limitations--roadmap) · [FAQ](#-faq) · [Author](#-author)

---

## 🎯 The Problem

India imports **~87% of its crude oil**, and a large share passes through one 33 km-wide chokepoint: the **Strait of Hormuz**. When something goes wrong there, three things move at once: the news, oil prices and supply routes. Today, analysts track these in separate tools and stitch the picture together by hand.

| 📊 Metric | Value | ⚠️ Why it matters |
|---|---|---|
| Import dependency | **87.3%** | Near-total reliance on foreign supply |
| Crude via Strait of Hormuz | **~55%** | Single point of failure |
| Top-3 supplier concentration | **~58%** | Iraq, Russia, Saudi Arabia |
| Annual import bill | **~$120B** | Every +$10/bbl ≈ +$18B outflow |
| Strategic reserve coverage | **~10 days** | IEA recommends 90 |

## 💡 The Solution

One integrated pipeline that goes from **signal → analysis → simulation → action**, with no manual context-switching.

| | Capability | What it does |
|---|---|---|
| 📡 | **Multi-source data fusion** | Live news, Brent/WTI prices, INR/USD FX and a curated fact corpus in one context |
| 🧠 | **RAG-grounded LLM analysis** | 80+ curated facts in ChromaDB. Every claim must cite a source or be flagged as an extrapolation |
| 📈 | **Predictive risk trajectory** | EWMA-based 7-day and 30-day forecasts with confidence bands |
| 📐 | **Deterministic metrics** | SSI, HHI, DoA and PSI computed from published formulas, independent of the LLM |
| ⚔️ | **Disruption war-gaming** | Hormuz closure, Red Sea blockade, Russia sanctions and OPEC cuts, with cascading impact |
| 🚢 | **Procurement agent** | Ranks alternative suppliers by delivered cost and tanker availability |
| 🏭 | **Reserve optimizer** | SPR drawdown across Visakhapatnam, Mangalore and Padur |
| 🔁 | **Resilient LLM layer** | Multi-provider key rotation with cooldown and a formula-based fallback |

## 🎬 Demo & Screenshots

<details open>
<summary><b>🗺️ Command Center</b> · live map of routes, refineries, chokepoints and SPR sites</summary>
<br/>
<img src="docs/screenshots/command_center.png" alt="Command Center" width="100%"/>
</details>

<details>
<summary><b>🔍 Risk Intelligence</b> · corridor-by-corridor breakdown, event catalog, forecasts</summary>
<br/>
<img src="docs/screenshots/risk_intelligence.png" alt="Risk Intelligence" width="100%"/>
</details>

<details>
<summary><b>⚔️ Scenario Modeller</b> · war-game disruptions and see Brent, GDP, refinery and supply-gap impact</summary>
<br/>
<img src="docs/screenshots/scenario_modeller.png" alt="Scenario Modeller" width="100%"/>
</details>

<details>
<summary><b>🚢 Procurement Orchestrator</b> · supplier re-ranking that adapts to the active crisis</summary>
<br/>
<img src="docs/screenshots/procurement.png" alt="Procurement" width="100%"/>
</details>

<details>
<summary><b>🏭 Reserve Optimizer</b> · SPR drawdown strategy and days-of-autonomy tracking</summary>
<br/>
<img src="docs/screenshots/reserves.png" alt="Reserve Optimizer" width="100%"/>
</details>

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["🖥️ Browser SPA<br/>Vanilla JS · Leaflet · Chart.js"] -->|POST /api/analyze-risk| API["⚡ FastAPI"]
    API --> G

    subgraph G["🔗 LangGraph Pipeline · 9 nodes"]
        direction LR
        A1["📰 fetch_news"] --> A2["💹 fetch_commodity<br/>_prices"] --> A3["🚢 fetch_vessel<br/>_signals"] --> A4["📚 retrieve_facts<br/>(RAG)"]
        A4 --> A5["🧠 analyze_risk<br/>(LLM)"] --> A6["📈 predict_<br/>trajectory"] --> A7["📐 compute_<br/>metrics"] --> A8["🧠 assess_<br/>economic (LLM)"] --> A9["📦 compile_<br/>report"]
    end

    A1 -.-> N[("NewsAPI")]
    A2 -.-> Y[("yfinance")]
    A4 -.-> C[("ChromaDB")]
    A5 -.-> P["🔄 LLM Pool<br/>Gemini · Grok · OpenAI"]
    A8 -.-> P
```

<details>
<summary><b>Node-by-node breakdown</b></summary>

| # | Node | Type | Output |
|---|---|---|---|
| 1 | `fetch_news` | Data | Live geopolitical articles |
| 2 | `fetch_commodity_prices` | Data | Brent/WTI with 1d/7d/30d changes |
| 3 | `fetch_vessel_signals` | Data | Congestion at 6 chokepoints *(simulated, see [Data & Transparency](#-data-sources--transparency))* |
| 4 | `retrieve_facts` | RAG | Top-8 relevant facts from ChromaDB |
| 5 | `analyze_risk` | **LLM** | Risk score (0-100) with citations |
| 6 | `predict_trajectory` | Compute | 7d/30d forecast and confidence bands |
| 7 | `compute_metrics` | Compute | SSI, HHI, DoA, PSI |
| 8 | `assess_economic` | **LLM** | Economic impact estimate |
| 9 | `compile_report` | Aggregation | Consolidated JSON report |

</details>

### 🧭 Design decisions

- **LLMs reason, formulas calculate.** Core security metrics never depend on model output, so they are reproducible and auditable.
- **Retrieve first, then generate.** Each LLM call receives retrieved facts and must cite them, so claims trace back to a source.
- **Degrade, don't fail.** If every LLM key is exhausted, the pipeline falls back to formula-based scoring.
- **Cache by volatility.** Prices cache for 1 hour and FX for 4 hours. Static reference data is embedded.

## 📐 Supply Security Metrics

| Metric | Formula | Measures |
|---|---|---|
| **SSI** · Supply Security Index | `0.35·(SPR/90) + 0.30·(1−HHI) + 0.20·route_div + 0.15·(1−hormuz_dep)` | Composite resilience (0-100) |
| **HHI** · Herfindahl-Hirschman | `Σ (share_i)²` | Supplier concentration |
| **DoA** · Days of Autonomy | `(SPR + in_transit + contracted) / daily_consumption` | Days of supply without new procurement |
| **PSI** · Price Sensitivity | `β · import_dep · (1 − hedge_ratio)` | Retail fuel price exposure to Brent |

> 💬 SSI weights are illustrative design choices, not statistically fitted values.

## ✨ Engineering Highlights

- 🔁 **Key-rotation pool:** circular queue across Gemini, Grok and OpenAI with per-key daily limits and automatic cooldown on HTTP 429.
- 📚 **Grounded generation:** `all-MiniLM-L6-v2` embeddings over a curated corpus (PPAC, ISPRL, EIA, refinery databases) limit hallucination of India-specific statistics.
- 🧱 **Typed shared state:** a single `AgentState` schema flows through all nine nodes.
- ⚡ **File-based caching:** per-source TTLs keep the dashboard responsive and API usage low.
- 🔌 **Pluggable data layer:** the vessel node is designed to swap in a real AIS provider without touching the rest of the graph.
- 🌐 **Zero-build frontend:** vanilla ES6 modules, deployable as static files.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| 🖥️ **Frontend** | HTML5 · CSS3 (design tokens, Grid) · JavaScript ES6 modules · Leaflet.js 1.9.4 · Chart.js 4.4.4 · Lucide Icons |
| ⚙️ **Backend** | Python 3.10+ · FastAPI · Uvicorn |
| 🔗 **AI orchestration** | LangGraph · LangChain Core |
| 🧠 **LLMs** | Gemini 2.0 Flash · Grok 3 Mini · GPT-4o Mini (rotation pool) |
| 📚 **Retrieval** | ChromaDB · SentenceTransformers (`all-MiniLM-L6-v2`) |
| 📡 **Data** | yfinance · NewsAPI.org · Frankfurter.app |
| ☁️ **Deployment** | Vercel (frontend) · Render (backend) |

## 📡 Data Sources & Transparency

| Data | Source | API key | Cache |
|---|---|---|---|
| Brent / WTI prices | yfinance | No | 1 hour |
| Geopolitical news | NewsAPI.org | Yes (free tier) | Per query |
| INR/USD rate | Frankfurter (ECB) | No | 4 hours |
| 23 Indian refineries | PPAC, company filings | No | Static |
| 3 SPR sites | ISPRL disclosures | No | Static |
| 10 supplier countries | PPAC import statistics | No | Static |
| 8 maritime corridors | EIA, shipping databases | No | Static |
| 80+ RAG facts | Curated from the above | No | Embedded |

> ⚠️ **Transparency note:** free AIS vessel feeds with usable rate limits are not available, so vessel congestion uses calibrated baselines from EIA and port authority reports with **simulated** deviations. Every other input comes from a live API or a cited public dataset.

## 🚀 Quick Start

**Prerequisites:** Python 3.10+ · [Gemini API key](https://aistudio.google.com/) · [NewsAPI key](https://newsapi.org/register)

```bash
# 1️⃣ Clone
git clone https://github.com/Sourav-Grover/AI-Powered-Energy-Supply-Chain-Resilience-Platform.git
cd AI-Powered-Energy-Supply-Chain-Resilience-Platform

# 2️⃣ Backend
cd backend
python3 -m venv venv && source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # add your keys
uvicorn main:app --host 0.0.0.0 --port 8000
```

```bash
# 3️⃣ Frontend (new terminal, from project root)
python3 -m http.server 8080
# → open http://localhost:8080
```

<details>
<summary><b>🔑 Environment variables</b></summary>

```env
NEWS_API_KEY="your_newsapi_key"
LLM_POOL_1_PROVIDER="gemini"
LLM_POOL_1_KEY="your_gemini_api_key"
LLM_POOL_1_MODEL="gemini-2.0-flash"
LLM_POOL_1_DAILY_LIMIT=1500
```

Add more `LLM_POOL_N_*` entries to enable key rotation across providers.

</details>

<details>
<summary><b>☁️ Deploying (Render + Vercel)</b></summary>

- **Backend (Render):** build `cd backend && pip install -r requirements.txt`, start `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`, and set all env vars in the dashboard.
- **Frontend (Vercel):** set `API_URL` in `js/agents/agent-coordinator.js` to your Render URL, then deploy the root directory (no build command).
- ⏱️ The free Render tier sleeps when idle, so the first scan can take 30-60 seconds.

</details>

### 🧪 Try it in 60 seconds

1. Click **Run Threat Scan** to trigger the full pipeline. All five views populate.
2. Open **Scenarios**, pick *Hormuz Partial Closure*, and watch Brent, GDP, refinery utilization and supply gap respond.
3. Switch to **Procurement** and **Reserves** to see recommendations adapt to the active crisis.

## 📁 Project Structure

```
AI-Powered-Energy-Supply-Chain-Resilience-Platform/
├── index.html                       # SPA entry point
├── css/                             # Design system, layout, components, map
├── js/
│   ├── app.js                       # Application controller
│   ├── agents/                      # Coordinator · risk · scenario · procurement · reserve
│   ├── data/                        # Refineries · suppliers · routes · SPR · scenarios
│   └── visualization/               # Leaflet map · Chart.js wrapper · animations
├── backend/
│   ├── main.py                      # FastAPI server, CORS
│   └── agents/
│       ├── graph.py                 # 9-node LangGraph pipeline
│       ├── llm_pool.py              # Multi-provider key rotation
│       ├── fact_store.py            # ChromaDB vector store
│       ├── fact_corpus.py           # 80+ curated facts
│       ├── metrics.py               # SSI · HHI · DoA · PSI
│       ├── *_tool.py                # News · commodity · vessel · FX connectors
│       └── state.py                 # Typed pipeline state
└── docs/                            # Screenshots and demo GIF
```

## ⚠️ Limitations & 🗺️ Roadmap

**Known limitations**
- Vessel signals are simulated.
- Risk scores and forecasts are not yet backtested, and SSI weights are heuristic.
- Scenario impacts come from parameterized configurations, not a trained economic model.
- The analysis endpoint has no authentication or rate limiting.

**Roadmap**
- [ ] Integrate a real AIS feed for live chokepoint traffic
- [ ] Backtest the risk score against historical disruption events
- [ ] Add API authentication and rate limiting
- [ ] Unit tests for `metrics.py` and CI with GitHub Actions
- [ ] Calibrate SSI weights and forecast confidence bands

## ❓ FAQ

<details>
<summary><b>Is the data real?</b></summary>
News, commodity prices and FX are fetched live. Reference data (refineries, SPR sites, suppliers, corridors) comes from cited public sources. Vessel congestion is simulated and labeled as such.
</details>

<details>
<summary><b>Why LangGraph instead of a single prompt?</b></summary>
Splitting the work into nodes lets each step be tested, cached and swapped independently, and keeps deterministic computation (metrics, forecasts) out of the LLM.
</details>

<details>
<summary><b>What happens when LLM quota runs out?</b></summary>
The pool rotates keys and cools down rate-limited ones. If all are exhausted, the pipeline falls back to formula-based scoring.
</details>

## 👨‍💻 Author

**Sourav Grover** · B.Tech CSE, KIIT University (2027)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/souravgroverr)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Sourav-Grover)

## 📝 License

Released under the [MIT License](LICENSE).

<div align="center">

⭐ **If this project helped or interested you, consider giving it a star.** ⭐

</div>
