# Battery Decision Support Agent

![Python](https://img.shields.io/badge/python-3.9+-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-19%20passed-brightgreen?logo=pytest&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-OpenRouter%20%7C%20OpenAI%20%7C%20Ollama-orange?logo=openai&logoColor=white)
![Agents](https://img.shields.io/badge/agents-4%20specialised-blueviolet)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> **An LLM-powered multi-agent system** that analyses battery storage performance data and generates actionable trading recommendations — grounded entirely in structured tool outputs, never raw data.

Given one week of 5-minute interval data, the system compares **Historical** operation against **Perfect Foresight** and answers:

| Question | Answer |
|----------|--------|
| How big is the revenue gap? | `$3,207,193 (39.8%)` — from `get_financial_summary` |
| What caused it? | SOC depletion before price spikes — from `analyze_soc_patterns` |
| What was the secondary factor? | Forecast under-bias (MAPE 65%) — from `get_price_forecast_accuracy` |
| What should the trader do? | 2 grounded recommendations with tradeoffs |

---

## Quick Start

```bash
# 1. Clone and set up
git clone https://github.com/RamanaGR/agentic-battery-trader.git
cd agentic-battery-trader
pip install -r requirements.txt

# 2. Configure credentials
cp .env.example .env
# Edit .env → set OPENROUTER_API_KEY and MODEL

# 3. Run
python main.py data/BLYTHB1_20260126.csv
```

> **Local LLM?** Set `provider: ollama` in `config.yaml` and run `ollama pull gemma4:e4b-it-q4_K_M` first.

### CLI flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output PATH` | `output/report_*.md` | Custom report path |
| `--dry-run` | off | Validate CSV schema without calling any LLM |
| `--quiet` | off | Suppress per-agent trace |
| `--max-revisions N` | `2` | Max Critic-triggered Writer revisions |
| `--approval-threshold X` | `7.5` | Critic score (0–10) needed to approve |

---

## System Architecture

Four specialised LLM agents coordinated by an **Orchestrator**. The Analyst and Market agents run **in parallel**, then the Writer formats the report, and the Critic evaluates it in a **revision loop** before it reaches the user.

```mermaid
flowchart TD
    CLI["<b>main.py</b>\nrun_pipeline_sync()"] --> Orch

    subgraph Orch["Orchestrator — orchestrator.py"]
        P1["1 · launch parallel agents"]
        P2["2 · Writer composes report"]
        P3["3 · Critic revision loop"]
        P1 --> P2 --> P3
    end

    Orch -->|"asyncio.gather"| Analyst
    Orch -->|"asyncio.gather"| Market

    subgraph Analyst["Analyst Agent"]
        A1[get_financial_summary]
        A2[get_dispatch_comparison]
        A3[analyze_soc_patterns]
        A4[compare_dispatch_timing]
        A1 --> A2 --> A3 --> A4
    end

    subgraph Market["Market Agent"]
        M1[identify_high_price_intervals]
        M2[get_price_forecast_accuracy]
        M1 --> M2
    end

    Analyst -->|"analyst_findings dict"| Orch
    Market -->|"market_findings dict"| Orch
    Orch -->|"merged findings JSON"| Writer

    subgraph Writer["Writer Agent"]
        W1["Single LLM call\nno tools — report only"]
    end

    Writer -->|"draft report"| Critic

    subgraph Critic["Critic Agent"]
        C1["Deterministic grounding check"]
        C2["LLM quality score 0–10"]
        C1 --> C2
    end

    Critic -->|"score ≥ 7.5 → APPROVE"| Result["PipelineResult\n.report  .eval_score  .revision_count"]
    Critic -->|"score < 7.5 → revise"| Writer
```

---

## Live Pipeline Output

Running against the Blyth Battery dataset (`BLYTHB1`, 2026-01-26):

```
================================================================
  Battery Decision Support Agent  —  Multi-Agent Pipeline
  Asset: BLYTHB1  |  Date: 2026-01-26
  Agents: Orchestrator → [Analyst ∥ Market] → Writer → Critic
================================================================

  [Orchestrator] Launching Analyst and Market agents in parallel...

  [Analyst:1] → get_financial_summary()
               ← {"historical_revenue": 4851225.73, "gap_abs": 3207193.28, "gap_pct": 39.8}

  [Analyst:2] → get_dispatch_comparison()
               ← {"historical": {"discharge_mwh": 388.25}, "perfect": {"discharge_mwh": 466.11}}

  [Market:1]  → identify_high_price_intervals({"top_n": 20})
               ← [{"price": 20300.0, "gap": 342564.53, "start": "20:35"}, ...]

  [Market:2]  → get_price_forecast_accuracy()
               ← {"mape": 65.43, "mean_error": -1009.83, "pct_underforecast": 57.64}

  [Analyst:3] → analyze_soc_patterns()
               ← {"historical": {"pct_time_at_min": 32.29, "avg_soc_top_quartile": 100.84}}

  [Analyst:4] → compare_dispatch_timing()
               ← {"conflict_count": 17, "conflict_revenue_impact": -43385.39}

  [Critic] APPROVED — score 10.0/10  (specificity=10 | driver=10 | usefulness=10)

================================================================
  Pipeline complete in 50.5s  |  Revisions: 2  |  Tool calls: 6
================================================================
```

**Generated report extract:**

```markdown
## 1. Financial Summary
| Historical Revenue | $4,851,225.73 |
| Perfect Revenue    | $8,058,419.02 |
| Revenue Gap        | $3,207,193.28 (39.8%) |

## 2. Primary Driver
Suboptimal SOC at price spikes — Historical averaged 13.15 MWh vs Perfect's 72.97 MWh.
At 20:35 ($20,300/MWh), the battery had almost nothing left to discharge: missed $342,564.

## 3. Secondary Factor
Forecast under-bias (MAPE 65.43%, mean error −$1,010/MWh) caused early discharge,
depleting SOC before the evening spike window.
```

---

## Agent Responsibilities

| Agent | File | Tools used | Returns |
|-------|------|-----------|---------|
| **Analyst** | `analyst_agent.py` | `get_financial_summary` · `get_dispatch_comparison` · `analyze_soc_patterns` · `compare_dispatch_timing` | `analyst_findings` dict |
| **Market** | `market_agent.py` | `identify_high_price_intervals` · `get_price_forecast_accuracy` | `market_findings` dict |
| **Writer** | `writer_agent.py` | None (single LLM call) | Markdown report string |
| **Critic** | `critic_agent.py` | None (grounding check + LLM judge) | `CriticResult` with score + revision |
| **Orchestrator** | `orchestrator.py` | Coordinates all agents | `PipelineResult` |

---

## Data Tools

All 6 tools live in `agent/tools.py`. They return compact JSON summaries — the LLM **never sees raw CSV rows**.

| Tool | Trader question it answers |
|------|---------------------------|
| `get_financial_summary` | What is the total revenue gap and %? |
| `get_dispatch_comparison` | How did charge/discharge behaviour differ? |
| `analyze_soc_patterns` | Was the battery at the wrong SOC when prices spiked? |
| `compare_dispatch_timing` | Where did Historical and Perfect move in opposite directions? |
| `identify_high_price_intervals` | Which specific market events caused the biggest losses? |
| `get_price_forecast_accuracy` | How biased was the price forecast and in which direction? |

---

## Project Structure

```
agentic-battery-trader/
├── agent/
│   ├── agent.py            # _react_loop() shared helper + legacy run_agent()
│   ├── config.py           # Provider config loader (config.yaml + env var merging)
│   ├── prompts.py          # Per-agent system prompts (Analyst, Market, Writer, Critic)
│   ├── tools.py            # 6 data analysis tools + load_and_validate()
│   ├── analyst_agent.py    # Analyst: 4-tool ReAct loop → findings dict
│   ├── market_agent.py     # Market: 2-tool ReAct loop → findings dict
│   ├── writer_agent.py     # Writer: single LLM call → Markdown
│   ├── critic_agent.py     # Critic: grounding check + LLM judge → CriticResult
│   └── orchestrator.py     # Orchestrator: asyncio parallel + revision loop
├── tests/
│   └── test_tools.py       # 19 unit tests for all 6 data tools
├── data/                   # CSV input files (gitignored)
├── output/                 # Generated reports (gitignored)
├── main.py                 # CLI entry point
├── config.yaml             # LLM provider + model config
├── requirements.txt
└── .env.example
```

---

## Example Q&A

### Q: How much revenue did we leave on the table?

The Analyst Agent calls `get_financial_summary` first and returns:

```json
{ "historical_revenue": 4851225.73, "perfect_revenue": 8058419.02,
  "gap_abs": 3207193.28, "gap_pct": 39.8, "interval_count": 288 }
```

The Critic then verifies every number in the report matches within 2% before approving.

---

### Q: What was the primary driver?

Three tools tested three hypotheses simultaneously:

- `analyze_soc_patterns` → SOC at the top-10 price spikes: **13.15 MWh** (Historical) vs **72.97 MWh** (Perfect)
- `compare_dispatch_timing` → 17 direction conflicts costing **−$43,385**
- `get_dispatch_comparison` → Historical discharged **388 MWh** vs Perfect's **466 MWh**

Primary driver: **SOC depletion before peak windows** — not timing conflicts.

---

### Q: Was the forecast to blame?

`get_price_forecast_accuracy` → MAPE **65.43%**, mean error **−$1,009.83/MWh** (systematic under-bias).  
57.64% of forecasts underestimated actual prices, causing early dispatch and empty batteries at spike time.

---

### Q: Can I trust the numbers?

Yes — every figure passes the Critic's **deterministic grounding check** before delivery:

| Claim in report | Source tool | Verified |
|----------------|-------------|---------|
| Gap = $3,207,193 (39.8%) | `get_financial_summary` | ✓ |
| Hist SOC at spikes = 13.15 MWh | `analyze_soc_patterns` | ✓ |
| Missed $342,564 at 20:35 | `identify_high_price_intervals` | ✓ |
| MAPE = 65.43% | `get_price_forecast_accuracy` | ✓ |
| 57.64% underforecast | `get_price_forecast_accuracy` | ✓ |
| 17 direction conflicts | `compare_dispatch_timing` | ✓ |

---

## LLM Provider Configuration

Edit `config.yaml` to switch providers — no code changes needed:

```yaml
# Switch between: openrouter | openai | ollama
provider: openrouter

openrouter:
  model: openai/gpt-4o

ollama:
  base_url: http://localhost:11434/v1
  model: gemma4:e4b-it-q4_K_M
  json_mode_supported: false
```

Or override via environment variable for a single run:

```bash
LLM_PROVIDER=ollama python main.py data/BLYTHB1_20260126.csv
```

---

## Evaluation Framework

The Critic Agent evaluates every report before delivery on four dimensions:

| Dimension | Method | Scale |
|-----------|--------|-------|
| **Grounding** | Deterministic regex — numbers vs findings dict (±2%) | Pass / Fail |
| **Recommendation specificity** | LLM judge | 0–10 |
| **Driver accuracy** | LLM judge | 0–10 |
| **Trader usefulness** | LLM judge | 0–10 |

**Approval rule:** all numbers grounded AND average LLM score ≥ 7.5/10.  
If either fails → Critic sends targeted `revision_request` to Writer → Writer revises → loop repeats (max 2 times).

---

## Expected Data Schema

Works on any CSV matching this schema — drop in a new battery and re-run with no code changes:

| Column | Type | Description |
|--------|------|-------------|
| `SCENARIO_NAME` | string | `historical` or `perfect` |
| `SCHEDULE_TYPE` | string | `expected` (forecast) or `cleared` (actual) |
| `START_DATETIME` | datetime | Interval start (local time) |
| `SOC` | float | State of charge at end of interval (MWh) |
| `CHARGE_ENERGY` | float | Energy charged (MWh ≥ 0) |
| `DISCHARGE_ENERGY` | float | Energy discharged (MWh ≥ 0) |
| `PRICE_ENERGY` | float | Energy price ($/MWh) |
| `REVENUE` | float | Revenue from energy market ($) |

---

## Running Tests

```bash
python -m pytest tests/ -v
```

19 unit tests covering `load_and_validate()` and all 6 data tools using synthetic DataFrames.

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **4-agent specialisation** | Analyst + Market run in parallel — faster and each has a tighter tool set, reducing hallucination risk |
| **No raw data to LLM** | All 6 tools return compact JSON. The LLM never sees individual rows |
| **Structured findings dict** | Analyst/Market return dicts, not prose. Writer gets clean parseable input; Critic can run deterministic checks |
| **Critic inside the loop** | Evaluation happens before the user sees the report — bad drafts get revised automatically |
| **Deterministic + LLM grounding** | Regex catches fabricated numbers; LLM judge catches reasoning failures that regex cannot |
| **Schema-driven generalisation** | `load_and_validate()` uses dynamic column references — works on any conforming dataset |
