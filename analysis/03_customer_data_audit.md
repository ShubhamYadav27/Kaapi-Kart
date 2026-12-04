# Kaapi Kart — Customer Data Audit & Cleaning Analysis (Task 2)

**Document ID:** `03_customer_data_audit.md`  
**Phase:** Phase 2 — Task 2 Execution (`REQ-DAT-001` through `REQ-DAT-005`)  
**Source Data:** [01_raw_customer_data.csv](file:///c:/KaapiKart/data/01_raw_customer_data.csv) (extracted verbatim from Appendix A, Page 3 of [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf))  
**Cleaned Output:** [02_cleaned_customer_data.csv](file:///c:/KaapiKart/data/02_cleaned_customer_data.csv)  
**Baseline Governance:** [01_requirement_analysis.md §11](file:///c:/KaapiKart/analysis/01_requirement_analysis.md) & [02_phase1_approval_report.md](file:///c:/KaapiKart/quality/02_phase1_approval_report.md)  
**Date:** 2026-12-03  

---

## 1. Executive Summary

An audit of the **10-row Appendix A customer sample** (`C001`–`C010`) against Xeno's mobile-keyed CDP requirements (`^[6-9]\d{9}$`) and Phase 1 approved baseline assumptions identified **11 distinct data quality defects/conditions** across all 10 records.

After applying deterministic standardization, merging confirmed same-person cross-channel duplicates (`C001` + `C003`), quarantining the unresolved mobile collision (`C002` + `C007`), excluding the unusable primary key (`C004`) and synthetic test record (`C008`), and retaining valid-mobile profiles with missing/flagged optional fields (`C005`, `C006`, `C009`), the sample reconciles to **5 unique, usable customer profiles**.

---

## 2. Issue-by-Issue Defect Register (Task 2, Items 1 & 2)

| Defect ID | Defect Category | Affected Customer ID(s) | Observed Problem in Raw Data | Proposed Correction / Rule Applied | Self-Fixable vs Client Confirmation & Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DEF-01** | Mobile format inconsistencies | `C002`, `C003`, `C007` | Non-standard prefixes/spacing: `C002` has `+91 98450 11223`, `C003` has `919876543210`, `C007` has `09845011223` (vs 10-digit `9876543210`). | Strip spaces, `+91`, leading `91` (when 12 digits), and leading `0` (when 11 digits) to validate canonical `^[6-9]\d{9}$`. (`C003` -> `9876543210`; `C002` & `C007` -> `9845011223`, then caught by DEF-03.) | **Self-Fixable (Xeno)** — Deterministic syntax normalization of Indian country/trunk prefixes preserves the exact subscriber number without altering identity. |
| **DEF-02** | Same-person cross-channel duplicate | `C001`, `C003` | After mobile normalization (`9876543210`), `C001` (`Store – Indiranagar`) and `C003` (`Website`) match identically on Name (`Ananya Rao`), Email (`ananya.rao@gmail.com`), DOB (`14-03-1998` / `14/03/1998`), City (`Bangalore`), and WhatsApp opt-in (`Yes`). | Merge `C001` and `C003` into a single unified profile (`C001`), preserving multi-channel source attribution (`Store – Indiranagar; Website`) so spend and loyalty points unify. | **Self-Fixable (Xeno)** — All identity attributes match 100% across channels; merging prevents split loyalty balances and double-counting. *(Production note: confirm survivorship precedence policy with client.)* |
| **DEF-03** | Cross-person mobile collision *(Critical)* | `C002`, `C007` | After normalization, `C002` (`Rahul Menon`, `rahul.m@yahoo`, `Website`) and `C007` (`Arjun Nair`, `arjun.nair@gmail.com`, `Store – Koramangala`) resolve to the **same mobile `9845011223`** AND share DOB `22-07-1995` and City (`Bengaluru`/`Bangalore`), but have **different Names and Emails**. | **Quarantine both `C002` and `C007`** pending client verification. Do **not** silently merge them and do **not** count either as usable in the cleaned dataset. | **Client Confirmation Required (Kaapi Kart)** — Because Xeno keys strictly by mobile number, auto-merging risks merging two distinct individuals, corrupting loyalty ownership, or misrouting messages. |
| **DEF-04** | Invalid / truncated mobile number | `C004` | `Priya S` has mobile `98765` (5 digits), failing `^[6-9]\d{9}$`. | Exclude from usable production table / place in remediation hold until Kaapi Kart provides a valid 10-digit mobile from POS/receipts. | **Client Confirmation Required (Kaapi Kart)** — Missing digits cannot be guessed or inferred by Xeno; no valid primary key exists for Xeno lookup or messaging. |
| **DEF-05** | Synthetic / QA test account | `C008` | `Test User` (`9999999999`, `test@kaapikart.in`, `01-01-1990`, `Store – Indiranagar`) is an internal test record. | Exclude `C008` from the cleaned customer dataset and production loyalty/campaign counts (subject to documented test-account assumption). | **Client Confirmation Required (Kaapi Kart)** — Client should confirm exclusion of `C008` and purge any similar `@kaapikart.in` / dummy patterns (`9999999999`) in the ~40,000 export. |
| **DEF-06** | Malformed email address | `C002` | `rahul.m@yahoo` is missing its top-level domain (e.g., `.com` / `.in`). | Flag for client correction alongside `C002`/`C007` quarantine; do not guess `.com` vs `.co.in`. | **Client Confirmation Required (Kaapi Kart)** — Guessing the TLD risks email bounces or misdelivery. *(Note: if `C002` is later cleared as valid, invalid email would be nulled rather than dropping a valid-mobile profile.)* |
| **DEF-07** | Missing email & missing DOB | `C005` | `Karthik` (`9003456789`) has blank `Email` and blank `Date of birth`. | **Retain** `C005` as a usable profile because canonical mobile `9003456789` is valid; keep `Email` and `Date_of_birth` blank/flagged until Kaapi Kart supplies them (birthday bonus stays inactive until DOB is provided). | **Client Confirmation Required (Kaapi Kart)** for data enrichment — Missing personal fields cannot be fabricated; **Self-Fixable retention rule** keeps the valid mobile profile active. |
| **DEF-08** | DOB format inconsistencies | `C001`, `C002`, `C003`, `C007`, `C009`, `C010` | Mixed formats: `DD-MM-YYYY` (`14-03-1998`, `22-07-1995`, `18-08-1992`), `YYYY-MM-DD` (`1995-07-22`, `1997-12-09`), and `DD/MM/YYYY` (`14/03/1998`). | Parse unambiguously and standardize all valid DOBs to ISO `YYYY-MM-DD` (`1998-03-14`, `1997-12-09`, `1992-08-18` in cleaned table). | **Self-Fixable (Xeno)** — Deterministic date parsing where day `> 12` or format matches column convention (`DD-MM-YYYY` / `YYYY-MM-DD`) avoids month/day swaps. *(Note `C009` `1997-12-09` follows ISO `YYYY-MM-DD`, i.e., 9 Dec 1997.)* |
| **DEF-09** | Impossible & future DOBs | `C004`, `C006` | `C004` has impossible calendar date `31-02-1999` (Feb 31); `C006` (`Meera Iyer`) has future DOB `05-11-2027`. | `C004` is already excluded by `DEF-04` (invalid mobile). For `C006` (valid mobile `9123456780`), **retain** profile, clear/flag `Date_of_birth` as blank pending client verification, and suppress birthday bonus until corrected. | **Client Confirmation Required (Kaapi Kart)** — True birth year (`1997`? `2007`?) cannot be guessed; clearing the invalid DOB prevents schema/birthday-bonus errors without losing a valid customer. |
| **DEF-10** | City naming & casing variance | `C002`, `C005` | `C002` uses `Bengaluru` (vs `Bangalore` in `C001`/`C007`/`C010`); `C005` uses lowercase `chennai` (vs `Chennai`). | Standardize `chennai` -> `Chennai` (`C005`) and map `Bengaluru` -> `Bangalore` per canonical city naming rule (if `C002` is later cleared). | **Self-Fixable (Xeno)** — Deterministic casing/synonym normalization aligns city segmentation and reporting without changing customer identity. |
| **DEF-11** | Out-of-store-footprint city & opt-out consent | `C004`, `C009` | `C009` (`Sneha Reddy`, `Website`) has `City = Hyderabad` (Kaapi Kart stores are only in Bangalore & Chennai) and `WhatsApp opt-in = No` (`C004` also `No`). | **Retain** `C009` as a valid Shopify website customer; keep `WhatsApp_opt_in = No`; exclude from WhatsApp sends and store-only BLR/CHE promos; do **not** assume SMS permission. | **Self-Fixable Governance / Client Clarification** — Valid online customer should not be dropped; marketing exclusions and any SMS opt-in verification require Neha's confirmation. |

---

## 3. Cleaned Customer Data Table (Task 2, Item 3)

Saved to [02_cleaned_customer_data.csv](file:///c:/KaapiKart/data/02_cleaned_customer_data.csv). Only verified usable profiles (`5` rows) appear below:

| Customer_ID | Name | Mobile | Email | Date_of_birth | City | Source | WhatsApp_opt_in | Merged_Source_IDs | Data_Quality_Flags | Campaign_Eligibility_Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `C001` | Ananya Rao | `9876543210` | `ananya.rao@gmail.com` | `1998-03-14` | Bangalore | Store – Indiranagar; Website | Yes | `C001, C003` | Normalized `C003` mobile (`91` stripped); standardized DOB to ISO; merged duplicate | Eligible for WhatsApp & omnichannel loyalty |
| `C005` | Karthik | `9003456789` | *(blank)* | *(blank)* | Chennai | Store – Adyar | Yes | `C005` | Retained valid-mobile profile; Email & DOB blank/flagged pending client input; capitalized City | Eligible for WhatsApp; birthday bonus inactive until DOB supplied |
| `C006` | Meera Iyer | `9123456780` | `meera.iyer@outlook.com` | *(blank)* | Chennai | Website | Yes | `C006` | Retained valid-mobile profile; cleared/flagged invalid future DOB (`05-11-2027`) pending verification | Eligible for WhatsApp; birthday bonus inactive until valid DOB supplied |
| `C009` | Sneha Reddy | `7012345678` | `sneha.reddy@gmail.com` | `1997-12-09` | Hyderabad | Website | No | `C009` | Standardized DOB to ISO; out-of-store-footprint city (`Hyderabad` Website) | Suppressed from WhatsApp (`opt-in = No`) & store-only offers; no assumed SMS consent |
| `C010` | Vikram J | `8123456789` | `vikram.j@gmail.com` | `1992-08-18` | Bangalore | Store – Koramangala | Yes | `C010` | Standardized DOB to ISO | Eligible for WhatsApp & omnichannel loyalty |

### Quarantine & Exclusion Disposition Log (Rows Excluded from Cleaned Table)
| Raw Customer ID | Name | Raw Mobile | Disposition | Reason & Next Action |
| :--- | :--- | :--- | :--- | :--- |
| `C002` | Rahul Menon | `+91 98450 11223` | **Quarantined** | Normalized mobile `9845011223` collides with `C007` (also shares DOB `22-07-1995`, differs on Name/Email); malformed email `rahul.m@yahoo`. Escalate to Kaapi Kart. |
| `C007` | Arjun Nair | `09845011223` | **Quarantined** | Normalized mobile `9845011223` collides with `C002`. Do not silently merge or count as usable. Escalate to Kaapi Kart. |
| `C004` | Priya S | `98765` | **Excluded (Invalid Key)** | 5-digit mobile fails `^[6-9]\d{9}$` (also invalid DOB `31-02-1999`, `WhatsApp opt-in = No`). Request valid 10-digit mobile from POS receipts. |
| `C008` | Test User | `9999999999` | **Excluded (Test Account)** | Synthetic internal test record (`test@kaapikart.in`). Confirm purge with Kaapi Kart. |

---

## 4. Unique, Usable Customer Count Reconciliation (Task 2, Item 4)

| Reconciliation Step | Row Count Impact | Running Total | Affected IDs & Rule Reference |
| :--- | :---: | :---: | :--- |
| **1. Raw Appendix A Input Rows** | `+10` | **10** | `C001` through `C010` ([01_raw_customer_data.csv](file:///c:/KaapiKart/data/01_raw_customer_data.csv)) |
| **2. Less: Same-Person Duplicate Merge** | `-1` | **9** | `C003` merged into `C001` (`Ananya Rao`, `9876543210` — `REQ-DAT-001`, `DEF-02`) |
| **3. Less: Unresolved Mobile Collision Quarantine** | `-2` | **7** | `C002` & `C007` (`9845011223` collision — §11 Assumption #2, `DEF-03`) |
| **4. Less: Invalid / Truncated Primary Key** | `-1` | **6** | `C004` (`98765` fails `^[6-9]\d{9}$` — §11 Assumption #1, `DEF-04`) |
| **5. Less: Synthetic Test Account Exclusion** | `-1` | **5** | `C008` (`Test User`, `9999999999` — §11 Assumption #8, `DEF-05`) |
| **Final Unique, Usable Customers** | — | **5** | **`C001` (merged `C001`+`C003`), `C005`, `C006`, `C009`, `C010`** |

### Operational Usability Breakdown of the 5 Retained Profiles
- **WhatsApp-Reachable (`WhatsApp_opt_in = Yes`):** **4** customers (`C001`, `C005`, `C006`, `C010`).
- **WhatsApp-Suppressed (`WhatsApp_opt_in = No`):** **1** customer (`C009` — valid Shopify website customer retained in CDP; excluded from WhatsApp and store-only BLR/CHE offers; SMS requires separate verified consent).
- **Birthday-Bonus-Ready (Valid DOB present):** **3** customers (`C001`, `C009`, `C010`); **2** retained profiles (`C005`, `C006`) have DOBs flagged blank pending client enrichment.
