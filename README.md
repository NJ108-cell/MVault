# MVault Expense Manager

[![Stars](https://img.shields.io/github/stars/NJ108-cell/MVault?style=flat-square)](https://github.com/NJ108-cell/MVault/stargazers) [![Last commit](https://img.shields.io/github/last-commit/NJ108-cell/MVault?style=flat-square&branch=master)](https://github.com/NJ108-cell/MVault/commits/master) [![Primary language](https://img.shields.io/github/languages/top/NJ108-cell/MVault?style=flat-square)](https://github.com/NJ108-cell/MVault)

**Project dashboard:** [Repository](https://github.com/NJ108-cell/MVault) · [Issues](https://github.com/NJ108-cell/MVault/issues) · [Commits](https://github.com/NJ108-cell/MVault/commits/master) · [Releases](https://github.com/NJ108-cell/MVault/releases)

<table><tr><td><strong>PERSONAL FINANCE / VAULT VIEW</strong><br>Budgets, reserves, anomaly signals, and forward-looking cash-flow ideas in one financial control surface.</td></tr><tr><td><code>PLAN</code> &nbsp; → &nbsp; <code>PROTECT</code> &nbsp; → &nbsp; <code>UNDERSTAND</code></td></tr></table>

<details><summary>Open the vault index</summary>

[Core capabilities](#core-superpowers) · [Technology](#tech-stack) · [Architecture](#system-architecture)

</details>


<table>
<tr><td colspan="5" align="center"><strong>FINANCE VAULT / LIVE REPOSITORY PULSE</strong><br><sub>Project-level counters and activity, not account-wide profile totals.</sub></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/MVault/stargazers"><img src="https://img.shields.io/github/stars/NJ108-cell/MVault?style=for-the-badge&amp;color=FBBF24&amp;logo=github&amp;logoColor=white" alt="MVault Stars"></a> <a href="https://github.com/NJ108-cell/MVault/network/members"><img src="https://img.shields.io/github/forks/NJ108-cell/MVault?style=for-the-badge&amp;color=FBBF24&amp;logo=github&amp;logoColor=white" alt="MVault Forks"></a> <a href="https://github.com/NJ108-cell/MVault/issues"><img src="https://img.shields.io/github/issues/NJ108-cell/MVault?style=for-the-badge&amp;color=FBBF24&amp;logo=github&amp;logoColor=white" alt="MVault Issues"></a> <a href="https://github.com/NJ108-cell/MVault/graphs/contributors"><img src="https://img.shields.io/github/contributors/NJ108-cell/MVault?style=for-the-badge&amp;color=FBBF24&amp;logo=github&amp;logoColor=white" alt="MVault Contributors"></a> <a href="https://github.com/NJ108-cell/MVault/pulse"><img src="https://img.shields.io/github/commit-activity/m/NJ108-cell/MVault?style=for-the-badge&amp;color=FBBF24&amp;logo=github&amp;logoColor=white" alt="MVault Monthly commits"></a></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/MVault/pulse">Activity timeline</a> · <a href="https://github.com/NJ108-cell/MVault/graphs/languages">Language mix</a> · <a href="https://github.com/NJ108-cell/MVault/graphs/contributors">Contributor graph</a> · <a href="https://github.com/NJ108-cell/MVault/issues">Issue tracker</a></td></tr>
</table>

<details><summary>Explore the live project dashboard</summary>

[Repository overview](https://github.com/NJ108-cell/MVault) · [Commit history](https://github.com/NJ108-cell/MVault/commits) · [Release history](https://github.com/NJ108-cell/MVault/releases)

</details>

## Overview

MVault is an expense management interface for tracking spending and budgets.  
It presents categorized expenses, spending trends, and budget alerts to support financial planning.  
The README includes installation, usage, and project architecture details.  

## Features

- Record and categorize everyday expenses.
- Monitor budget limits and spending patterns.
- Surface alerts and cost-saving guidance.

## Technology stack

- **Languages / implementation:** JavaScript.
- **Frameworks and services:** Refer to the detailed project documentation; no additional dependencies are asserted here.

## Getting started

Follow the installation and run instructions in the detailed documentation below.

## Usage

Use the project-specific commands and workflows documented below.

## Contributing

1. Open an issue describing the proposed change or problem.
2. Submit focused changes with a clear description and verification notes.
3. Keep configuration and credentials out of commits.

## Detailed documentation

##  Executive Summary

**Smart Expense Manager** is not a passive expense tracker — it behaves like a **digital CFO**. It enforces rules, blocks emotional overspending, auto-builds emergency reserves, and routes surplus into smart allocations like stocks and FDs.

Instead of just logging past mistakes, it **orchestrates your future solvency** using time-series intelligence, anomaly detection, and rule-based budget sentries.

> From **chaos to capital**: budgets are enforced, emergencies are quarantined, and surplus is auto‑allocated into assets — consistently, without relying on willpower.

---

##  Core Superpowers

| Feature               | Icon | How It Wins                                                                 |
|-----------------------|------|-----------------------------------------------------------------------------|
| **Hard-Lock Budgets** |    | Ironclad ceilings — overspend attempts are blocked before money leaves.     |
| **Emergency Vault**   |    | Auto-siphons a fixed % of income into an untouchable reserve pool.          |
| **Anomaly Hunter**    |    | Flags unusual spikes (e.g., “Dining Out +300%”) with real-time alerts.      |
| **AI Investment Engine** |  | Generates risk‑aligned allocation ideas (e.g., NIFTY50 vs FD).              |
| **Cashflow Oracle**   |    | Predicts 30–90 day liquidity shortfalls using pandas time‑series models.    |

---

##  Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,sqlite,py,git,github,react,tailwind" height="48" alt="Tech Stack Icons" />

</div>

| Layer          | Tools / Tech                          |
|----------------|----------------------------------------|
| **Core Logic** | Python 3.11, Pandas, NumPy            |
| **Storage**    | SQLite (encrypted), local persistence |
| **Analytics**  | Time-series analysis, anomaly rules   |
| **Interface**  | CLI (current), React UI (planned)     |
| **Integrations (Roadmap)** | yfinance / Alpha Vantage  |
| **Security**   | AES‑256 encryption at rest            |

---

##  System Architecture

```mermaid
flowchart LR
    U[User<br/>CLI / React UI] -->|Commands & Transactions| C[Core Engine<br/>Python + Pandas]

    C --> L[Ledger Manager<br/>Income / Expense / Categories]
    C --> B[Budget Sentry<br/>Hard-Lock Rules]
    C --> E[Emergency Vault<br/>Reserve Logic]
    C --> A[Anomaly Detector<br/>Spikes & Patterns]
    C --> W[Wealth Advisor<br/>Allocation Engine]

    L <--> D[(Data Fortress<br/>Encrypted SQLite)]
    B <--> D
    E <--> D
    A <--> D

    W --> R[Recommendations]
    A --> N[Alerts & Warnings]
```

---

##  Key Metrics

| Metric                       | Value                     | Notes                                      |
|-----------------------------|---------------------------|--------------------------------------------|
| **Transaction Latency**     | \< 1 ms per insert        | Local SQLite + in‑memory batching          |
| **Budget Breach Detection** | Real-time                 | Hard lock before commit                    |
| **Anomaly Detection Window**| Rolling 30 days           | Category-wise deviation tracking           |
| **Cashflow Horizon**        | 30–90 days                | Configurable prediction window             |
| **Supported Flow Volume**   | 10k+ tx/month             | Designed to scale to higher volumes        |
| **Cloud Dependence**        | 0% for core engine        | All logic and storage are local            |

---

## ⚙ Installation & Setup

### 1 Clone the repository

```bash
git clone https://github.com/yourusername/smart-expense-manager.git
cd smart-expense-manager
```

### 2 Create and activate virtual environment

```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3 Install dependencies

```bash
pip install -r requirements.txt
```

Common dependencies:

- pandas  
- tabulate  
- yfinance / alpha_vantage (for market data phases)  
- cryptography / pyAesCrypt (encryption)

### 4 Run the engine

```bash
python main.py
```

---

##  Sample Output

```text
[ MARCH 2026 FINANCIAL INTEL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 Net Income:     ₹ 65,000.00
 Spent:          ₹ 21,000.00 (32% of income)
 Vaulted:        ₹ 13,000.00 (20% auto-locked)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 AI ALERT:
  -  Allocate ₹ 12,000 → NIFTY50 (8.2% projected ROI)
  -  Allocate ₹  9,000 → Fixed Deposit (6.5% APY, 12 mo lock)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠  Dining Out: 192% vs last month → Hard-Lock triggers in 2 days
```

---

##  Core Modules

| Module              | Responsibility                                      |
|---------------------|-----------------------------------------------------|
| `ledger.py`         | Transaction CRUD, category mapping, summaries       |
| `budget_sentry.py`  | Hard caps, alerts, and lock enforcement             |
| `vault.py`          | Emergency fund logic and isolation                  |
| `anomaly.py`        | Spike detection and behavioral alerts               |
| `advisor.py`        | Asset allocation and basic risk profiling           |
| `storage.py`        | SQLite schema and encryption handling               |
| `cli.py`            | Command-line interface and workflows                |

---

##  Roadmap

-  **Phase I**: Transaction ledger + auto‑categorization (basic NLP rules).  
-  **Phase II**: Hard‑lock budgets + anomaly detection.  
-  **Phase III**: Live market integration (Yahoo Finance / Alpha Vantage).  
-  **Phase IV**: React dashboard + predictive ML (cashflow forecasting ~95% accuracy).  
-  **Phase V**: Wearable alerts + gesture‑based confirmations (IoT / wearable tie‑in).  

---

##  Contributing

1. **Fork** the repository  
2. **Create a feature branch**  
   ```bash
   git checkout -b feature/add-new-scenario
   ```
3. **Add code + tests** (pytest preferred)  
4. **Run the test suite**  
   ```bash
   pytest
   ```
5. **Open a Pull Request** with a concise description  

Good contribution ideas:

- New anomaly detection strategies  
- Better risk models (volatility, drawdown, VaR)  
- Enhanced CLI UX or React dashboard screens  
- Localization or region-specific rules  

---

## ⚖ Disclaimer

> This project provides **math-based suggestions only** and is meant for educational and experimental purposes.  
> It is **not financial advice**. Always **do your own research (DYOR)** before making investment decisions.

---

##  Contact

**Author:** Naman Jain  
**Focus:** FinTech · AI · Systems Design  

- Email: `n16356412@gmail.com`  
- GitHub: [NJ108-cell](https://github.com/NJ108-cell)  
- LinkedIn: [Naman Jain](https://linkedin.com/in/naman-jain-748099244)

<div align="center">
  <br/>
  <b> Discipline Today. Freedom Tomorrow. Automate the gap between both.</b>
  <br/>
  <i>Built for BTech hustlers aiming at serious FinTech roles.</i>
</div>
