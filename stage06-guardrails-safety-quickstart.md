# Tantor Stage 06: Guardrails & Safety Quickstart

Tantor Stage 06 (**Guardrails & Safety**) embeds automated safety checks and **Human-in-the-Loop (HITL)** oversight directly into the LLM Operations (LLM-OPS) gateway pipeline—protecting production traffic without slowing down safe requests.

---

## Architecture Overview

Every prompt and completion passes through four real-time verification layers before reaching the end user:

```mermaid
flowchart LR
    A[User Prompt] --> B[Input Guardrails <50ms]
    B --> C[PII Tokenization]
    C --> D[LLM Generation]
    D --> E[Output Guardrails & Bias Check]
    E -->|passed| F[Re-hydrate PII & Deliver]
    E -->|flagged / blocked| G[Stage 06 Review & Audit Log]
```

1. **Pre-LLM Input Guardrails (`< 50 ms`)**: Screens prompts for prompt injection, off-topic requests, and raw sensitive entities before inference.
2. **Bidirectional PII Masking**: Replaces sensitive fields (e.g., account numbers, PAN, Aadhaar) with reversible session tokens (`{ACCT_001}`) backed by an encrypted Redis token vault.
3. **Post-LLM Output Guardrails**: Evaluates faithfulness (DeBERTa-v3 NLI), toxicity, and hallucination severity ($H > 0.70$ triggers fallback/blocking).
4. **Bias & Compliance Monitoring**: Tracks Disparate Impact ($0.80 \le \text{DI} \le 1.25$) and maps telemetry to regulatory controls (DPDP Act 2023, RBI Master Directions, EU AI Act).

---

## Quickstart: Configuring & Inspecting Guardrails

### 1. Define a Guardrail Policy

Policies control which checks run and when a request is `passed`, `flagged` for human review, or `blocked`:

```json
{
  "guardrail_policy": "enterprise_compliance",
  "auto_approve_threshold": 0.92,
  "escalate_to_hitl": ["pii_detected", "bias_flag", "low_confidence"],
  "audit_log": true
}
```

### 2. Query Stage 06 Analytics & Intervention Logs

Tantor exposes pushdown PostgreSQL analytics endpoints for real-time fleet monitoring and human review triage:

```bash
# Fleet-wide pass rate, interventions, and top violated rules
GET /api/v1/stage06/analytics/overview?window=24h

# Model & combo safety leaderboard
GET /api/v1/stage06/analytics/leaderboard?window=7d

# Per-instance check-level trace logs (production traffic only)
GET /api/v1/stage06/analytics/instance/{target_id}?source=production
```

### 3. Review Flagged Interactions in the Workspace

Open **Stage 06: Guardrails & Safety** in the Tantor Command Center (`Stage06ModelWorkspace`) to:
- Monitor the fleet pass-rate gauge and intervention counts.
- Filter telemetry by **Tenant** or **Caller Source** (`Production`, `Playground`, `All`).
- Inspect `flagged` and `blocked` verdicts (`input_verdict`, `output_verdict`, `pii_verdict`, `bias_verdict`) with Zero Data Retention (ZDR) sanitized audit logs.

---

## Further Reading

- Backend modules: `LLM-OPS/Backend/app/stages/stage06_guardrails_safety/`
- Analytics API: `LLM-OPS/Backend/app/stages/stage06_guardrails_safety/api/analytics.py`
- Frontend Workspace: `LLM-OPS/Frontend/src/pages/Stages/Stage-6/Stage06ModelWorkspace.jsx`
