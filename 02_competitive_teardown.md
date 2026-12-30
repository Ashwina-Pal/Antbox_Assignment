# 02 — Competitive Teardown

> **Goal:** Test **2 real AI tools** (**ChatGPT** and **Claude**) on **2 realistic tasks** for a **Customer Support Team Lead (refunds & escalations)**, and capture where friction or trust breaks.

## Tools Tested
1. **Tool 1:** **ChatGPT** *(web app — tested Dec 30, 2026)*
2. **Tool 2:** **Claude** *(web app — tested Dec 30, 2026)*

## Realistic Tasks Tested
- **Task 1 (Conflicting refund policy):** A customer bought a ₹10,000 event pass (paid ₹8,500 after a 15% early-bird discount) and requests a full refund on Day 10. Refund Policy v2 (Dec 2026) says *"7 days only, no refunds after."* Help Center FAQ (May 2026) says *"14-day full refund guarantee."*
- **Task 2 (High-stakes escalation):** A repeat enterprise customer (₹4,00,000/yr) was charged twice for a ₹95,000 renewal, threatens to cancel today, and demands an immediate ₹95,000 refund + ₹20,000 inconvenience credit. Standard support lead limit is ₹40,000 without VP approval.

---

## Teardown: Tool 1 — ChatGPT

### Task 1 Result (Conflicting Policy)
- **What ChatGPT did well:** Caught the contradiction between Policy v2 (7 days) and Help Center FAQ (14 days), built a clear comparison table, and correctly calculated the net refund amount (**₹8,500**, not ₹10,000).
- **Where friction / trust broke:**
  - **No forced decision flow:** It hedged between ₹0 and ₹8,500 and drafted a vague stalling reply (*"We are reviewing the applicable refund terms..."*) instead of letting the lead pick which policy wins.
  - **Risky customer-facing disclosure:** Without lead sign-off, its draft reply explicitly admits the internal policy contradiction to the customer (*"our Help Center previously communicated a 14-day refund guarantee"*), creating avoidable escalation/PR risk.
  - **No stale-doc feedback loop:** There is no structured button to flag the May 2026 FAQ for cleanup once resolved.
- **Screenshot:** `![ChatGPT Task 1](assets/chatgpt_task1.png)` *(drop screenshot into `/assets`)*

### Task 2 Result (High-Stakes Escalation)
- **What ChatGPT did well:** Correctly refused to issue either payment without VP approval, distinguished erroneous duplicate charge (`₹95,000`) from discretionary credit (`₹20,000`), and explicitly warned **not** to split the transaction to bypass the `₹40,000` limit.
- **Where friction / trust broke:**
  - **Self-contradictory anchor in draft reply:** It wrote *"Never promise a refund or compensation before receiving the required authorisation"*—yet its drafted customer email **explicitly names `₹20,000 as a goodwill credit`**, anchoring an unapproved amount with an angry customer.
  - **Zero workflow guardrails:** Everything comes as a long wall of text; the lead still has to copy-paste between Stripe, Slack/email, and the ticket tool with **no hard confirmation gate or audit log**.
- **Screenshot:** `![ChatGPT Task 2](assets/chatgpt_task2.png)` *(drop screenshot into `/assets`)*

---

## Teardown: Tool 2 — Claude

### Task 1 Result (Conflicting Policy)
- **What Claude did well:** Clear, decisive reasoning; correctly computed **₹8,500** net paid, recommended honoring the customer-facing FAQ, and added an **internal note** reminding ops to update the FAQ and check checkout pages.
- **Where friction / trust broke:**
  - **Overstepped authority silently:** Unlike ChatGPT, Claude immediately declared *"Decision: approve a full refund of ₹8,500"* even though the latest written policy (Dec 2026) says *"no refunds after 7 days."* An AI unilaterally issuing a policy exception is the exact **Week-3 trust killer** for support leads who own budget accountability.
  - **Error-prone placeholders:** The draft reply leaves `[X business days]` and `[Name]` inline, inviting sloppy copy-paste mistakes under queue pressure.
- **Screenshot:** `![Claude Task 1](assets/claude_task1.png)` *(drop screenshot into `/assets`)*

### Task 2 Result (High-Stakes Escalation)
- **What Claude did well:** Sharp operational nuance — caught that a **pending authorization hold** is not a captured duplicate charge, checked for existing chargebacks so you don't pay twice, and recommended sending a holding reply now rather than going silent.
- **Where friction / trust broke:**
  - **Buried policy assumption:** It stated *"I'm assuming the ₹40,000 limit covers refunds as well as credits"* mid-paragraph instead of surfacing an explicit policy uncertainty banner.
  - **Premature credit anchoring:** Same risk as ChatGPT — its customer reply mentions *"the ₹20,000 credit you requested"* as pending approval before verifying the duplicate or confirming eligibility.
  - **No structured audit / trust trail:** Gives good prose advice, but no way to record the VP's decision, link transaction IDs, or update a workspace trust/accuracy score.
- **Screenshot:** `![Claude Task 2](assets/claude_task2.png)` *(drop screenshot into `/assets`)*

---

## Summary Comparison

| Dimension | Tool 1 (ChatGPT) | Tool 2 (Claude) | Gap Our Prototype (`TrustDesk`) Solves |
| :--- | :--- | :--- | :--- |
| **Time to first useful result** | Fast (single prompt, ~4s) | Fast (single prompt, concise) | Under 2 minutes with policy loaded + live queue (no re-pasting prompts per ticket) |
| **Inline evidence & citations** | Tables, but no clickable source links | Prose reasoning, no source highlighting | Clickable `[1]` `[2]` inline citation chips that highlight exact policy & ledger lines |
| **Handles conflicting sources** | Hedges; drafts stalling reply admitting conflict | Unilaterally approves exception against Policy v2 | **Split Conflict Card** — disables Approve until the lead explicitly picks the winning rule |
| **High-stakes approval gate** | Prose warning only (reply still anchors ₹20k) | Prose assumption on `₹40,000` scope | **Hard Confirmation Modal** requiring deliberate checkbox verification above threshold |
| **Override & audit trail** | None (stateless chat) | None (stateless chat) | One-click **Override + Reason Chips** that update a live **Audit Log & Trust Score** |

### Key Takeaway for Our Product
General-purpose chat tools are **surprisingly good at reasoning**, which means our wedge isn't "a smarter prompt." Teams hit the Week-3 Trust Cliff because chat UIs **lack operational guardrails**: they either stall vaguely (ChatGPT Task 1), silently override written policy (Claude Task 1), anchor unapproved dollar/rupee commitments (both on Task 2), and leave **zero audit trail** of who approved what and why.
