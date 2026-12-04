# Kaapi Kart — Client Input Checklist & Dependency Schedule (Task 1, Item 2)

**Document ID:** `02_client_input_checklist.md`  
**Phase:** Phase 3 — Task 1 Execution (`REQ-PM-002`, `DEP-01`–`DEP-10`)  
**Source Material:** [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf) (Pages 1–2, Scenario & Task 1)  
**Companion Plan:** [01_four_week_go_live_plan.md](file:///c:/KaapiKart/implementation/01_four_week_go_live_plan.md)  
**Date:** 2026-12-04  

> [!NOTE]
> **Role Naming Governance:** Per Phase 3 guidelines, **Neha** (Marketing Manager) is the main client contact (`A`) and **Suresh** (Store Operations Head) owns 12-store operations (`8` Bangalore, `4` Chennai). Unconfirmed technical/vendor contacts not named in the assignment brief are explicitly marked **`TBD`** rather than inventing names.

---

## 1. Master Client Input Checklist

| Checklist ID | Required Client Input / Decision | Responsible Client Contact | Required By | Related Plan Phase / Dep | Why Needed & Impact if Delayed | Client Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CHK-01** | **Technical POC Assignment & 12-Store POS Inventory:** Name technical contact(s) and confirm POS software/version across all 8 Bangalore + 4 Chennai stores (verify uniform POS assumption). | **Neha** (assign POC) & **Suresh** (store POS list) | **Week 1, Day 1** | Week 1 Discovery; Assumption #10; `DEP-04` | Validates whether 1 POS connector covers all 12 stores or multiple integrations are needed; blocks Week 2 integration build. | Pending Client Input |
| **CHK-02** | **Meta WABA & TRAI DLT Regulatory Documents:** Business verification docs (GST/CIN, website, brand display name), WABA phone number, and DLT Principal Entity (PE) ID / sender headers. | **Neha** (with Kaapi Kart Legal/Finance `TBD`) | **Week 1, Day 1** | Week 1 Regulatory; `DEP-03`, `DEP-10` | Meta/DLT approvals take ~5–15 business days (external SLA); late docs directly threaten Week 4 campaign launch (`RSK-01`). | Pending Client Input |
| **CHK-03** | **Full Historical Customer Export (~40,000 records):** Complete customer dump from POS + Shopify including opt-in flags, plus 2026 transaction history (if backfilling). | **Kaapi Kart IT / Admin (`TBD`)**; overseen by **Neha** | **Week 1, Day 3** | Week 1 Data Audit; `DEP-01` | Required for automated profiling of duplicates, collisions, test accounts, and DOB defects prior to Week 2 cleansing (`RSK-03`). | Pending Client Input |
| **CHK-04** | **Shopify Admin API Credentials & Plan Confirmation:** Store URL, Shopify plan tier, webhook/app permissions for orders, customers, and cart/checkout redemption. | **Kaapi Kart IT / Shopify Admin (`TBD`)**; **Neha** (approval) | **Week 1, Day 4** | Week 2 Integration; `DEP-04`, `DEP-09` | Needed to configure live Shopify-to-Xeno customer/order sync and online loyalty earn/lookup. | Pending Client Input |
| **CHK-05** | **POS Integration Specs & External Vendor Clearance:** POS API credentials, sandbox access, store ID mapping (12 stores), and external POS vendor whitelisting. | **Kaapi Kart IT (`TBD`)**, **Suresh** (store IDs), **External POS Vendor (`TBD`)** | **Week 1, Day 4–5** | Week 2 Integration; `DEP-04`, `DEP-08` | Blocks POS-to-Xeno transaction sync, mobile lookup, and Adyar/Indiranagar/Koramangala/T Nagar store attribution (`RSK-02`). | Pending Client Input |
| **CHK-06** | **Data Anomaly Resolutions & Survivorship Policy:** Decisions on `C002`/`C007`-type mobile collisions, valid replacements for `C004`–`C006`, purge confirmation for `C008`/dummy patterns, SMS opt-in evidence, and merge precedence rules. | **Neha** (owner) with **Suresh** (store receipt checks if needed) | **Week 1, Day 5** | Week 2 Data Cleansing; `DEP-02` | Prevents identity corruption or dropping valid customers during bulk ingestion of ~40k profiles. | Pending Client Input |
| **CHK-07** | **Written Sign-Off on Loyalty Rules & Edge Cases:** Confirm `floor(base * 1.5)` vs raw rounding, flat `+100` birthday bonus & return/min-bill rules, historical 2026 backfill vs fresh-start cutoff, gross vs net spend, and redemption/expiry rules. | **Neha** | **Week 1, Day 5** | Week 2 Loyalty Setup; `DEP-05`, `REQ-LOY-005` | Locks production calculation logic before Week 2 build and avoids post-launch customer point disputes (e.g., Task 4 Adyar case). | Pending Client Input |
| **CHK-08** | **Win-Back Offer Incentive, Creative Copy & SMS Consent Confirmation:** Approve win-back incentive (e.g., bonus points/discount), `< 300`-char WhatsApp copy, out-of-footprint (`Hyderabad`) offer scope, and verify separate SMS consent for `WhatsApp_opt_in = No` users. | **Neha** | **Week 2, Day 2** | Week 2 Template Submission; `DEP-03`, `REQ-CMP-001`–`003` | Needed to submit WhatsApp/SMS templates for Meta/DLT review in Week 2 and finalize campaign segmentation. | Pending Client Input |
| **CHK-09** | **UAT Test Execution Support & Sign-Off:** Provide test store POS terminal access (at least 1 BLR + 1 CHE) + Shopify test checkout and sign off UAT results. | **Suresh** (store POS test slots), **Kaapi Kart IT (`TBD`)**, **Neha** (final UAT sign-off) | **Week 3, Day 2** | Week 3 UAT Gate | Validates end-to-end earn, Gold tier, birthday bonus, return clawback, and mobile normalization prior to cutover. | Pending Client Input |
| **CHK-10** | **12-Store Manager & Cashier Training Attendance:** Schedule 30–45 min SOP training sessions covering all 8 Bangalore and 4 Chennai stores. | **Suresh** | **Week 3, Day 3** | Week 3 Store Readiness; `DEP-06`, `REQ-OPS-001` | Ensures cashiers capture valid 10-digit mobiles, look up points accurately, and avoid dummy numbers (`9999999999`) post-launch. | Pending Client Input |
| **CHK-11** | **Cutover Freeze Confirmation & Go/No-Go Sign-Off:** Approve legacy export freeze window and confirm Go-Live readiness across marketing and store operations. | **Neha** & **Suresh** | **Week 3, Day 5** | Week 4 Cutover | Formal client authorization required before flipping production integrations and automated campaigns live. | Pending Client Input |

---

## 2. Immediate Week 1 Critical Path Callout

To protect the **4-week go-live date**, items **`CHK-01` through `CHK-07`** must close within **Week 1**:
- **Day 1:** `CHK-01` (POS inventory/POC) & `CHK-02` (WABA/DLT docs).
- **Day 3–4:** `CHK-03` (~40k data export), `CHK-04` (Shopify creds), `CHK-05` (POS specs).
- **Day 5:** `CHK-06` (data conflict/collision decisions) & `CHK-07` (loyalty rule lock).
