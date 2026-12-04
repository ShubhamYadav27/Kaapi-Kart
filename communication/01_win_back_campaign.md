# Kaapi Kart — 60-Day Win-Back Campaign Design (Task 3b)

**Document ID:** `01_win_back_campaign.md`  
**Phase:** Phase 3 — Task 3b Execution (`REQ-CMP-001` through `REQ-CMP-004`)  
**Source Material:** [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf) (Page 2, Task 3b & Page 3, Appendix A)  
**Upstream Customer Baseline:** [02_cleaned_customer_data.csv](file:///c:/KaapiKart/data/02_cleaned_customer_data.csv) & [03_customer_data_audit.md](file:///c:/KaapiKart/analysis/03_customer_data_audit.md)  
**Date:** 2026-12-04  

---

## 1. Audience Eligibility & Exclusion Rules

### 1.1 Inclusion Criteria (Who Receives the Campaign)
1. **Verified Unified Profile:** Active customer record in Xeno CDP with a valid canonical 10-digit mobile (`^[6-9]\d{9}$`).
2. **60-Day Omnichannel Inactivity:** Last **completed (non-returned)** purchase across **all** channels (all 12 Bangalore/Chennai stores + Shopify website) occurred **`>= 60` days ago** (per approved Phase 1 Assumption #9).
3. **Channel Consent Verified:** `WhatsApp_opt_in = Yes`.
4. **Channel/Offer Alignment:** Eligible for omnichannel (in-store + Shopify) offers, or Shopify-only offer if located outside store cities (see `C009` rule below).

### 1.2 Mandatory Exclusion Criteria (Who Is Left Out)
1. **Active Buyers (`< 60` Days):** Any customer with a completed purchase within the last 59 days on **either** store POS or Shopify (prevents misfiring to active omnichannel buyers).
2. **WhatsApp Opt-Outs (`WhatsApp_opt_in = No`):** Strictly excluded from WhatsApp sends (e.g., `C009` Sneha Reddy). **Do not assume SMS consent** for these users unless separate SMS opt-in is verified.
3. **Out-of-Footprint Store-Only Exclusion (`C009` Rule):** Customers whose only source/city is outside Kaapi Kart's 12 physical store cities (e.g., `C009` in Hyderabad, `Source = Website`) must **never** receive store-only offers (retained as valid Website customers; only eligible for Website-redeemable offers if separate channel consent exists).
4. **Quarantined Collisions (`C002`, `C007`):** Excluded until Kaapi Kart resolves the shared mobile (`9845011223`).
5. **Invalid Keys & Test Accounts (`C004`, `C008`):** Excluded (`98765` invalid mobile; `Test User` synthetic record).
6. **Control / Holdout Group & Frequency Cap:** Exclude a randomized **10% holdout group** (for incremental lift measurement) and any customer who received a promotional Win-Back message within the last 30 days.

### 1.3 Alignment with Cleaned Appendix A Sample (5 Usable Profiles)
*(Note: Appendix A does not include last-purchase dates, so eligibility below reflects channel/consent gates prior to applying the `>= 60`-day transaction filter.)*
- **Pass Consent & Omnichannel Eligibility Gates (4):** `C001` (Ananya Rao — BLR store + Website), `C005` (Karthik — Adyar store), `C006` (Meera Iyer — Chennai Website), `C010` (Vikram J — BLR store).
- **Suppressed by Consent & Footprint Gate (1):** `C009` (Sneha Reddy — `WhatsApp_opt_in = No`, Hyderabad Website only).

---

## 2. Channel Selection, Consent Logic & Execution Plan

| Dimension | Decision / Design | Rationale & Governance Guardrail |
| :--- | :--- | :--- |
| **Primary Channel** | **WhatsApp** (Business API) | High open/engagement rates for coffee & snack offers, rich clickable link support to Shopify, and interactive brand experience—strictly restricted to `WhatsApp_opt_in = Yes`. |
| **SMS Handling (`WhatsApp_opt_in = No`)** | **Hold / Do Not Auto-Fallback** | Per approved Phase 1 Assumption #5, `WhatsApp_opt_in = No` suppresses WhatsApp and **does not imply SMS consent**. SMS fallback will only be enabled if Neha supplies verified SMS opt-in records and TRAI DLT promotional/transactional template approvals. |
| **Execution Cadence** | **Automated Rolling Daily Journey** | Rather than a single manual blast, trigger automatically the day a customer hits **`days_since_last_completed_purchase == 60`**. *(At Week 4 launch, throttle any initial `>= 60`-day backlog into daily batches to protect WABA throughput tiers and store redemption capacity.)* |
| **Send Window** | **10:30–11:30 AM IST** *(Mid-Morning Coffee)* or **3:30–4:30 PM IST** *(Afternoon Break)* | Matches peak coffee/snack purchase intent and respects quiet hours (no late-night/early-morning sends). Enforce 1 win-back send per 60-day inactivity cycle. |

---

## 3. WhatsApp Campaign Message (`< 300` Characters)

**Approved Draft Template (Offer placeholder pending Neha's incentive choice per Assumption #11):**

> Hi {{1}}, we miss your coffee breaks at Kaapi Kart! Treat yourself—enjoy [50 bonus points] on your next cup at any store or online within 7 days. Order here: {{2}} Reply STOP to opt out.

- **Exact Template Character Count:** **`186` characters** (including spaces and punctuation; strictly `< 300` characters).
- **Realistic Expanded Count Check:** Substituting `{{1}}` = `"Ananya Rao"` (`10` chars vs `5`) and `{{2}}` = `"https://kaapikart.in/wb"` (`23` chars vs `5`) yields **`209` characters**—still well below the `300`-character limit.
- **Compliance Notes:** Clearly identifies **Kaapi Kart**, includes an explicit **7-day validity** CTA usable across all 12 stores + Shopify, uses a modular `[50 bonus points]` offer placeholder pending Neha's approval, and provides a clear **`Reply STOP to opt out`** cue.

---

## 4. Measurement & Attribution Plan

### 4.1 Experimental Design (Control / Holdout Group)
- Split the qualified `>= 60`-day audience **90% Treatment** (receives WhatsApp message) vs **10% Control / Holdout** (receives no Win-Back message), stratified by city (Bangalore/Chennai) and Loyalty Tier (Standard/Gold).
- **Attribution Window:** Track repeat purchases across **all 12 store POS terminals and Shopify** within **7 days** (primary offer window) and **14 days** (extended halo window) from send timestamp.

### 4.2 Core KPIs & Success Thresholds

| Metric Category | Metric | Formula / Measurement Method | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Delivery & Engagement** | Delivery Rate, Read Rate, Link CTR | `Delivered / Sent`, `Read / Delivered`, `Clicks / Delivered` (WhatsApp BSP + UTM tracking) | Validates number hygiene (`^[6-9]\d{9}$`), template quality, and message resonance. |
| **Conversion & Incremental Lift** | **Omnichannel Win-Back Rate** & **Net Incremental Lift** | `Treatment Repeat Buyers % - Control Repeat Buyers %` within 7–14 days (POS + Shopify) | Proves true campaign impact above organic customer returns. |
| **Commercial Return** | Incremental Revenue, AOV & Campaign ROI | `(Incremental Revenue × Gross Margin - Campaign & Offer Cost) / Campaign Cost` | Confirms offer profitability (points/discount cost vs incremental sales). |
| **List Health** | Opt-Out & Block Rate | `(STOP replies + WhatsApp blocks) / Delivered` *(guardrail `< 1%`)* | Protects WABA quality rating and customer goodwill. |
