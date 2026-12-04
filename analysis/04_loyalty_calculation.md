# Kaapi Kart — Loyalty Points Calculation & Edge-Case Verification (Task 3a)

**Document ID:** `04_loyalty_calculation.md`  
**Phase:** Phase 2 — Task 3a Execution (`REQ-LOY-001` through `REQ-LOY-005`)  
**Source Material:** Appendix B, Pages 3–4 of [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf); Profile `C001`/`C003` from [02_cleaned_customer_data.csv](file:///c:/KaapiKart/data/02_cleaned_customer_data.csv)  
**Baseline Governance:** [01_requirement_analysis.md §11](file:///c:/KaapiKart/analysis/01_requirement_analysis.md) & [02_phase1_approval_report.md](file:///c:/KaapiKart/quality/02_phase1_approval_report.md)  
**Date:** 2026-12-03  

---

## 1. Customer Profile & Rule Baseline

- **Customer:** Ananya Rao (unified `C001` + `C003`, mobile `9876543210`)
- **Date of Birth:** `1998-03-14` (`14-03-1998`) -> **Birthday Month = March**
- **2026 Opening State (1 Jan 2026):** Cumulative Spend = `₹0`, Tier = `Standard`, Point Balance = `0`

### Assignment Calculation Rules vs. Production Implementation Assumptions

| Dimension | Assignment Calculation Rule (Used Below) | Production Implementation Assumption (Requires Neha Sign-Off) |
| :--- | :--- | :--- |
| **Base Earn (Rule 1)** | `base_points = floor(bill_amount / 10)` (`1 pt` per `₹10`, rounded down). | Confirm whether bill amount is **net payable** (post-discounts/points redeemed) vs gross invoice inclusive of GST/delivery. |
| **Gold Threshold (Rule 2)** | Customer becomes Gold when cumulative calendar-year spend reaches `>= ₹5,000`. The transition bill earns `1×`; subsequent purchase bills earn `1.5×`. | Confirm whether returns adjust cumulative spend tracking for **future** tier checks if a return happens *on or before* reaching Gold (vs post-Gold retention). |
| **Gold `1.5×` Rounding (Rule 2 + Approved Assumption #3)** | **`floor(base_points * 1.5)`**, where `base_points = floor(bill_amount / 10)`. | Production confirmation required: `floor(base_points * 1.5)` gives `109` on `₹735`, whereas `floor((bill_amount / 10) * 1.5)` gives `110`. |
| **Birthday Bonus (Rule 3 + Approved Assumption #4)** | **Flat `+100` points** on the **first purchase bill in birthday month (March)**, once per calendar year—**not** multiplied by `1.5×`. | Confirm minimum qualifying bill amount (if any) and clawback/re-trigger behavior if the *first* birthday-month bill is returned. |
| **Return Reversal & Tier Retention (Rule 4)** | Returned bill claws back exact points earned on the original bill. Gold status, once reached, remains active until **31 December 2026**. | Confirm negative balance policy (if points were already redeemed before return), partial return prorating, point expiry, and pre-go-live 2026 backfill cutoff. |

---

## 2. Step-by-Step Points Calculation (Ananya Rao — 2026 Bills `B1`–`B6`)

| Bill | Date | Store / Channel | Bill Amount (₹) | Type | Tier Entering Bill | Cumulative Net Spend (₹) | Tier After Bill | Base Points `floor(amt/10)` | Multiplier Applied | Spend Points Earned | Birthday Bonus (Mar) | Total Points Delta | Running Point Balance | Working Notes |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **B1** | 10 Jan | Indiranagar | 1,200 | Purchase | Standard | 1,200 | Standard | `floor(1200/10) = 120` | `1×` | `+120` | `0` | **`+120`** | **`120`** | Spend `1,200 < 5,000`; Jan ≠ Mar. |
| **B2** | 14 Feb | Website | 2,450 | Purchase | Standard | 3,650 | Standard | `floor(2450/10) = 245` | `1×` | `+245` | `0` | **`+245`** | **`365`** | Cumulative `1,200 + 2,450 = 3,650 < 5,000`; Feb ≠ Mar. |
| **B3** | 5 Mar | Indiranagar | 1,800 | Purchase | Standard | 5,450 | **Gold** | `floor(1800/10) = 180` | `1×` *(Transition)* | `+180` | **`+100`** | **`+280`** | **`645`** | Cumulative `3,650 + 1,800 = 5,450 >= 5,000` -> **reaches Gold**. Transition bill earns normal `1×` (`180`). First bill in March (DOB month) earns flat `+100` birthday bonus. |
| **B4** | 20 Mar | Koramangala | 960 | Purchase | Gold | 6,410 | Gold | `floor(960/10) = 96` | `1.5×` *(Gold)* | `+144` | `0` | **`+144`** | **`789`** | Post-Gold `floor(96 * 1.5) = 144`. Second bill in March -> no second birthday bonus. |
| **B5** | 2 Apr | Website | 735 | Purchase | Gold | 7,145 | Gold | `floor(735/10) = 73` | `1.5×` *(Gold)* | `+109` | `0` | **`+109`** | **`898`** | Post-Gold `floor(73 * 1.5) = floor(109.5) = 109`. Apr ≠ Mar. |
| **B6** | 10 Apr | Koramangala | 960 | Return of B4 | Gold | 6,185 | **Gold** | *(Reversal of B4)* | *(Clawback)* | `-144` | `0` | **`-144`** | **`754`** | Reverses exact `+144` pts earned on B4. Gold status persists until 31 Dec 2026 per Rule 4. |

### Final Summary (Ananya Rao — Post-B6)
- **Final Point Balance:** **`754` points** (`120 + 245 + 180 + 100 + 144 + 109 - 144 = 754`)
- **Final Tier:** **Gold** (valid through **31 December 2026**)
- **Cumulative Net Qualifying Spend:** `₹6,185` (`₹7,145` purchases minus `₹960` return)

### Sensitivity Note on `B5` (`₹735`) Rounding Interpretation
Under approved Assumption #3 (`floor(base_points * 1.5)`), `B5` earns `floor(73 * 1.5) = 109` points (yielding final balance **`754`**). If Neha instead selects `floor((bill_amount / 10) * 1.5)` during production confirmation (`REQ-LOY-005`), `B5` would earn `floor(73.5 * 1.5) = floor(110.25) = 110` points (final balance `755`). This exact 1-point variance highlights why locking the rounding order before go-live is mandatory.

---

## 3. Loyalty Rules & Edge-Case Verification Test Suite

| Test ID | Scenario / Edge Case | Input Conditions | Expected Assignment / Production Behavior | Scope Tag |
| :--- | :--- | :--- | :--- | :--- |
| **TC-LOY-01** | Base earn floor rounding | Standard tier; bill = `₹735` | `floor(735 / 10) = 73` points (verified against Appendix B Rule 1 example). | Assignment & Production |
| **TC-LOY-02** | Sub-₹10 bill purchase | Standard tier; bill = `₹9` | `floor(9 / 10) = 0` base points. *(Production note: verify if `₹9` still triggers `+100` birthday bonus.)* | Production Edge Case |
| **TC-LOY-03** | Exact `₹5,000` Gold transition bill | Prior spend = `₹4,000`; current bill = `₹1,000` | Cumulative spend reaches `₹5,000` (`>= 5,000`); customer upgrades to Gold; current bill earns `1×` (`100` pts); **next** bill earns `1.5×`. | Assignment & Production |
| **TC-LOY-04** | Post-Gold `1.5×` odd-base rounding | Gold tier; bill = `₹735` (`base = 73`) | `floor(73 * 1.5) = floor(109.5) = 109` pts per approved Assumption #3. | Assignment (Assumed) / Production (Confirm) |
| **TC-LOY-05** | Multiple bills in birthday month | DOB in March; `B3` (`5 Mar`, Gold-transition) & `B4` (`20 Mar`, Gold) | `B3` earns flat `+100` birthday bonus (not `1.5×`); `B4` earns `0` birthday bonus ("once a year" rule). | Assignment & Production |
| **TC-LOY-06** | Return of non-birthday Gold bill | `B6` returns `B4` (`₹960`, earned `144` pts) | Deducts exact `144` pts (`-144`); Gold tier remains active through 31 Dec 2026. | Assignment & Production |
| **TC-LOY-07** | Return drops net spend `< ₹5,000` after Gold | Reached Gold at `₹5,450`; later returns `₹1,000` (net `₹4,450`) | Points from returned bill clawed back; **Gold status persists until 31 Dec** per Rule 4 (*"Gold status, once reached, stays until 31 December"*). | Production Edge Case |
| **TC-LOY-08** | Return of *first* birthday-month bill | First March bill (`₹500`, `50 + 100 = 150` pts) returned; second March bill (`₹300`) placed | **Production Question:** Does return claw back `150` pts or `50` pts, and does the second March bill receive the `+100` bonus? Needs Neha sign-off. | Production Edge Case |
| **TC-LOY-09** | Missing or invalid DOB profile (`C005`, `C006`) | `Date_of_birth` is blank/flagged | Base earn & Gold tier function normally on valid mobile; birthday bonus remains inactive (`0`) until valid DOB is supplied. | Assignment & Production |
| **TC-LOY-10** | Return after point redemption & Dec 31 reset | Balance = `50` pts after redemption; customer returns bill worth `120` pts; Jan 1 arrives | Production requires explicit policy on negative balance (`-70` pts vs floor at `0`) and Jan 1 Gold tier reset (`spend = 0`, `Tier = Standard`). | Production Edge Case |
