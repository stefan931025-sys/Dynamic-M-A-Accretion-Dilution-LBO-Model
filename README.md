# Buy-Side M&A Accretion/Dilution & LBO Valuation Engine

[![Institutional CI](https://github.com/stefan931025-sys/Dynamic-M-A-Accretion-Dilution-LBO-Model/actions/workflows/ci.yml/badge.svg)](https://github.com/stefan931025-sys/Dynamic-M-A-Accretion-Dilution-LBO-Model/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A corporate finance and buy-side valuation engine built in Python to evaluate acquisition scenarios, model pro-forma EPS accretion/dilution under dynamic capital structures, and simulate LBO debt waterfall returns across sensitivity matrices.

---

## Core Capabilities

* **Pro-Forma EPS Accretion/Dilution Modeling:** Dynamically calculates post-transaction net income adjustments, goodwill creation, debt interest expense after tax shields, and new share issuance based on cash vs. stock consideration mix.
* **LBO Debt Waterfall & Returns Engine:** Simulates Senior, Mezzanine, and Equity tranches, tracking mandatory debt amortization, cash flow sweeps, IRR (Internal Rate of Return), and MoIC (Multiple on Invested Capital) across variable holding horizons.
* **Sensitivity & Scenario Engine:** Generates multi-variable matrices using NumPy/Pandas to stress-test transaction viability across purchase multiples, synergy realization rates, and exit valuation ranges.
* **Synergy & Goodwill Accounting Integration:** Handles pre-tax cost and revenue synergies, transaction fee treatment, tax asset write-ups, and balance sheet pro-forma adjustments.

---

## Mathematical Specification & Valuation Mechanics

### 1. Pro-Forma EPS Accretion / Dilution Formula

$$\text{Pro Forma Net Income} = \text{NI}_{\text{Acq}} + \text{NI}_{\text{Tgt}} + \text{Synergies}_{\text{AT}} - \text{Interest}_{\text{AT}} - \text{Amort}_{\text{AT}}$$

$$\text{Pro Forma EPS} = \frac{\text{Pro Forma Net Income}}{\text{Acquirer Shares Outstanding} + \text{New Shares Issued}}$$

$$\text{After-Tax Interest Expense} = (\text{New Debt Raised} \times r_{\text{debt}}) \times (1 - t)$$

$$\text{New Shares Issued} = \frac{\text{Purchase Price} \times (1 - \text{Cash Consideration \%})}{\text{Acquirer Share Price}}$$

### 2. Leveraged Buyout (LBO) IRR & Capital Waterfall

$$\text{MoIC} = \frac{\text{Exit Equity Value}}{\text{Sponsor Initial Equity Invested}}$$

$$\text{Sponsor IRR} = (\text{MoIC})^{\frac{1}{T}} - 1$$

---

## System Architecture & Data Flow

* `lbo_ma_engine.py`: Core computational engine containing dataclasses for parameter encapsulation and vectorized/structured valuation routines.
* `core/ma_lbo_valuation_engine.py`: Core M&A accretion/dilution and LBO debt waterfall calculation module.
* `main.py`: Main orchestration script running end-to-end transaction scenarios and sensitivity outputs.
* `tests/`: Automated unit test suite verifying numerical stability, edge cases, and temporal integrity.
* `CI/CD Pipeline`: GitHub Actions integration running continuous AST auditing (`repo_auditor.py`), static analysis (`flake8`, `bandit`, `mypy`), and `pytest` validation.

---

## Methodology, Assumptions & Limitations

### Core Modeling Assumptions

* **Stationarity & Regime Consistency:** Assumes target financial performance and synergy realization rates remain stable within forecast windows.
* **Frictionless Execution:** Baseline evaluations assume deterministic deal execution without unforeseen regulatory penalties or financing friction.

### Known Edge Cases & Failure Modes

* **Synergy Underperformance Risk:** Valuations degrade rapidly if projected cost/revenue synergies fail to materialize post-close, resulting in immediate EPS dilution.
* **Leverage Sensitivity:** High debt-to-EBITDA ratios increase default vulnerability during macroeconomic downturns or rising interest rate shocks.

### Proposed Architectural Extensions

* **Scenario & Monte Carlo Exit Valuations:** Incorporate stochastic exit multiples driven by historical industry volatility to establish probabilistic return distributions.
* **Dynamic Debt Paydown Modeling:** Expand the LBO engine to handle dynamic cash flow sweeps against multiple senior tranches simultaneously.

---

## Repository Structure

```text
Dynamic-M-A-Accretion-Dilution-LBO-Model/
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions automated test workflow
├── core/
│   └── ma_lbo_valuation_engine.py  # Core M&A & LBO calculation module
├── tests/
│   └── test_repo_auditor.py        # Automated static analysis & test suite
├── lbo_ma_engine.py                # Execution engine wrapper
├── main.py                         # Main orchestration script
├── repo_auditor.py                 # Static AST analysis governance tool
├── requirements.txt                # Python dependencies
└── README.md                       # System documentation
