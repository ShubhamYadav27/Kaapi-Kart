# Kaapi Kart — Client Escalation Response to Suresh (Task 4)

**Document ID:** `03_suresh_escalation_response.md`  
**Phase:** Phase 3 — Task 4 Execution (`REQ-COM-001`, `REQ-COM-002`)  
**Source Material:** [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf) (Pages 2–3, Task 4)  
**Baseline Governance:** [01_requirement_analysis.md §3.2, §8.2, §10](file:///c:/KaapiKart/analysis/01_requirement_analysis.md)  
**Date:** 2026-12-04  

---

## Email Metadata
- **To:** Suresh (Store Operations Head, Kaapi Kart)
- **Cc:** Neha (Marketing Manager, Kaapi Kart), Xeno Account Manager (`TBD`)
- **Subject:** Re: Adyar Store Customer Points Check & Referral Programme Request

---

## Client-Ready Reply

Hi Suresh,

Thank you for flagging this right away—I completely understand how frustrating and embarrassing it is for your Adyar store team when a regular customer hears she has zero points at checkout. Treating this as our top hypercare priority, our team is starting an immediate investigation. *(To be clear, we have not marked this resolved yet and will confirm the root cause only after verifying the underlying records.)*

### 1. Adyar Customer Points — What We Will Check
To trace the exact reason her balance showed zero, could you or the Adyar store manager please reply with the **customer's mobile number** and **last week's bill details** (purchase date, bill number, amount, and whether it was in-store or online)? Once received, we will run five targeted checks:
1. **Customer & Mobile Mapping:** Confirm the 10-digit mobile number looked up at the Adyar POS matches the canonical profile from her prior purchase (checking for `+91`/`0`/space prefix mismatches, typos, or separate unmerged profiles).
2. **Transaction Sync & Cutover Window:** Verify whether last week's purchase occurred **before Go-Live** (depending on our pre-launch historical backfill cutoff) or **after Go-Live**, and inspect POS-to-Xeno transaction sync logs for any lag or failed payloads.
3. **Store & POS Mapping:** Confirm the Adyar store ID mapping and POS loyalty lookup configuration, and verify the bill was linked to her customer profile rather than processed as an unlinked guest bill.
4. **Loyalty Eligibility & Ledger Audit:** Review her loyalty ledger for bill eligibility, minimum spend rules, or any return/cancellation reversal tied to that bill.
5. **Points Correction (If Verified):** If our audit confirms an eligible transaction was missed or delayed due to a sync/mapping issue, we will coordinate the necessary points correction immediately upon verification and confirm once her balance is updated.

**Response Timeline (SLA):**
- **Initial Triage Update:** Within **2–4 hours** of receiving the customer's mobile number and bill details.
- **Full Root-Cause Update:** Within **24 hours**, including confirmation of any verified points correction and preventive action across all 12 stores.

---

### 2. Referral Programme Request (Next Week)
Regarding launching a referral programme by next week: **referral programmes are not part of Kaapi Kart's current contract with Xeno**, and we cannot confirm or commit to a launch next week.

Building and launching a referral workflow safely requires commercial scoping, reward-rule setup, POS/Shopify integration testing, and store staff briefing. Introducing an uncontracted feature during our first week of post-go-live hypercare also risks destabilizing your core loyalty and POS operations across the 12 stores.

**Recommended Next Step:**  
I am keeping **Neha** and our **Xeno Account Manager (`TBD`)** copied so we can share Xeno's referral programme capabilities, commercial options, and a realistic implementation timeline—and schedule a brief scoping call once our 7-day go-live hypercare period stabilizes.

Please share the Adyar customer's mobile and bill details when convenient, and we will update you within 2–4 hours.

Best regards,  
Implementation Lead  
Xeno Implementation Team
