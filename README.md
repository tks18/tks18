<div align="center">

# Shan.tk 👋

### Sudharshan TK · Chartered Accountant × Data Engineer × Software Builder

**Finance → Data → Systems → Decisions**

I build systems that turn messy financial and operational evidence into
**reconciled state, reusable data infrastructure, analytical products, and decision-ready outputs**.

<a href="https://linkedin.com/in/sudharshan-tk"><img src="https://img.shields.io/badge/LinkedIn-Sudharshan_TK-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/tks18"><img src="https://img.shields.io/badge/GitHub-tks18-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://github.com/PyQuery-HQ"><img src="https://img.shields.io/badge/PyQuery-HQ-3776AB?style=flat-square&logo=python&logoColor=white" alt="PyQuery HQ"></a>
<a href="https://github.com/tks18/personal-finance-etl"><img src="https://img.shields.io/badge/PFETL-Core-2F855A?style=flat-square&logo=duckdb&logoColor=white" alt="PFETL Core"></a>
<a href="https://github.com/tks18/pfetl-analytics-studio"><img src="https://img.shields.io/badge/PFETL-Analytics_Studio-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="PFETL Analytics Studio"></a>

</div>

---

## 🧭 How the side quests became systems

I started with the web, moved into full-stack products, found Python through analytics, then kept following the data until scripts became pipelines and pipelines became systems.

Chartered Accountancy kept supplying the annoying-but-useful questions:

> **Where did this number come from? What evidence supports it? Does it reconcile? What changed? Can I explain it later?**

```mermaid
flowchart LR
    WEB["Product Engineering<br/>Vue · React · Node"]
    ANA["Analytics<br/>Excel · Power BI · Python"]
    DATA["Data Engineering<br/>Polars · SQL · ETL"]
    SYS["Software Systems<br/>Architecture · Reliability"]
    FIN["Finance × Engineering<br/>Accounting · Quant · Tax · FIRE"]
    PF["PFETL Ecosystem<br/>Core + Analytics Studio"]

    WEB --> ANA --> DATA --> SYS --> FIN --> PF
    CA["Chartered Accountancy<br/>Accounting · Tax · Controls"] --> FIN
```

<div align="center">

**Build products → engineer data → model semantics → reconstruct truth → explain decisions.**

</div>

---

## ⚛️ Flagship · The PFETL ecosystem

<table>
<tr>
<td width="50%" valign="top">

### 💸 [Personal Finance ETL](https://github.com/tks18/personal-finance-etl)

**The financial truth engine.**

Local-first financial systems engineering across household finance, investment accounting, FIFO, reconciliation, multi-currency performance, tax, wealth, and FIRE.

`Python` · `Polars` · `DuckDB` · `SQLite` · `XIRR` · `Monte Carlo`

**20 Bronze · 24 Silver · 22 Gold** with a Control Plane, structured observability, recovery, CLI, and CustomTkinter operator console.

> **What is financially true, and can I prove how I got there?**

[Repository](https://github.com/tks18/personal-finance-etl) · [PyPI](https://pypi.org/project/personal-finance-etl/)

</td>
<td width="50%" valign="top">

### 📊 [PFETL Analytics Studio](https://github.com/tks18/pfetl-analytics-studio)

**The analytical control room.**

Read-only analytics over PFETL truth, spanning Household, Wealth, Investments, Tax, FIRE, operational forensics, guided exploration, SQL, and reporting.

`NiceGUI` · `Plotly` · `DuckDB` · `82-Surface Atlas` · `15 Reports`

Includes 100+ visualization builders, streaming exports, PDF/PPTX/XLSX output, and a Windows tray lifecycle.

> **What does that truth mean, and how do I explore, explain, and report it?**

[Repository](https://github.com/tks18/pfetl-analytics-studio) · [PyPI](https://pypi.org/project/pfetl-analytics-studio/)

</td>
</tr>
</table>

<div align="center">

**Financial evidence → canonical truth → analytical meaning → visual explanation → decisions → reporting**

</div>

Somewhere between FIFO reconstruction and a system-tray analytics server, the budgeting side project officially lost the plot. 😂

---

## 🚀 Selected systems

<table>
<tr>
<td width="50%" valign="top">

### ⚡ [PyQuery](https://github.com/PyQuery-HQ)

Python-native data execution systems built around reusable transformation machinery rather than one-off scripts.

`Polars` · `Typed` · `Lazy Execution` · `CLI` · `UI` · `API` · `SDK`

[PyQuery HQ](https://github.com/PyQuery-HQ) · [Core](https://github.com/PyQuery-HQ/pyquery-core)

</td>
<td width="50%" valign="top">

### 🧠 [pbi-to-sql](https://github.com/tks18/pbi-to-sql)

Power BI semantics reconstructed into relational SQL with local semantic/RAG capabilities.

`TMDL` · `SQLite` · `LangChain` · `Ollama` · `RAG`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 [xlwings-excel-api](https://github.com/tks18/xlwings-excel-api)

Python engineering inside real Excel workflows: UDFs, query helpers, Power Query functions, and reusable analytics utilities.

`Python` · `xlwings` · `VBA` · `Power Query`

</td>
<td width="50%" valign="top">

### 🧪 [Shan's Dataverse](https://github.com/tks18/streamlit-synthetic-data)

Interactive synthetic-data tooling for finance and operations POCs, modelling, dashboard testing, and prototyping.

`Streamlit` · `Schema Builder` · `Vectorized Formulas` · `AST Validation`

</td>
</tr>
</table>

**Also building:** [open-memory-lane](https://github.com/tks18/open-memory-lane), a local memory-conscious multimedia system, and [xl-pq-handler](https://github.com/tks18/xl-pq-handler), tooling for managing Power Query assets as engineering artifacts.

---

## 🌱 Product-engineering roots

Before data systems became the main plot:

- 🌐 **[gindex-v4](https://github.com/tks18/gindex-v4)** · Vue/Node/MongoDB Google Drive indexing product with authentication, RBAC, media handling, and deployment tooling. **250+ stars · 230+ forks.**
- 💰 **Finance Manager** · a full-stack personal-finance application built across **400+ commits**: [React/TypeScript frontend](https://github.com/tks18/finance-manager) + [Node/Express/PostgreSQL backend](https://github.com/tks18/finance-manager-backend).

That is where product engineering and finance first started sharing the same codebase.

---

## 🧰 What I build with

| Area | Toolkit / concepts |
|---|---|
| **Finance & quant** | Accounting · reconciliation · tax · FIFO · XIRR · FX attribution · portfolio analytics · Monte Carlo |
| **Data systems** | Python · Polars · DuckDB · SQLite · SQL · ETL · lazy execution · data contracts |
| **Analytics & BI** | Power BI · Power Query · Excel · DAX · semantic modelling · analytical marts |
| **Software engineering** | Pydantic · typed contracts · architecture · CLI · desktop apps · observability · testing |
| **Analytics products** | NiceGUI · Plotly · Streamlit · ReportLab · python-pptx · XlsxWriter |
| **Product / full stack** | TypeScript · React · Vue · Node.js · Express · REST · PostgreSQL · MongoDB |
| **AI / semantics** | LangChain · RAG · Ollama · local LLM workflows · semantic metadata |
| **Automation** | Python · VBA · xlwings · Power Query · workflow tooling |

> **Chartered Accountancy is the domain lens, not a decorative credential.** It shows up in how I think about evidence, reconciliation, controls, tax, grain, provenance, and financial semantics.

---

## 🧠 The recurring pattern

```text
useful thing
    ↓
repetitive/manual friction
    ↓
automation
    ↓
explicit data model
    ↓
explicit semantics
    ↓
controls + observability
    ↓
somehow a platform 😂
```

Across finance, analytics, BI, automation, and software, the common thread is **turning messy operational reality into systems that are easier to reason about**.

---

## 🏆 A little GitHub telemetry

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tks18&theme=dracula" alt="Shan.tk GitHub profile summary">

<br><br>

<img src="https://streak-stats.demolab.com?user=tks18&theme=tokyonight-duo&border_radius=5&card_width=450&card_height=180" alt="Shan.tk GitHub streak">

<p><sub>Stats are fun. Projects are the receipts.</sub></p>

</div>

---

## 🤝 Connect

<div align="center">

<a href="https://linkedin.com/in/sudharshan-tk"><img src="https://img.shields.io/badge/LinkedIn-Sudharshan_TK-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/tks18"><img src="https://img.shields.io/badge/GitHub-tks18-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://github.com/PyQuery-HQ"><img src="https://img.shields.io/badge/PyQuery-HQ-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="PyQuery HQ"></a>

<br><br>

**Finance gave me the questions. Data gave me the structure. Software engineering let me build the answers.**

</div>
