# HMA Meta-Labeling Core (Archived Research Post-Mortem)

![Status](https://img.shields.io/badge/Status-Archived_Post--Mortem-64748B)
![Architecture](https://img.shields.io/badge/Stack-Python%20%7C%20MQL5-0369A1)
![Validation](https://img.shields.io/badge/Validation-Purged_WFM-B45309)
![Verdict](https://img.shields.io/badge/Verdict-Discarded_(No_Edge)-BE123C)

> **Status: Archived & Superseded.**
> This repository documents the research, empirical falsification, and post-mortem of a Hull Moving Average (HMA) breakout strategy paired with XGBoost meta-labeling. The hypothesis failed out-of-sample (`AUC_OOS = 0.518`) and was **formally discarded** rather than curve-fitted.
>
> Instead of forcing additional optimization on a strategy without intrinsic edge, the engineering lessons from this project were carried forward into **QuantStudio** — an automated research, real-tick validation, and risk-governance workflow. Anonymized historical results and methodology essays are published at **[QuantResearchJournal](https://manuel-amado.github.io/QuantResearchJournal/)**.
>
> *Scope note: historical backtest research only; not a live audited track record or financial advice.*

---

## Why This Project Was Archived

1. **No Intrinsic Primary Edge:** The underlying HMA breakout signal suffered from lag and decay. Meta-labeling cannot rescue a primary model whose base expectancy disappears once realistic costs are applied.
2. **Beta vs. Alpha Confusion:** Purged walk-forward testing showed that apparent upward equity was largely driven by market drift (beta) in gold rather than repeatable signal timing (`AUC_OOS = 0.518`).
3. **Disciplined Rejection Over Curve-Fitting:** Rather than stacking ad-hoc filters to manufacture a prettier backtest, the line was closed and logged as a permanent post-mortem so it would not be rediscovered or re-tested later.

---

## What Survived Into the Next Workflow (QuantStudio)

Although the HMA strategy itself was retired, the core engineering architecture evolved directly into the current automated pipeline:

- **Decoupled Layers:** Python handles data cleaning, triple-barrier labeling, purged cross-validation, and statistical checks; MQL5 handles execution and telemetry inside MetaTrader 5.
- **Anti-Leakage & Cost Discipline:** Timezone alignment, real-tick validation (`Model=4`), slippage stress retention checks, and multiple-testing adjustments (`Deflated Sharpe Ratio`, Harvey `t`-stat).
- **Automated Research Memory:** Every discarded idea generates a structured post-mortem record so subsequent research loops focus on new hypotheses instead of repeating dead ends.

---

## Original 4-Stage Pipeline (Reference)

```mermaid
flowchart TD
    A["MT5 Data Extractor<br/>Primary Model (High Recall)"] -->|"CSV: Features + Deals"| B("Python Ingestion<br/>Triple Barrier Labeling")
    B --> C{"Purged Walk-Forward CV<br/>XGBoost"}
    C -->|"Leakage / No Edge"| E["Abort & Post-Mortem"]
    C -->|"Checks Passed"| D["AST Transpiler<br/>Export .mqh Headers"]
    D --> F["MQL5 Reference EA"]
```

1. **[Stage 1: HMA Kinematics & High Recall](docs/RESEARCH_JOURNAL.md#etapa-1-cinematica-de-la-hma-y-el-principio-de-alto-recall-en-meta-labeling)** — Designing a high-recall primary filter (`N > 3,000`) to avoid sample truncation before secondary labeling.
2. **[Stage 2: Timezone Sync & Regime Features](docs/RESEARCH_JOURNAL.md#etapa-2-mineria-con-strategyquant-x-sincronizacion-horaria-gmt0eet-y-filtros-mtf)** — Resolving GMT+0 vs. EET rollover artifacts and testing multi-timeframe regime features.
3. **[Stage 3: Native MQL5 Transpilation](docs/RESEARCH_JOURNAL.md#etapa-3-transpilacion-a-c-a-latencia-cero-en-metatrader-5)** — Exporting tree ensembles to native `.mqh` headers (`M2_XGBoost_Oracle.mqh`) to avoid external socket bottlenecks during backtests and execution.
4. **[Stage 4: Falsification & Post-Mortem](docs/RESEARCH_JOURNAL.md#etapa-4-falsacion-matematica-definitiva-alpha-decay-y-la-trampa-del-market-beta)** — Purged walk-forward testing that exposed `AUC_OOS = 0.518` and ended the line cleanly.

---

## Repository Map

```text
HMA_MetaLabeling/
├── python/                         # Labeling, purged CV, calibration, AST export (Python 3.11/3.12)
│   ├── main.py                     # CLI orchestrator
│   └── m2_metalabeling/            # Modular research package
├── mql5/                           # MetaTrader 5 reference headers & extractor EAs
│   ├── Include/                    # Transpiled model header (M2_XGBoost_Oracle.mqh)
│   └── Experts/                    # Reference EA & telemetry extractor
├── docs/                           # Research journal, methodology, and post-mortem notes
└── tests/                          # Automated test suite (pytest)
```

---

## Related Work

- **Current public research & historical backtest metrics:** [QuantResearchJournal](https://manuel-amado.github.io/QuantResearchJournal/)
- **Source & notes:** Kept read-only as a transparent record of failed research and engineering iteration.
