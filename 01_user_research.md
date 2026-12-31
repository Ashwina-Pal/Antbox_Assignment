# 01 — User Research

> **Transparency note:** I received **7 real survey responses** (short of the 15+ target due to the deadline window). In keeping with the assignment's rule against fabricated data, **every number and quote below is verbatim from real student responses** — nothing has been padded or invented.

## 1. Research Overview
- **Method:** Structured anonymous Google Form survey
- **Sample size:** **n = 7** real responses *(noted honestly as a small directional sample, below the 15+ survey benchmark)*
- **Who they were:** University student Organizing Committee (OC) members who handled participant queries, registrations, cancellations, escalations, and refund coordination — used as an operational proxy for B2B Customer Support Team Leads.
- **Date collected:** 30 December 2026 (6:58 PM IST) – 31 December 2026 (02:26 AM IST)
- **Raw Data:** [assets/survey_responses.csv](assets/survey_responses.csv) · [Google Form Responses](https://docs.google.com/forms/d/1RfjMURmg-7Ht0YOeGAzpdRA24NmpVAcivS5Afliif_k/edit#responses)

## 2. Anonymised Notes & Exact Word-for-Word Quotes

| ID | OC Role | Most Time-Consuming Task | AI Usage | Trust After 1 Error (1–5) | Exact Quote — Real Failure / Handoff Mess-Up | Exact Quote — Feature That Builds Trust |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **R1** | Chairperson | Escalating edge cases to leads | Tried once or twice | **3** | *"Our registration sheet got out of sync with the finance team during a handoff, so a student's double-payment refund slipped through the cracks. They ended up messaging us upset, and we had to manually dig through UPI screenshots to send the money back right away"* | *"Showing the exact payment screenshot and the specific policy rule side by side so I can quickly verify the math before hitting approve."* |
| **R2** | Register work | Fixing registration mistakes | Tried once or twice | **2** | *"we negotiated"* | *"i trust"* |
| **R3** | On Spot organisation | Answering repeat participant queries | No, never | **1** | *"never really happened so idk"* | *"none."* |
| **R4** | Event coordination, registrations & query resolution | Answering repeat participant queries | Tried once or twice | **1** | *"Once, a registration issue was passed to the wrong team, which delayed the participant's refund. After clarification and proper communication, the issue was resolved ."* | *"An accurate verification system that checks refund policies and amounts before giving suggestions, with human approval for final decisions."* |
| **R5** | Head of the event | Answering repeat participant queries | Tried once or twice | **5** | *"NA"* | *"NA"* |
| **R6** | PR | Escalating edge cases to leads | Tried once or twice | **1** | *"AI often messes up background research/notice drafts leading to more customerside query than resolution"* | *"Admitting and remembering mistakes and making sure those or similar ones dont occur again"* |
| **R7** | Management | Handling refund/cancellation requests | Yes, regularly | **1** | *"During an event, a participant's issue was missed because of a communication gap between team members. We followed up directly, clarified the situation, and resolved it through proper coordination."* | *"A transparent activity log showing every action taken, with human approval required before processing refunds or making final escalation decisions."* |

## 3. Quantitative Survey Summary (`n = 7`)

- **Used ChatGPT or any AI/automation tool before?**
  - Tried it once or twice: **5 / 7 (71.4%)** — R1, R2, R4, R5, R6
  - Yes, regularly: **1 / 7 (14.3%)** — R7
  - No, never: **1 / 7 (14.3%)** — R3
- **Trust score after 1 wrong refund/policy answer (1 = stop immediately, 5 = keep trusting):**
  - **Mean:** `2.0 / 5` · **Median:** `1 / 5`
  - **4 / 7 (57.1%)** selected **1** (*stop using it immediately*); **5 / 7 (71.4%)** scored **≤ 2**.
- **Most time-consuming repetitive task:**
  - Answering repeat participant queries: **3 / 7 (42.9%)**
  - Escalating edge cases to leads: **2 / 7 (28.6%)**
  - Fixing registration mistakes: **1 / 7 (14.3%)**
  - Handling refund/cancellation requests: **1 / 7 (14.3%)**
- **What makes them double-check a draft manually?** *(multi-select)*
  - Involves money / refunds: **4 / 7** (R1, R2, R5, R6)
  - Looks overconfident: **3 / 7** (R2, R4, R7)
  - Past mistake: **2 / 7** (R1, R6)
  - Missing participant details: **1 / 7** (R6)
  - Compulsive behavior: **1 / 7** (R3)
- **What stopped them from using a new tool/bot?**
  - Didn't trust its answers: **3 / 7** (R3, R5, R6)
  - Hard to check if it was right: **2 / 7** (R1, R7)
  - Too much setup work: **2 / 7** (R2, R4)

## 4. Key Pain Points Synthesized
1. **Fragile trust after one error:** 57% would abandon an AI tool immediately after a single wrong refund or policy answer (`1/5`), echoing the assignment's Week-3 Trust Cliff.
2. **Overconfidence triggers manual rechecking:** Nearly half (3/7) specifically flagged *"looks overconfident"* as a reason to double-check, alongside *"involves money/refunds"* (4/7).
3. **Handoff & visibility gaps break real ops:** The sharpest real failure stories (R1, R4, R7) were all **silent handoff/sync failures** between people or sheets—not slow typing.
4. **Clear demand for auditability + side-by-side proof:** Respondents independently asked for the exact three mechanics in our prototype: side-by-side screenshot/policy verification (**R1**), mistake memory (**R6**), and a transparent activity log with human approval (**R4, R7**).

## 5. Assumptions Invalidated

| # | What I Believed Before | What Real Users Actually Showed | How It Changed My Product Direction |
| :--- | :--- | :--- | :--- |
| **1** | People who already use AI regularly are more forgiving of an occasional AI mistake than non-users. | The **only regular AI user (R7)** rated trust after one wrong refund answer a **1/5** (*stop immediately*), and **4/7** overall picked `1/5` regardless of prior AI experience. | Kept **mandatory human approval gates** and a **live Audit Log** as default safeguards for all teams instead of offering "auto-approve for power users" on Day 1. |
| **2** | The biggest time-sink is typing replies, so speeding up drafting is what wins teams back. | Even though 3/7 spend the most time on repeat queries, **every concrete refund failure story (R1, R4, R7)** was caused by **handoff gaps and unverified claims**, and **R6** noted bad AI drafts actually *create more* customer queries. | Prioritized **side-by-side evidence verification** (`R1`), **explicit uncertainty pauses**, and **zero-setup onboarding** (`R2, R4` cited too much setup work) over faster autonomous reply generation. |

## 6. Limitation to Note
With **n = 7** (including two brief/low-detail entries, R2 and R3, and one `NA`, R5), findings are **directional rather than statistically significant**. In a real sprint, I would pair these signals with 5–10 structured interviews of B2B Support Team Leads and validate in Week-1 Shadow Mode before committing beyond the initial 4-week build.
