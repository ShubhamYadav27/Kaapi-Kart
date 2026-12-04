# Kaapi Kart — Loyalty Setup Confirmation Questions for Neha (Task 3)

**Document ID:** `02_loyalty_confirmation_questions.md`  
**Phase:** Phase 3 — Task 3 Execution (`REQ-LOY-005`)  
**Source Material:** [KaapiKart.pdf](file:///c:/KaapiKart/reference/KaapiKart.pdf) (Page 2, Task 3 bottom instruction; Pages 3–4, Appendix B)  
**Companion Analysis:** [04_loyalty_calculation.md](file:///c:/KaapiKart/analysis/04_loyalty_calculation.md) & [01_requirement_analysis.md §12](file:///c:/KaapiKart/analysis/01_requirement_analysis.md)  
**Date:** 2026-12-04  

---

## Two Pre-Configuration Loyalty Questions for Neha

Before locking Kaapi Kart's loyalty rules in Xeno for Week 2 configuration, please confirm the following **two** points:

1. **Gold `1.5×` Multiplier Rounding & Birthday Bonus Edge Cases:**  
   When a Gold customer (`>= ₹5,000` calendar-year spend) earns `1.5×` points rounded down, should Xeno calculate `floor(base_points * 1.5)` (e.g., for `₹735`: `73 × 1.5 = 109.5 -> 109` points) or `floor((bill_amount / 10) * 1.5)` (`73.5 × 1.5 = 110.25 -> 110` points)? Additionally, please confirm that the 100-point birthday bonus stays a flat `+100` for Gold members, whether any minimum bill amount applies, and whether returning the first birthday-month bill claws back or re-triggers the bonus on the next bill that month.  
   - *Why this matters:* Prevents a 1-point discrepancy on odd bill amounts and ensures Gold birthday-month bills and returns behave consistently across all 12 stores and Shopify.

2. **Historical 2026 Backfill, Qualifying Spend Basis & Redemption/Expiry Policy:**  
   Should Kaapi Kart's pre-go-live 2026 transactions (from the ~40,000 customer base) be backfilled into Xeno at launch to set opening point balances and Gold tiers—or do all customers start at `0` points and `Standard` tier on Go-Live Date? Also, please confirm whether the `₹5,000` Gold spend threshold counts gross invoice value or net spend (excluding taxes/discounts/redeemed points), along with your point-to-rupee redemption value, minimum redemption threshold, negative-balance handling on returns, and point expiry rules.  
   - *Why this matters:* Directly prevents post-launch customer confusion at checkout (such as a recent buyer expecting pre-launch points at Go-Live) and completes the end-to-end earn-to-burn configuration before Week 3 UAT.
