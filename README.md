# Multi-Agent Deal Review Pipeline — V1 (Sequential)
**AI Engineering Portfolio | Multi-Agent System**

A sequential multi-agent deal review system for lending decisions. Three specialist agents (Compliance, Financial, Risk) evaluate deal terms **one at a time**, each building on the previous agent's findings. Includes human-in-the-loop approval, SQLite persistence for audit trails, and a fixture-based evaluation harness.

---

## Architecture

```
Deal Document (JSON)
      │
      ▼
  [Extractor]           ← parse borrower, amount, rate, term,
      │                    jurisdiction, collateral ratio
      │
      ▼
  [Policy Engine]       ← check against lending policy rules
      │                    (jurisdiction blocks, rate caps, LTV limits)
      │
      ▼
  [Sequential Review]
      │
      ├── Step 1: [Compliance Agent]  ← regulatory & jurisdiction checks
      │         │
      │         ▼
      ├── Step 2: [Financial Agent]   ← cash flow & payment analysis
      │         │
      │         ▼
      └── Step 3: [Risk Agent]        ← collateral & default risk assessment
                  │
                  ▼
          [Aggregator]      ← merge all specialist findings
                  │
                  ▼
          [Human Review]    ← approval gate with audit token
                  │
                  ▼
          Decision + Audit Trail (SQLite)
```

---

## Tech Stack

| Component | Implementation | Purpose |
|---|---|---|
| Agent Framework | Sequential pipeline | Compliance → Financial → Risk ordering |
| Deal Extraction | Rule-based parser | Structured field extraction with validation |
| Policy Engine | Deterministic rules | Jurisdiction blocks, rate caps, LTV checks |
| Specialist Agents | Pluggable review panel | Each agent produces findings + recommendation |
| Persistence | SQLite | Idempotent audit trail with run state tracking |
| Human-in-the-Loop | Token-based approval | Resume-from-checkpoint with decision audit |
| Evaluation | Fixture harness | Expected-outcome matching on test deals |

---

## Project Structure

```
deal-review-v1/
│
├── deal_review.py              ← Full pipeline: extraction, policy, sequential agents, store
│
├── data/
│   ├── good.json               ← Sample deal documents for testing
│   ├── evaluation.json         ← Evaluation cases with expected outcomes
│   └── vendor_generate_report.json  ← Vendor report generation fixtures
│
├── tests/
│   ├── test_deal_review.py     ← Unit tests: extraction, policy, agents, store
│   └── test_release_safety.py  ← Release safety checks
│
├── tools/
│   ├── release_scan.py         ← Credential scanning
│   └── offline_check.py        ← Offline verification suite
│
├── validation/                  ← Test results and logs
├── .github/workflows/
│   └── offline-tests.yml       ← CI pipeline
├── requirements.txt
├── LICENSE                      ← MIT
└── README.md
```

---

## Setup & Usage

```bash
# Review a deal document
python -B deal_review.py review data/good.json

# Run evaluation
python -B deal_review.py evaluate

# Run all tests
python -B -m unittest discover -s tests -v
```

---

## How the Sequential Pipeline Works

1. **Extract** — Parse the deal JSON into structured fields (borrower, amount, rate, term, jurisdiction, collateral)
2. **Policy Check** — Apply deterministic lending rules (blocked jurisdictions, rate caps, minimum collateral ratios)
3. **Compliance Review** — Agent checks regulatory requirements and jurisdiction-specific rules
4. **Financial Review** — Agent analyzes payment schedule, debt service coverage, cash flow adequacy
5. **Risk Review** — Agent evaluates collateral sufficiency, default probability indicators
6. **Aggregate** — Merge all three specialist findings into a unified recommendation
7. **Human Gate** — Final decision requires human approval with an audit token

Each step is recorded in SQLite for full auditability. The pipeline can be resumed from any checkpoint.
