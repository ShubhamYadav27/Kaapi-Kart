# Kaapi Kart — Xeno Implementation Requirement Analysis (Phase 1)

**Document ID:** `01_requirement_analysis.md`  
**Phase:** Phase 1 — Discovery & Requirement Analysis (Pre-Execution)  
**Source Material:** [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf) (`reference/KaapiKart.pdf`, 4 pages: Pages 1–4, Tasks 1–4, Appendix A & Appendix B; *note: earlier review prompt referenced `KaafiKart.pdf`, verified on disk as `KaapiKart.pdf`*)  
**Prepared By:** Senior Implementation Engineer & Technical Project Manager  
**Date:** 2026-12-03  
**Status:** Updated per COR-01–COR-06 — Ready for Final Phase 1 Sign-Off  

> [!IMPORTANT]
> **Phase 1 Boundary Notice:** Per Phase 1 governance, this document captures extracted requirements, data quality rules, loyalty rule mechanics/ambiguities, campaign rules, risks, and open questions. It intentionally **does not** execute Phase 2 deliverables (no final cleaned customer table or usable customer count, no calculated loyalty balances/tier for Ananya Rao, no drafted client email/WhatsApp copy, and no final PDF generation).

---

## 1. Executive Summary

Kaapi Kart—a coffee and snacks retail chain operating **12 physical stores** (8 in Bangalore, 4 in Chennai) and a **Shopify e-commerce website** with approximately **40,000 customers** from the past year—has contracted Xeno to launch three core capabilities within a **4-week go-live timeline**:

1. **Unified Customer Database (CDP):** Single customer view across all 12 stores and the Shopify website, keyed on mobile number.
2. **Omnichannel Marketing Campaigns:** WhatsApp and SMS campaign execution with consent enforcement.
3. **Simple Points-Based Loyalty Programme:** Base spend earn, Gold tier qualification and multiplier, annual birthday bonus, and return clawback rules.

Analysis of the source assignment (Pages 1–4) reveals high implementation feasibility within 4 weeks **provided** critical blockers are resolved early in Week 1:
- **Identity & Data Hygiene Risks:** Appendix A exposes mobile format fragmentation (`+91`, `91`, `0`, spaces), a cross-person mobile collision (`C002` Rahul Menon vs `C007` Arjun Nair sharing normalized mobile `9845011223` and DOB `1995-07-22`), truncated/unusable mobile (`C004`), synthetic test data (`C008`), malformed/missing emails (`C002`, `C005`), invalid/future/missing DOBs (`C004`, `C005`, `C006`), city naming variants (`Bangalore`/`Bengaluru`/`chennai`), and an out-of-store-footprint city (`Hyderabad` in `C009`).
- **Loyalty Precision & Cutover Gaps:** Appendix B rules leave several execution-critical edge cases unspecified—notably whether `1.5×` Gold rounding applies to pre-floored base points or raw `(bill / 10) * 1.5`, whether birthday bonus is flat or multiplied, how pre-go-live historical spend/points affect initial balances (directly relevant to Task 4's Adyar store zero-points escalation), and redemption/expiry parameters.
- **Commercial Scope Protection:** Task 4 introduces a post-go-live demand from Store Operations Head Suresh to launch a **referral programme** within one week, which is explicitly **outside Kaapi Kart's current contract** and must be routed through commercial change control without destabilizing hypercare.

---

## 2. Business & Functional Requirements

### 2.1 Project Management & Go-Live Planning (Task 1)
- **REQ-PM-001 (4-Week Go-Live Roadmap):** Produce a structured week-by-week (Weeks 1–4) implementation plan clearly assigning ownership between **Xeno** and **Kaapi Kart** across discovery, data migration, POS/Shopify integration, loyalty configuration, campaign/regulatory setup, UAT, store training, and production cutover.
- **REQ-PM-002 (Client Input & Dependency Schedule):** Define a complete checklist of client prerequisites (data exports, POS/Shopify credentials, WABA/DLT approvals, loyalty sign-offs, store staff attendance) with explicit due-by deadlines aligned to the 4-week timeline.
- **REQ-PM-003 (Risk Mitigation Plan):** Identify the top 3 schedule-threatening go-live risks and define concrete preventive/contingency mitigations for each.

### 2.2 Unified Customer Database & Data Migration (Scenario, Task 2, Appendix A)
- **REQ-DAT-001 (Mobile-First Primary Identity):** Configure Xeno CDP to uniquely identify customers across all 12 stores and the Shopify website by canonicalized mobile number.
- **REQ-DAT-002 (Data Defect Detection & Classification):** Audit customer ingestion data to detect every structural, semantic, formatting, uniqueness, and consent defect, mapping each defect to affected row IDs (`C001`–`C010` in sample; scaled to ~40,000 production records).
- **REQ-DAT-003 (Remediation Ownership Split):** Classify data defects into **Xeno-fixable** (deterministic syntax/format standardization and exact-person deduplication) versus **Client-escalated** (semantic ambiguities, invalid/missing keys, identity collisions, and test-account deletion confirmations), with explicit rationale.
- **REQ-DAT-004 (Data Cleansing & Canonical Output):** Establish standardized cleansing rules to output a clean, deduplicated, schema-compliant customer table ready for Xeno ingestion.
- **REQ-DAT-005 (Usable Customer Reconciliation):** Establish a deterministic reconciliation formula showing how raw input rows reduce to unique, usable customer profiles (accounting for merges, exclusions, and quarantined/unusable records).

### 2.3 Loyalty Programme Engine (Task 3a, Appendix B)
- **REQ-LOY-001 (Base Point Accrual):** Award `1 point` for every `₹10` of eligible bill amount, rounded down (`floor(bill_amount / 10)`).
- **REQ-LOY-002 (Calendar-Year Gold Tier Qualification):** Upgrade a customer to **Gold** tier once cumulative spend in the calendar year reaches `₹5,000`. The qualifying bill that reaches/crosses `₹5,000` earns **normal (1×) points**; all subsequent bills earn **`1.5×` points, rounded down**.
- **REQ-LOY-003 (Birthday Month Bonus):** Award a **100-point birthday bonus** on the customer's **first bill in their birthday month**, strictly once per calendar year.
- **REQ-LOY-004 (Return Clawback & Tier Retention):** Deduct points earned on any returned bill when a return transaction is recorded. Gold status, once achieved, remains active through **31 December** of that calendar year.
- **REQ-LOY-005 (Loyalty Rule Confirmation Gate):** Document and resolve critical loyalty configuration ambiguities with Neha (minimum 2 formal confirmation questions required by Task 3) prior to production rule lock.

### 2.4 Campaigns & Consent Management (Scenario, Task 3b)
- **REQ-CMP-001 (60-Day Win-Back Segmentation):** Identify customers who have not made a purchase/visit across **any** channel (all 12 stores + Shopify website) in the last 60 days, while enforcing exclusion rules (recent buyers, invalid contacts, test records, opted-out users).
- **REQ-CMP-002 (Consent-Gated Channel Selection & Scheduling):** Enforce channel opt-in checks (`WhatsApp opt-in = Yes` mandatory for WhatsApp sends) and define optimal dispatch channel(s) and send timing/cadence.
- **REQ-CMP-003 (WhatsApp Template Compliance):** Author a WhatsApp win-back message strictly **under 300 characters** that aligns with Kaapi Kart's brand voice and Meta template requirements.
- **REQ-CMP-004 (Campaign Effectiveness & Attribution):** Define measurable KPIs and attribution methodology (conversion window, incremental lift/control group, revenue/redemption tracking, opt-out monitoring) to evaluate campaign ROI.

### 2.5 Post-Go-Live Support & Scope Governance (Task 4)
- **REQ-COM-001 (Adyar Zero-Points Incident Triage):** Define investigation workflow and client response addressing Suresh's Adyar store incident ("regular customer told she has zero points despite buying last week"), detailing specific diagnostic checks and a committed SLA for follow-up.
- **REQ-COM-002 (Out-of-Scope Commercial Handling):** Respond professionally to Suresh's request to launch a referral programme next week—clarifying contractual exclusion, protecting go-live stability, and proposing a structured commercial/scoping next step via Xeno Account Management (copying Neha).

### 2.6 Operations & Store Readiness (Scenario, Task 1, Task 4)
- **REQ-OPS-001 (POS/Shopify, Regulatory & Store Staff Readiness):** Ensure technical integration readiness across all 12 store POS terminals (8 Bangalore, 4 Chennai) and Shopify, initiate/complete Meta WABA and TRAI DLT registrations ahead of launch, and deliver store cashier SOP training (mobile lookup/capture and return handling) prior to Week 4 cutover.

### 2.7 Assignment Packaging & Deliverable Governance (Page 1)
- **REQ-DOC-001 (Single Submission PDF):** Package all Phase 2/3 outputs (Tasks 1–4, including Task 2 cleaned table and Task 3a tabular/screenshot workings) into one concise PDF named `FirstName_LastName_College`, with explicit assumptions stated wherever requirements are unclear.

---

## 3. Operational Considerations

### 3.1 Four-Week Implementation Cadence (Target Operating Model)
| Week | Primary Focus | Xeno Responsibilities | Kaapi Kart Responsibilities |
| :--- | :--- | :--- | :--- |
| **Week 1** | Kickoff, Data Audit & Regulatory Initiation | Run kickoff; audit sample & ~40k export; share data issue log; initiate WABA/DLT onboarding; confirm loyalty edge cases. | Share full ~40k customer export, POS/Shopify specs, brand/WABA/DLT docs; clarify data anomalies (`C002`/`C007`, etc.) & loyalty questions. |
| **Week 2** | Integrations, Cleansing & Configuration | Apply approved cleansing/dedup rules; integrate Shopify & 12-store POS; configure loyalty rules & win-back workflow; submit WhatsApp/SMS templates. | Resolve client-side data fixes; provide POS/Shopify sandbox/API access across 8 Bangalore + 4 Chennai stores; approve WhatsApp/SMS copy. |
| **Week 3** | UAT, Store Readiness & Dry Run | Execute end-to-end UAT (earn, Gold upgrade, birthday bonus, return reversal, cross-channel merge); validate opt-in gating; support store training. | Sign off UAT test cases; coordinate store managers (via Suresh) for POS lookup/mobile capture training across all 12 stores. |
| **Week 4** | Cutover, Go-Live & Hypercare | Run delta customer/transaction sync; flip integrations & loyalty live; monitor sync latency & campaign triggers; lead 7-day hypercare SLA. | Freeze legacy exports during cutover; enforce POS mobile capture SOPs in stores; route post-launch exceptions via defined SLA channel. |

### 3.2 Store & Omnichannel Operations
- **POS Standardization (12 Stores):** Store cashiers in Bangalore (8 stores: e.g., Indiranagar, Koramangala) and Chennai (4 stores: e.g., T Nagar, Adyar) must capture and look up normalized 10-digit mobile numbers consistently to prevent duplicate profiles or "zero-points" lookup failures.
- **Online-Offline Parity (Shopify + POS):** Customers purchasing on Shopify (including non-store cities such as Hyderabad, per `C009`) and in stores share one wallet/tier state; returns initiated in one store (`B6` at Koramangala returning `B4` from Koramangala, or cross-store/web returns) must sync near real-time to adjust points accurately.
- **Regulatory Lead Times (India Messaging):** Meta WhatsApp Business API (WABA) business verification/template approval and TRAI DLT registration for SMS headers/templates typically require 5–15 business days *(industry estimate / planning assumption)*; both must start on Day 1 of Week 1 to avoid blocking Week 4 campaigns.
- **Hypercare SLA & Triage (Post-Go-Live):** Store-facing issues reported by Suresh (like Adyar's zero-points incident 3 days post-launch) require immediate diagnostic ownership, a committed SLA (**2–4 hours** initial response/L2 triage trigger; **24 hours** full root-cause resolution once receipt details are provided), and verification across: (a) POS sync lag/outage at Adyar, (b) pre-go-live vs post-go-live cutover boundary ("bought last week"), (c) mobile prefix formatting mismatch during POS lookup, (d) unlinked guest billing, or (e) prior return reversal.

---

## 4. Data Analysis & Migration Requirements (Appendix A)

> [!NOTE]
> The findings below document **observed defects and engineering rules** from the 10-row sample (`C001`–`C010`) in Appendix A. No cleaned dataset or final usable headcount is generated in Phase 1.

### 4.1 Observed Data Defect Inventory (Appendix A: `C001`–`C010`)
| Defect Category | Affected Row(s) | Observed Evidence in Appendix A | Impact on Xeno / Loyalty / Campaigns | Remediation Classification |
| :--- | :--- | :--- | :--- | :--- |
| **Mobile format inconsistencies** | `C002`, `C003`, `C007` | `C002`: `+91 98450 11223`; `C003`: `919876543210`; `C007`: `09845011223` (vs 10-digit `9876543210` in `C001`) | Breaks exact-match identity resolution & POS lookup if not canonicalized | **Xeno-fixable** (deterministic normalization to canonical 10-digit `^[6-9]\d{9}$` per §11 Assumption #1) |
| **Same-person cross-channel duplicate** | `C001`, `C003` | Both are `Ananya Rao`, `ananya.rao@gmail.com`, DOB `14-03-1998` / `14/03/1998`, `Bangalore`, normalized mobile `9876543210`, sources `Store – Indiranagar` & `Website` | Splits spend, points, and Gold qualification across two IDs if unmerged | **Xeno-fixable** (merge into single unified profile retaining multi-channel history, with client sign-off on merge precedence) |
| **Cross-person mobile collision (High Severity)** | `C002`, `C007` | `C002` (`Rahul Menon`, `rahul.m@yahoo`, `Website`) and `C007` (`Arjun Nair`, `arjun.nair@gmail.com`, `Store – Koramangala`) both normalize to **`9845011223`** and share DOB `22-07-1995` & city `Bengaluru`/`Bangalore` | Since Xeno keys strictly by mobile, blindly merging risks corrupting identity/loyalty ownership or misrouting messages | **Client-escalated (Mandatory)** — cannot safely auto-merge or discard without Kaapi Kart confirming whether it is one customer with two names/aliases, a shared phone, or a POS data-entry typo |
| **Invalid / truncated mobile number** | `C004` | `Priya S` has mobile `98765` (5 digits) | Unusable as Xeno primary key; impossible to target via SMS/WhatsApp or look up in POS | **Client-escalated** (client must supply valid 10-digit number from POS/receipts, else quarantine/exclude) |
| **Synthetic / QA test account** | `C008` | `Test User`, `9999999999`, `test@kaapikart.in`, `01-01-1990`, `Store – Indiranagar` | Pollutes production customer counts, loyalty liability, and campaign sends | **Client-escalated** (confirm & purge/exclude from production migration; verify no other `test@kaapikart.in` or dummy patterns exist in 40k dataset) |
| **Malformed / missing email** | `C002`, `C005` | `C002`: `rahul.m@yahoo` (missing TLD); `C005`: blank email | Does not block mobile-keyed Xeno profile, but fails email validation/delivery if email channel is ever used | **Client-escalated** for correction (or null invalid email pending client fix so ingestion validator does not reject the row) |
| **DOB format variance** | `C001`–`C003`, `C006`–`C010` | Mix of `DD-MM-YYYY` (`14-03-1998`), `YYYY-MM-DD` (`1995-07-22`), and `DD/MM/YYYY` (`14/03/1998`) | Parser failure or month/day transposition bugs affecting birthday bonus eligibility | **Xeno-fixable** (standardize unambiguously formatted dates to ISO `YYYY-MM-DD`, flagging ambiguous `DD/MM` vs `MM/DD` inputs) |
| **Impossible / future / missing DOB** | `C004`, `C005`, `C006` | `C004`: `31-02-1999` (invalid calendar date); `C005`: blank; `C006`: `05-11-2027` (future year) | Prevents accurate **Rule 3 birthday bonus** trigger and fails strict date schema validation | **Client-escalated** (null out invalid DOBs on ingestion if permitted so valid mobile accounts aren't blocked, and request corrected DOBs from Kaapi Kart) |
| **City naming & casing inconsistency** | `C002`, `C005` | `C002`: `Bengaluru` vs `Bangalore`; `C005`: `chennai` vs `Chennai` | Fragments city-level segmentation and store/regional reporting | **Xeno-fixable** (canonicalize casing and map `Bengaluru` -> `Bangalore` per client naming convention) |
| **Out-of-store-footprint city** | `C009` | `Sneha Reddy`, `Hyderabad`, `Source = Website` | Not an error per se (Shopify ships nationally), but requires campaign segmentation rule so store-only BLR/CHE promos aren't misfired | **Client-clarification** (confirm national shipping & whether non-store cities receive web-only offers) |
| **WhatsApp opt-out records** | `C004`, `C009` | `WhatsApp opt-in = No` | Must be respected as hard suppression on WhatsApp campaigns | **System-enforced** (preserve `No` flag; never default to `Yes`) |

### 4.2 Scaled Migration Implications (~40,000 Customers)
- The 10-row sample reveals a high defect density across formatting, identity collisions, dummy accounts, and date corruption. Extrapolating to ~40,000 records requires an **automated pre-ingestion profiling script** in Week 1 to quantify duplicate rates, collision counts, dummy patterns (`9999999999`, `0000000000`, `@kaapikart.in`), and invalid DOBs before bulk import.
- A **Conflict Resolution Policy** (survivorship rules for Name, Email, DOB, City, and most restrictive Opt-In when merging duplicate mobiles) must be signed off by Neha before production load.

---

## 5. Loyalty Programme Requirements & Edge Cases (Appendix B)

> [!NOTE]
> Per Phase 1 scope, **no point values, running balances, or final tier for Ananya Rao's 2026 bills (`B1`–`B6`) are calculated here**. This section specifies the rule mechanics and edge cases requiring confirmation before implementation.

### 5.1 Rule Breakdown (Appendix B)
1. **Base Earn (Rule 1):** `1 point` per `₹10` of bill amount, rounded down (reference example: `₹735` -> `73` points).
2. **Gold Tier Threshold & Earn Rate (Rule 2):**
   - Calendar-year cumulative spend threshold: `₹5,000`.
   - Qualifying transition bill (the bill that brings cumulative calendar-year spend to/above `₹5,000`) earns **normal (1×) points**.
   - Every eligible purchase bill **after** reaching Gold earns **`1.5×` points, rounded down**.
3. **Birthday Bonus (Rule 3):**
   - **100 bonus points** awarded once per calendar year on the **first bill in the customer's birthday month** (requires valid DOB month on profile).
4. **Return Reversal & Tier Persistence (Rule 4):**
   - Returned bill (`Type = Return of <Bill>`) claws back the points earned on the original bill.
   - Gold tier status, once achieved, persists until **31 December** of that calendar year.

### 5.2 Identified Ambiguities & Design Questions (Blocking Rule Lock)
1. **`1.5×` Gold Multiplier Rounding Order (Critical Precision Rule):** Does "1.5× points, rounded down" compute `floor(base_points * 1.5)` (i.e., `floor(floor(bill / 10) * 1.5)`) or `floor((bill / 10) * 1.5)`? For example, on `₹735` (`B5`), `floor(73 * 1.5) = 109` vs `floor(73.5 * 1.5) = 110`. The platform rule engine must enforce one deterministic formula.
2. **Birthday Bonus Interaction with Gold Multiplier & Returns:**
   - Is the 100-point birthday bonus a flat `+100` addition, or subject to `1.5×` if the customer is already Gold?
   - If the first bill in the birthday month is later returned, is the 100-point bonus clawed back? And if clawed back, does a subsequent purchase in the same birthday month re-trigger the bonus?
   - Is there a minimum qualifying bill amount to trigger the birthday bonus (e.g., any bill `> ₹0` vs `>= ₹10`), and how are retroactive DOB updates applied mid-month after a purchase has already occurred?
3. **Qualifying Spend Definition (`₹5,000` Threshold):** Is cumulative spend calculated on gross bill value (including GST/shipping) or net invoice value excluding taxes/discounts/redeemed points? How do returns affect cumulative spend tracking if a return occurs *after* Gold is reached (given Gold status itself stays until Dec 31)?
4. **Historical Data Backfill vs Fresh Start at Go-Live:** Are pre-go-live 2026 transactions being backfilled into Xeno to compute opening Gold status and point balances for the ~40,000 existing customers, or do points start at `0` on Go-Live? *(Directly impacts Task 4's Adyar customer complaint.)*
5. **Unspecified Lifecycle Rules (Missing from Appendix B):**
   - **Redemption mechanics:** Point-to-rupee value (e.g., 1 pt = ₹1 or ₹0.50), minimum bill/points to redeem, max redemption cap per bill, and whether points redeemed reduce earnable spend.
   - **Point expiry:** Expiry window (e.g., 12 months rolling vs calendar year-end) vs non-expiring points.
   - **Negative balance policy:** What happens if a customer redeems points and subsequently returns the qualifying bill?

---

## 6. Campaign Eligibility, Consent & Measurement Requirements (Task 3b)

### 6.1 60-Day Win-Back Audience Rules
- **Inclusion Criteria:**
  - Valid, deduplicated customer profile with a reachable canonical mobile number.
  - Last completed (non-returned) purchase across **all** channels (12 stores + Shopify website) occurred `>= 60` days prior to campaign evaluation date (confirm exact boundary `> 60` vs `>= 60` days).
- **Mandatory Exclusion Criteria:**
  - Customers with any purchase in the last 60 days on *either* POS or Shopify (prevents embarrassing "we miss you" messages to active omnichannel buyers).
  - Test/internal records (`C008` / `@kaapikart.in` / dummy phones).
  - Invalid/unparseable mobile numbers (`C004` `98765`).
  - Consent suppression: Exclude `WhatsApp opt-in = No` (or missing/unknown) from WhatsApp delivery.
  - Channel/offer mismatch: Clarify whether Website-only out-of-footprint customers (e.g., `C009` in Hyderabad) should receive a Shopify-redeemable win-back offer or be excluded from store-only offers.
  - Frequency cap / holdout control group (e.g., 5–10% holdout if measuring incremental lift).

### 6.2 Channel, Timing, Copy & Measurement Constraints
- **Channel Strategy:** WhatsApp primary for opted-in users; clarify with Neha whether SMS fallback is desired/permitted (subject to TRAI DLT template approval and DND/promotional SMS rules) for `WhatsApp opt-in = No` users.
- **Timing & Automation:** Automated rolling daily/weekly journey trigger at Day 60 of inactivity rather than a one-time manual blast; schedule send window during mid-morning (`10:30–11:30 AM`) or afternoon coffee break (`3:30–4:30 PM`) IST, respecting quiet hours.
- **Message Constraints:** Strict `< 300 characters` WhatsApp copy with clear brand identifier ("Kaapi Kart"), incentive/CTA (to be confirmed with Neha—e.g., bonus points or discount), and compliant opt-out option if required by Meta template category.
- **Measurement Framework:** Track Delivery Rate, Read Rate, Link Click-Through Rate (for Shopify), Offer Redemption / Repeat Visit Rate within a 7–14 day attribution window (across POS & Shopify), Incremental Revenue vs Control Group, and Opt-Out / Block Rate.

---

## 7. Stakeholder Matrix & RACI

| Stakeholder | Role / Organization | Interest & Authority | RACI Accountability |
| :--- | :--- | :--- | :--- |
| **Neha** | Marketing Manager, Kaapi Kart (Primary Client Contact) | Owns go-live timeline, customer data sign-off, loyalty rule confirmation, campaign approvals, brand tone | **A/C** for loyalty rules, campaigns, data remediation decisions, WhatsApp/SMS approvals |
| **Suresh** | Store Operations Head, Kaapi Kart | Owns 12 stores (8 BLR, 4 CHE), cashier SOPs, POS reliability, post-go-live store escalations & ad-hoc feature requests | **C/I** during build; **R** for store staff training & POS SOP rollout; escalation contact in hypercare |
| **Kaapi Kart IT / Shopify & POS Admin** *(Implicit)* | Technical Contact, Kaapi Kart | Provides POS/Shopify API access, full ~40k customer export, test data cleanup, Adyar POS diagnostics | **R** for source data exports & system credentials/webhooks |
| **Xeno Implementation Intern / Lead** *(Us)* | Delivery Lead, Xeno | Owns 4-week plan, data audit, Xeno configuration, UAT, client comms, risk tracking, hypercare triage | **R/A** for implementation plan, data rules, loyalty/campaign setup, client updates |
| **Xeno Account Manager / Support** *(Implicit)* | Commercial & L2 Support, Xeno | Handles contract scope changes (Referral Programme) & deep platform/POS connector bugs | **R** for commercial SOW addendum (referral) & L2 engineering escalation |

---

## 8. Project Scope & Change Control

### 8.1 In-Scope (Contracted for 4-Week Go-Live)
1. Unified Customer Database in Xeno ingesting ~40,000 historical customers + live data from 12 physical stores (8 Bangalore, 4 Chennai) and 1 Shopify website, keyed by mobile number.
2. Data quality audit, standardization, and deduplication rules applied prior to cutover.
3. Configuration of the 4-rule points-based loyalty programme (Base earn, Calendar-year Gold tier & 1.5× earn, Birthday month 100-point bonus, Return reversal & Dec 31 Gold retention).
4. Setup of WhatsApp and SMS campaign capability, including the 60-day Win-Back campaign and consent enforcement.
5. Client onboarding governance, store readiness support, 4-week go-live execution, and post-go-live hypercare triage.

### 8.2 Out-of-Scope (Excluded Unless Contractually Amended)
1. **Referral Programme** (requested post-go-live by Suresh in Task 4 — explicitly outside current contract; requires commercial scoping & separate timeline after hypercare).
2. **Uncontracted Loyalty Features** unless explicitly approved/supported in current tier (e.g., multi-tier Platinum levels, coalition loyalty, gift cards).
3. **Manual Field-Level Data Entry by Xeno** for missing/corrupted client records (e.g., guessing `C004` Priya S's missing digits or `C006` Meera Iyer's true birth year).
4. **Custom POS Software Development** outside standard Xeno POS/Shopify integration connectors.

---

## 9. Dependencies

| ID | Dependency | Owner | Needed By | Impact if Delayed |
| :--- | :--- | :--- | :--- | :--- |
| **DEP-01** | Full ~40,000 customer export + transaction history (if backfilling) | Kaapi Kart IT / Neha | Week 1, Day 3 | Delays data profiling, deduplication, and cutover rehearsal |
| **DEP-02** | Clarification of Appendix A data anomalies (`C002`/`C007` collision, `C004`, `C005`, `C006`, `C008`) | Neha / Kaapi Kart Ops | Week 1, Day 5 | Blocks clean profile load or risks corrupting customer records |
| **DEP-03** | Meta WABA verification & TRAI DLT SMS header/template registration | Kaapi Kart (docs) + Xeno (submission) | Initiate Week 1, Day 1; Approved by Week 3 | Prevents live WhatsApp/SMS campaign launch in Week 4 |
| **DEP-04** | Shopify API credentials & 12-store POS integration specs/access | Kaapi Kart IT / POS Vendor | Week 1, Day 4 | Blocks real-time sync build (Week 2) and UAT (Week 3) |
| **DEP-05** | Written sign-off on Loyalty Rule ambiguities (1.5× rounding, backfill, redemption, birthday edge cases) | Neha | Week 1, Day 5 | Risks wrong point calculations and customer complaints (e.g., Adyar incident) |
| **DEP-06** | Store manager/cashier training slots across 8 BLR + 4 CHE stores | Suresh | Week 3, Day 3 | Causes POS lookup errors, zero-point complaints, and dirty new mobile capture |
| **DEP-07** | Xeno Account Manager engagement for Referral Programme SOW | Xeno AM *(Implicit — TBD)* | Post-Go-Live Week 1 | Unmanaged scope creep or strained client relationship with Suresh |
| **DEP-08** | External third-party POS vendor API enablement, whitelisting & rate-limit clearance | External POS Vendor / Kaapi Kart IT | Week 1, Day 5 | Delays 12-store POS sync build even if Kaapi Kart approves integration |
| **DEP-09** | Shopify store plan permissions (customer/order webhooks & cart/checkout loyalty extension access) | Shopify / Kaapi Kart IT | Week 1, Day 4 | Limits real-time online order accrual or web point redemption UX |
| **DEP-10** | WhatsApp Business Solution Provider (BSP) onboarding & TRAI DLT Principal Entity / Telemarketer binding | Meta BSP / SMS Aggregator / Xeno | Week 1, Day 2 | Blocks WABA/DLT template submission (`DEP-03`) and Week 4 campaign sends |

---

## 10. Risk Register

> [!NOTE]
> Per Task 1 Item 3 (`REQ-PM-003`), **`RSK-01`, `RSK-02`, and `RSK-03`** represent the **Top 3 Go-Live Delay Risks**; `RSK-04`–`RSK-06` are **Secondary / Post-Launch Risks** tracked across hypercare and governance.

| Risk ID | Risk Description | Likelihood | Impact | Mitigation Strategy | Contingency / Trigger Plan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-01** *(Top 3 — #1)* | **WABA / DLT Regulatory Approval Delay:** Meta WhatsApp or TRAI DLT approvals stall beyond Week 3, blocking campaign launch. | High | High | Start DLT/WABA paperwork on Day 1 of Week 1; use pre-vetted compliant template phrasing. | Launch Unified CDP + Loyalty on schedule in Week 4; phase campaign activation immediately upon regulatory clearance. |
| **RSK-02** *(Top 3 — #2)* | **POS / Shopify Sync or Mobile Lookup Failure Across 12 Stores:** Unstable store POS connectors, sync latency, or prefix mismatches cause wrong/zero points at billing (as seen at Adyar in Task 4). | Medium | High | Enforce canonical mobile normalization at POS API layer; execute per-store UAT across BLR & CHE in Week 3; monitor store sync heartbeats daily during hypercare. | Trigger L2 triage within 2 hours of store report (initial response within 2–4h, RCA within 24h); run manual reconciliation/point credit batch once root cause is fixed. |
| **RSK-03** *(Top 3 — #3)* | **Dirty Historical Data & Identity Collisions (~40k Scale):** Unresolved mobile collisions (`C002`/`C007` pattern), test accounts, and corrupt DOBs corrupt loyalty balances or cause mis-targeted messages. | High | High | Run automated profiling in Week 1; quarantine ambiguous rows rather than auto-merging; require explicit client sign-off on conflict rules before cutover. | Hold quarantined records in staging until Kaapi Kart verifies; exclude unverified rows from launch campaigns. |
| **RSK-04** *(Secondary)* | **Loyalty Rule Misalignment & Cutover Expectation Gap:** Unclarified `1.5×` rounding, return handling, or pre-go-live historical purchase cutoff triggers customer disputes post-launch. | Medium | High | Lock written loyalty specification (including backfill cutoff date) with Neha in Week 1 and validate via UAT test cases in Week 3. | Communicate cutover cutoff transparently to store staff; execute approved retroactive point adjustment if backfill policy changes. |
| **RSK-05** *(Secondary)* | **Store Staff Adoption & Consent Non-Compliance:** Cashiers skip mobile capture, enter dummy numbers (`9999999999`), or message opted-out users. | Medium | Medium | Conduct mandatory 12-store POS SOP training with Suresh in Week 3; block dummy numbers via POS/CDP validation; hard-enforce opt-in filter in Xeno. | Audit store-wise capture quality in Week 4 hypercare; retrain outlier stores (e.g., Adyar/Indiranagar). |
| **RSK-06** *(Post-Launch)* | **Post-Go-Live Scope Creep (Referral Programme):** Uncontracted ad-hoc requests from Suresh disrupt hypercare focus or create unapproved commitments. | High | Medium | Enforce clear SOW boundary in kickoff & written communications; route new feature requests to Xeno Account Manager for structured pricing/timeline. | Defer referral scoping until 7-day hypercare stabilization completes; deliver formal proposal via AM. |

---

## 11. Assumptions (Approved Baseline for Phase 1–2 Execution)

Because the assignment explicitly states *"State your assumptions wherever something is unclear"*, the following approved baseline assumptions govern Phase 2 execution (and remain open for formal client confirmation in production):
1. **Canonical Mobile Format:** Valid Indian mobile numbers are 10-digit strings matching `^[6-9]\d{9}$`, normalized consistently across POS and Shopify before deduplication and lookup.
2. **`C002` / `C007` Collision Policy:** Quarantine both `C002` (Rahul Menon) and `C007` (Arjun Nair) pending client identity verification. Do **not** merge them and do **not** count them as usable profiles in Task 2.
3. **Loyalty `1.5×` Multiplier Formula:** Calculate post-Gold points as `floor(base_points * 1.5)`, where `base_points = floor(bill_amount / 10)`.
4. **Birthday Bonus Rule:** Award a flat `+100` points once per calendar year on the first bill in the customer's birthday month; do **not** multiply by Gold `1.5×` status.
5. **Opt-In & SMS Consent Governance:** When `WhatsApp opt-in = No`, suppress WhatsApp messages strictly. Do **not** assume SMS consent or send SMS without separately verified SMS consent.
6. **`C009` Hyderabad Treatment:** Retain `C009` (Sneha Reddy) as a valid Shopify website customer in the unified database, but do **not** target her with store-only offers (and exclude from WhatsApp due to `WhatsApp opt-in = No`).
7. **Invalid or Missing DOB Handling:** Retain a customer profile if its canonical mobile number is valid (`^[6-9]\d{9}$`), leaving invalid/future/missing DOBs (`C005`, `C006`) blank/flagged until Kaapi Kart confirms the correct value (birthday bonus stays inactive until valid DOB is supplied).
8. **Test Account Exclusion (`C008`):** Exclude `C008` (`Test User`, `9999999999`, `test@kaapikart.in`) as a synthetic test account, subject to the documented test-account assumption.
9. **Win-Back Eligibility Boundary:** Define 60-day win-back eligibility as at least 60 days since the last completed (non-returned) purchase across all channels (`>= 60` days).
10. **Uniform POS Platform Verification:** Assume a uniform POS platform across all 12 stores (8 Bangalore, 4 Chennai) for baseline planning, flagged as a mandatory **Week 1, Day 1** technical verification item.
11. **Go-Live Cutover, Offer & Sample Continuity:** Unless Neha requests historical 2026 backfill, production loyalty accrual begins at Go-Live; Task 3b WhatsApp copy uses a modular `< 300`-character offer placeholder pending Neha's incentive choice; and Appendix B (`B1`–`B6`) belongs to the unified Ananya Rao profile (`C001`/`C003`, mobile `9876543210`, DOB `14-03-1998`, birthday month = March).

---

## 12. Open Questions for Client & Internal Alignment

### For Neha (Marketing Manager — Blocking Production Setup)
1. **Loyalty `1.5×` Rounding & Bonus Rule:** For Gold customers (`>= ₹5,000` cumulative annual spend, per Rule 2 *"reaches ₹5,000"*), should `1.5×` points be calculated as `floor(floor(bill / 10) * 1.5)` or `floor((bill / 10) * 1.5)`? Also, confirm that the 100-point birthday bonus stays flat for Gold members, specify any minimum bill threshold, and clarify whether returning the first birthday-month bill claws back or re-triggers the bonus.
2. **Historical Spend/Points Backfill & Redemption/Expiry:** Should pre-go-live 2026 transactions (from the ~40,000 customer base) be backfilled to establish opening point balances and Gold tiers at launch, or do customers start at 0 points on Go-Live? What are the point redemption value (₹/point), minimum redemption threshold, and point expiry rules?
3. **Appendix A Collision & Anomaly Resolution:** For `C002` (Rahul Menon) and `C007` (Arjun Nair), which share mobile `9845011223` and DOB `22-07-1995`, are they one person or two individuals with a typo/shared phone? Also, please confirm deletion of `C008` (`Test User`), valid mobile for `C004` (`Priya S`), valid DOBs for `C004`/`C005`/`C006`, and `C002` email domain.
4. **Campaign Fallback & Out-of-Footprint Customers:** Should `WhatsApp opt-in = No` customers receive an SMS fallback (within DLT rules) for the 60-day win-back campaign? Should Website-only customers outside BLR/CHE (e.g., `C009` in Hyderabad) receive online-redeemable win-back offers?

### For Suresh (Store Operations Head) & Kaapi Kart IT
5. **POS System & Store Readiness:** What POS software is deployed across all 12 stores (8 BLR, 4 CHE), does it support real-time loyalty lookup/redemption at checkout, and who is the technical point of contact for POS/Shopify API credentials?
6. **Adyar Zero-Points Triage Details (Task 4):** Please share the Adyar customer's mobile number and bill/receipt details (date, bill number, amount) from "last week" so Xeno can verify whether the purchase occurred pre-go-live, hit a POS sync lag, or suffered a mobile prefix/lookup mismatch.

### Internal (Xeno Account Management)
7. **Referral Programme Commercial Path (Task 4):** What are the pricing, packaging, and minimum implementation timeline for adding Xeno's referral module as a Phase 2 SOW addendum after Kaapi Kart's 4-week core go-live stabilizes?

---

## 13. Definition of Done (DoD)

### Phase 1 DoD (Current Gate — Must Pass Before Phase 2)
- [x] Workspace folder structure (`reference/`, `analysis/`, `data/`, `implementation/`, `communication/`, `quality/`, `output/`) created without altering/inventing source files.
- [x] All 4 pages of the official *Implementation Intern Assignment — Campus Drive* PDF ([KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf)) verified (Tasks 1–4, Appendix A, Appendix B).
- [x] `analysis/01_requirement_analysis.md` covers all required sections (Executive Summary, Functional/Business Requirements, Operational Considerations, Data, Loyalty, Campaigns, Stakeholders, Scope, Dependencies, Risks, Assumptions, Open Questions, DoD) and incorporates `COR-01`–`COR-05`.
- [x] `analysis/02_requirement_traceability_matrix.md` maps every requirement with ID, Description, Assignment Reference, Owner, Acceptance Criteria, and Status and incorporates `COR-01` & `COR-06`.
- [x] Zero Phase 2 execution artifacts created (no final loyalty balance calculations, no cleaned data table/count output, no final PDF, no unnecessary code/app).
- [ ] Phase 1 deliverables reviewed and approved by user to unlock Phase 2.

### Overall Implementation / Assignment DoD (Future Phases — For Reference)
- **Task 1 (Go-Live Plan):** Complete 4-week Xeno/Kaapi Kart plan, prerequisite checklist with deadlines, and top 3 risks with mitigations.
- **Task 2 (Data Check):** Complete defect log by row, self-fixable vs client-ask split with rationale, cleaned customer table, and reconciled unique usable customer count.
- **Task 3 (Loyalty & Campaign):** Step-by-step verified calculation of Ananya Rao's 2026 bills (`B1`–`B6`), final balance, and tier; complete 60-day win-back design with `< 300`-char WhatsApp copy and 2 loyalty confirmation questions.
- **Task 4 (Client Email):** Empathetic, structured reply to Suresh (copying Neha) covering diagnostic checks, follow-up SLA, and commercial boundary/next step for the referral request.
- **Final Deliverable:** Single formatted PDF named `FirstName_LastName_College` verified for arithmetic, formatting, and ground-rule compliance.
