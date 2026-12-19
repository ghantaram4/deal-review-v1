# Development checklist: Deal Review V1

Status: tested original offline MVP. The detailed checklist below remains the broader release plan; unchecked live-provider and production work is not claimed complete.

Reference: `The-Gen-Academy/3B-Multi-Agent-Deal-Review-Pipeline` at `0469d3d5f62ecc54462c5d03ad8d44a4805b78e0`; variant `D:\AI-Portfolio\reference-repos\3B\version1`. Reference is a sequential Ollama notebook. No source license grant was found; do not copy its cells, code or bundled PDF into publication workspaces.

## First implementation slice: schemas and deterministic policy baseline

- [ ] Independently define deal terms with units, currency, exact monetary values, source page/span, unknowns and validated ranges.
- [ ] Create fictional good, bad, missing-field, conflicting-field and ambiguous deal fixtures with expected policy outcomes.
- [ ] Implement pure jurisdiction normalization, threshold checks and numeric risk calculations independent of any LLM.
- [ ] Add boundary tests immediately below/at/above policy thresholds, including amount >= $10M, credit score, LTV, DTI, interest rate and mixed-case jurisdiction markers.
- [ ] Define an auditable result schema and mandatory human-review status for missing/conflicting risk-critical facts.

## Extraction and orchestration milestones

- [ ] Implement a bounded PDF/text adapter that retains page references and reports extraction failure; use original synthetic documents.
- [ ] Add a fake structured extraction adapter first; validate all model outputs and preserve nulls rather than inferred deal facts.
- [ ] Build an original sequential `extract -> deterministic policy -> risk -> report` baseline, with denial/escalation constraints enforced in code.
- [ ] Distinguish illustrative policy screening from real KYC/AML clearance; do not claim external screening that is absent.
- [ ] Later select reproducible Python versions and dependency locks. Reference notebook names `langchain`, `langchain-ollama`, `langgraph`, `pypdf`, `pydantic`, `fpdf2`; notebook runtime is optional for a new library/CLI.
- [ ] Live local-model path requires Ollama, a separately downloaded permitted model and tested hardware. Reference uses `gemma4:e4b`; availability/performance/license are unverified. No cloud key is referenced by the source.
- [ ] Add timeouts, input limits, structured failures and redacted logs before authorized model execution.

## Acceptance and release gates

- [ ] Pure rule/schema/extraction-contract tests need no model, keys, network or bundled Academy assets.
- [ ] Good, bad and ambiguous fixtures generate the expected deterministic policy result and human-review flags with exact numeric evidence.
- [ ] Missing terms never receive invented values; no recommendation implies a real lending approval.
- [ ] Evaluate extraction accuracy, policy correctness, false safe outcomes and failure handling; compare later V2 against the same fixtures.
- [ ] Add original README, architecture, CLI/library instructions, locked dependencies, fictional input and measured limitations.
- [ ] Review dependency/model/data rights, provenance and secrets. Keep Academy history untouched. Remove readiness marker only after release review; no push in preparation.


## Verified offline delivery

- [x] Original `deal_review.py` application and synthetic fixtures implemented.
- [x] 16 automated tests pass; 10/10 labeled synthetic cases match.
- [x] README, empty .env.example, .gitignore and offline evidence are present.
- [x] No source copying, package installation or paid/provider call.
- [ ] Live dependencies, real-provider quality and publication gates remain pending.


## Offline publication preparation

The broad integration checklist above remains a development plan. Publishing an honestly labeled offline MVP is a narrower release scope. See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for concrete local checks, pending owner sign-off and hosted-CI verification. Real models/providers remain incomplete and are not prerequisites for calling this specific release an offline simulation.
