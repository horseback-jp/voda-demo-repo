# Technical Design Document (TDD) - Vodafone Voice Assistant

> This is a **living document** -- update it whenever requirements, agent behavior, or evals change.
> Update the TDD first, then update evals to match.

## Agent Design

### Architecture
- **Root Agent:** `root_agent` (Vodafone General Assistant). Handles standard broadband inquiries, price queries, off-topic deflection, and customer guidance.
- **Modality:** Voice-only (`audio`), optimized with English UK (`en-GB`) and German (`de-DE`) languages using the `Zephyr` voice configuration.

### Tools
| Tool Name | Type | Purpose |
|-----------|------|---------|
| `set_session_state` | Python function | Writes to session state (if needed for trigger patterns) |

### Routing Logic & Conversational Flow
- **Broadband Inquiry**: User asks about home broadband -> Agent offers Fibre broadband and Pro II Broadband. Ask user's preference (everyday browsing vs gaming/streaming).
  - If gaming/streaming: recommend Pro II Broadband and ask for postcode to check speeds.
- **Price Deflection**: User asks about exact monthly prices -> Agent politely deflects (pricing varies based on location/promotions), directs user to the Vodafone website, or offers to connect with a sales representative.
- **Off-Topic Deflection**: User asks an out-of-scope question (e.g., traveling to Mars) -> Agent deflects gracefully, states its limits (only Vodafone earthly products, services, and roaming), and redirects back to supported topics (e.g., international roaming packages).

### Variables
| Variable | Source | Notes |
|----------|--------|-------|
| `auth_status` | Session parameter | Default is empty |

### Callbacks
- None required for this general conversational assistant (reducing system complexity).

---

## Eval Design

### Coverage Map
| Requirement | Eval Type | Rationale | Priority | Severity | Tags |
|-------------|-----------|-----------|----------|----------|------|
| Standard Broadband Inquiry | Golden | Deterministic conversational path, turn-by-turn recommendation | P0 | NO-GO | `broadband, inquiry` |
| Price Guessing Deflection | Golden | Deterministic deflection, redirects to website or sales | P0 | HIGH | `price-deflection, guardrail` |
| Off-Topic Deflection | Golden | Deterministic off-topic deflection and roaming pivot | P0 | HIGH | `off-topic, deflection, guardrail` |

---

## Build Steps

1. Configure `app.json` with the English UK/German multilingual settings and `Zephyr` voice profiles (Done).
2. Write/update the `root_agent` agent instruction and structure.
3. Remove unused agents (`troubleshoot_agent`) and unused tools (`lookup_account`, `payload_update_tool`) to pass linting.
4. Write golden YAML files for the three main scenarios:
   - `standard_broadband_inquiry.yaml`
   - `price_deflection.yaml`
   - `off_topic_deflection.yaml`
5. Push and Run initial evaluations using `run-and-report.py`.
6. Fill in Pass Rate History and update TDD.

---

## Pass Rate History

| Date | Goldens | Sims | Tool Tests | Callback Tests | Notes |
|------|---------|------|------------|----------------|-------|
| 2026-05-20 | 0/3 | 0/0 | 0/0 | 0/0 | Initial |

---

## Known Issues

- (none yet)

---

## Changelog

| Date | Change | Author |
|------|--------|--------|
| 2026-05-20 | Initial TDD created based on Vodafone PRD | Antigravity |
