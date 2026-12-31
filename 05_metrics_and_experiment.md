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

---

## 3. Stretch: Full Staged Rollout Plan

### Core Hypothesis
> *"If teams progress through **Shadow Mode → Assisted Review → Selective Auto-Approve** with transparent evidence citations and hard approval gates, **Week-3 active team retention** will rise from **32% (68% churn)** to **≥ 60%**, while keeping the **Silent Error Rate < 0.5%**."*

### Staged Rollout Matrix

| Stage | Who Gets It & What AI Can Do | Entry Gate (To Enter) | Exit / Rollback Trigger | Min. Sample Size & Window |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1: Shadow Mode** | All new pilot teams. AI scores real tickets silently in the background; humans see nothing and work normally. | Zero-config policy pasted + Day-1 onboarding completed. | **Promote** to Stage 2 if exact amount + citation agreement **≥ 90%** and critical errors **≤ 1%**. **Hold/Kill** if `< 85%` or any unflagged error `> ₹8,000` (`$100`). | **100 tickets / team** over **14 consecutive days** |
| **Stage 2: Assisted Review** | Pilot teams passing Stage 1. AI surfaces inline citations, conflict cards, and pre-drafted replies — **human clicks Approve** on every ticket. | Passed Stage 1 gate + lead acknowledges threshold rule. | **Promote** eligible low-risk ticket category to Stage 3 if **Override Rate < 12%** for 2 straight weeks, **Silent Error Rate < 0.5%**, and **Week-3 retention ≥ 60%**. **Rollback** to Stage 1 if Silent Error Rate hits `≥ 2%` in any 7-day window. | **200+ reviewed tickets / category** over **14–21 days** |
| **Stage 3: Selective Auto-Approve** | *Only* narrow, low-stakes, reversible categories (e.g., duplicate charges / net refunds **≤ ₹5,000** with 100% policy + ledger match and zero conflict). High-stakes (`> ₹40,000`) and conflicts **always stay human-gated**. | Passed Stage 2 gate + explicit Team Lead opt-in per category. | **Auto-pause category** back to Stage 2 immediately if **even 1 disputed/wrong auto-refund** occurs, or if 7-day customer reopen rate rises `> 1.5×` baseline. | **300+ auto-approved tickets** audited with **10% random human QA** over **30 days** |

### Sample-Size Logic (Why 100 → 200 → 300?)
- **Stage 1 (100 tickets):** With a target error rate ≤ 1%, 100 tickets gives a quick operational signal within 2 weeks for a mid-sized team (~8–15 refund/escalation tickets/day) — small enough to iterate fast, large enough to avoid promoting on a lucky 10-ticket streak.
- **Stage 2 (200 tickets per category):** Tightens the 95% confidence margin when verifying whether a specific ticket type's Silent Error Rate is truly `< 0.5%` (using the *rule of three*: seeing 0 errors in 200 tickets bounds the upper error rate around `3/200 = 1.5%`, giving evidence to trial *selective* low-value automation carefully).
- **Stage 3 (300+ tickets + 10% random QA):** Ongoing sampling detects silent policy drift (e.g., when someone updates the Help Center FAQ without telling the AI) without forcing leads to recheck 100% of routine tickets.
