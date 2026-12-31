# 03 — PRD & Strategy

> **Draft Status:** Initial version tailored to Customer Support Team Leads. Update wording & evidence after completing `01_user_research.md` and `02_competitive_teardown.md`.

## 1. Focus: Target Segment & Core Job-to-Be-Done
- **Target Segment:** Customer Support Team Leads at mid-sized B2B companies (10–50 support reps) who personally review refund and escalation tickets daily.
- **Core Job-to-Be-Done (JTBD):**
  > *"When a queue of refund and escalation tickets lands on my desk, I want to instantly see which AI recommendations are backed by clear policy evidence and which ones need my judgment—without rechecking every single ticket—so I can resolve issues fast without risking a costly or embarrassing refund error."*

## 2. Sprint Scope (1 AI Engineer + 1 Full-Stack Engineer · 4 Weeks)
To fix the Week-3 AI Trust Cliff, the team ships exactly **3 features**:

1. **Zero-Setup Quickstart ("First Real Ticket in < 2 Minutes")**
   - *Solves:* Slow time-to-value.
   - *What ships:* Paste one policy doc (or upload PDF/URL) + try 3 sample/live tickets immediately without configuring integrations, rules, or webhooks.
2. **Evidence-Backed Confidence & Conflict View**
   - *Solves:* Nobody knows when to check + silent errors.
   - *What ships:* Every draft refund/escalation card displays:
     - Status badge: **High Confidence (Verify-Fast)** vs **Needs Review** (never raw opaque percentages alone).
     - **Inline citations** quoting the exact policy line and ticket/order amount.
     - **Conflict alert** when two policy versions disagree, showing both side-by-side for the lead to pick.
3. **One-Click Override, Approval Gate & Live Audit/Trust Log**
   - *Solves:* Trust collapse after one mistake.
   - *What ships:* High-stakes actions (refunds above threshold) require explicit confirmation. Rejecting/editing an AI suggestion logs the reason in an **Audit Log** and updates a visible **Workspace Trust Score / Accuracy Trend**.

## 3. Anti-Roadmap (4 Attractive Features We Cut)

| Feature Cut | Reason Category | Why We Cut It |
| :--- | :--- | :--- |
| **Fully Autonomous Auto-Refunds on Day 1** | Risk | One silent wrong refund destroys team trust permanently (the exact Week-3 cliff cause). Must earn automation via Shadow Mode first. |
| **Deep CRM/Helpdesk Bi-Directional Sync (Zendesk/Intercom/Salesforce)** | Effort | Building and debugging OAuth + webhooks consumes most of a 4-week sprint before proving users trust the AI output itself. |
| **Custom Rule-Builder / No-Code Workflow Canvas** | User Evidence / Effort | Adds setup friction right when users need value in under 2 minutes. In `01_user_research.md`, **2/7 respondents (R2, R4)** cited *"too much setup work"* as the exact reason they avoided adopting a new tool. |
| **Multi-Language Ticket Support & Tone Personalization Sliders** | Effort / Focus | Nice-to-have polish that does not reduce wrong refund decisions or uncertainty about when to double-check. |

## 4. AI Failure Matrix

| Situation | Example | UX Pattern | Exact Microcopy | Fallback | Feedback Signal Captured |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Low confidence or unclear input** | Half-readable receipt/screenshot or vague ticket missing order ID | Amber **"Needs Review"** banner; AI pauses suggestion and highlights missing/blurry fields | *"Can't verify this refund safely yet — the receipt date and order ID aren't readable. Please check the highlighted fields before deciding."* | Route to manual review queue with empty decision field (no pre-filled amount) | `low_confidence_flag`, fields manually edited, time-to-resolve |
| **Sources conflict** | Two policy versions give different refund windows (7 days vs 14 days) | Split **Source Conflict Card** comparing both quotes with their "last updated" dates; forces explicit lead choice | *"Policy conflict detected: **Refund Policy v2 (7 days)** disagrees with **Help Center FAQ (14 days)**. Pick which policy applies to this ticket."* | No default refund amount selected; "Approve" button disabled until lead selects source | `selected_source_id`, `stale_policy_flagged` (sent to KB cleanup queue) |
| **User overrides the AI** | Lead rejects the suggested escalation or edits the refund amount | Inline **Override Reason Chips** (no modal wall) right after edit + instant audit log entry | *"Override saved. What should we learn from this? `[Wrong amount]` `[Policy exception]` `[Missing context]` `[Tone issue]`"* | Execute the lead's edited decision immediately; keep original AI draft collapsed in history | `override_event`, `diff_amount`, `override_reason_tag` |
| **High-stakes action that can't be undone** | Issuing a refund above threshold (e.g., > $500 / ₹40,000) or irreversible escalation | **Hard Confirmation Gate** showing exact amount, recipient, policy citation, and irreversible warning; requires deliberate confirm click | *"High-stakes action: You're issuing a **\$1,200 refund** to Acme Corp. This cannot be undone. Cited rule: **Enterprise SLA §4.2**. Confirm amount to proceed."* | Cancel returns ticket to draft state with zero action sent; optional "Save for VP approval" | `high_stakes_confirmed`, `high_stakes_cancelled`, `edit_before_confirm` |

### Stretch Cases Added
| Situation | Example | UX Pattern | Exact Microcopy | Fallback | Feedback Signal Captured |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Response slower than 8 seconds** | Payment ledger or policy lookup API times out during queue triage | Progressive **skeleton card** with a live elapsed-time label; at `8s`, switch to an actionable timeout banner so the lead is never blocked | *"Taking longer than usual to verify the payment ledger (>8s). You can keep waiting or review this ticket manually right now."* | **"Review Manually"** button loads the raw ticket + policy text immediately; AI draft attaches asynchronously in the background if it finishes later | `latency_ms`, `timeout_8s_hit`, `manual_bypass_clicked` |
| **Missing data** | Ticket has no Order ID, no payment timestamp, or missing discount/coupon field | **Inline Missing-Field Checklist** highlighting exact empty slots; blocks any pre-filled refund calculation until filled or requested from customer | *"Missing required details before we can calculate a safe refund: **Order ID** and **original payment amount**. Add them below or ask the customer in one click."* | One-click **"Request Missing Details"** draft reply that leaves status as *Awaiting Customer* (zero refund issued) | `missing_field_keys`, `customer_info_requested`, `manual_field_fill_rate` |
