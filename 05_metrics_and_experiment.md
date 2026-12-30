# 05 — Metrics & Experiment Plan

## 1. Core Metrics

| Type | Metric | Definition | Baseline → Target (Time Window) |
| :--- | :--- | :--- | :--- |
| **North Star** | **Verified Resolution Rate without Recheck** | % of weekly refund/escalation tickets approved from an AI draft without full manual re-investigation, and zero post-approval correction within 14 days | Baseline: *established in Week-1 Shadow Mode (est. ~18%)* → **Target: 55%** by Week 4 |
| **Activation** | **First Cited Ticket Resolved in < 2 Min** | % of new signups who paste a policy, open a ticket, and complete 1 cited review/approval within 2 minutes of onboarding | Baseline: ~0% (multi-day setup) → **Target: ≥ 60%** on Day 1 |
| **Retention** | **Week-3 Active Team Retention** | % of beta teams actively reviewing ≥ 10 tickets/week in Week 3 (directly counters the 68% drop-off) | **Baseline: 32% retained (68% churn)** → **Target: ≥ 60% retained** by Week 3 |
| **AI Guardrail 1** | **Silent Error Rate** | % of AI-recommended tickets approved by a lead that later trigger a customer dispute, clawback, or refund adjustment | Target: **< 0.5%** per 100 approved refunds (tracked continuously over 14-day window) |
| **AI Guardrail 2** | **Override Rate** | % of AI suggestions where the lead rejects or changes the refund amount/action | Healthy band: **8%–20%** (if > 35%, model is untrustworthy; if ~0%, watch for rubber-stamping) |

## 2. Ship-or-Kill Rule: Shadow Mode → Assisted Review

Before showing live AI recommendations to a team (Assisted Review), the copilot runs in **Shadow Mode** (quietly scoring real tickets in the background while humans work normally).

- **Metric:** **Agreement Rate on High-Confidence Refund Amounts** (exact match on dollar/rupee amount AND policy citation against what the human Support Team Lead actually issued) + **Silent Error Rate on High-Confidence Bucket**
- **Threshold:**
  - **SHIP to Assisted Review** if Agreement Rate **≥ 90%** AND critical wrong-refund errors **≤ 1%** (with **0** missed high-stakes threshold flags).
  - **KILL / Hold in Shadow Mode** if Agreement Rate **< 85%** OR any unflagged refund error **> \$100** occurs.
- **Time Window:** Evaluated over **14 consecutive days** (minimum **100 real tickets** per pilot team) before promotion.
