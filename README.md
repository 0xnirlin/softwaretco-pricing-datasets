# SoftwareTCO — Open B2B Software Pricing & Hidden-Fee Datasets (MIT)

**Publisher:** SoftwareTCO — independent software cost audits ([https://softwaretco.com](https://softwaretco.com))
**Release:** `2026-11` (39 audited B2B SaaS vendors · 69 documented hidden fees, processing spreads, and lock-in clauses)
**License:** MIT License (free to cite, analyze, embed, or mirror with attribution to SoftwareTCO)

## Overview

SoftwareTCO audits published pricing tiers, payment processing schedules, add-on fees, and contract cancellation clauses across operational SMB software categories:

- **MedSpa, Salon & Boutique Fitness (`med`):** [https://softwaretco.com/wellness-clinics/](https://softwaretco.com/wellness-clinics/) · [3-Year TCO Calculator](https://softwaretco.com/calculators/medspa-salon-software-cost/)
- **Field Service, Trades & Roofing CRM (`fs`):** [https://softwaretco.com/field-service/](https://softwaretco.com/field-service/) · [Field Service Calculator](https://softwaretco.com/calculators/field-service-tco/) · [Roofing CRM Calculator](https://softwaretco.com/calculators/roofing-construction-crm-cost/)
- **Restaurant POS Systems (`pos`):** [https://softwaretco.com/restaurant-pos/](https://softwaretco.com/restaurant-pos/) · [Restaurant POS Calculator](https://softwaretco.com/calculators/restaurant-pos-fees/)
- **Landlord & Property Management (`pm`):** [https://softwaretco.com/property-management/](https://softwaretco.com/property-management/) · [Landlord Cost Calculator](https://softwaretco.com/calculators/landlord-software-cost/)
- **SMB AI Phone Receptionists (`air`):** [https://softwaretco.com/ai-receptionist/](https://softwaretco.com/ai-receptionist/) · [AI Receptionist ROI Calculator](https://softwaretco.com/calculators/ai-receptionist-cost/)

## Files & Data Dictionary

### 1. `vendors-rate-cards-2026-11.csv`
One row per audited vendor (`39` vendors verified `2026-11-28`):
- `vendor_id`: Canonical SoftwareTCO vendor slug (e.g., `boulevard`, `mindbody`, `jobber`, `servicetitan`, `toast`, `appfolio`).
- `name`: Official vendor name.
- `pillar`: Vertical code (`med`, `fs`, `pos`, `pm`, `air`).
- `starting_monthly_usd`: Lowest published base monthly USD tier (blank when strictly quote-gated).
- `tier_count`: Count of audited subscription tiers.
- `requires_annual_contract`: `true` if a mandatory 12+ month contract applies.
- `minimum_term_months`: Contract minimum term in months.
- `cancellation_notice_days`: Required written notice window before renewal/cancellation.
- `hidden_fee_count`: Number of audited secondary fee items logged in `vendor-hidden-fees-2026-11.csv`.
- `monetized_affiliate`: `true` for open affiliate partner programs; `false` for unmonetized benchmark anchors (`$0` commission).
- `last_audited_at`: Date of most recent primary-source rate-card check.
- `pricing_page_url`: Official vendor primary pricing URL.
- `softwaretco_audit_url`: Full SoftwareTCO pricing & contract teardown URL.

### 2. `vendor-hidden-fees-2026-11.csv`
One row per documented secondary fee, processing rate, onboarding package, or lock-in charge (`69` line items verified `2026-11-28`):
- `vendor_id`, `vendor_name`, `pillar`
- `fee_category`: `payment_processing`, `onboarding`, `hardware`, `addon`, `sms`, `early_termination`, `marketplace`, etc.
- `fee_label`: Short fee identifier.
- `rate_pct`: Percentage rate where applicable (e.g., `2.65` for 2.65% card processing or `20` for 20% marketplace commission).
- `amount_usd`: Fixed USD fee component where applicable.
- `frequency`: Billing cadence (`per_transaction`, `monthly`, `one_time`, `annual`, etc.).
- `disclosure_note`: Plain-language audit summary.
- `last_audited_at`, `source_url`: Verification date and primary vendor URL.

## Methodology & Affiliate Disclosure

Every number is compiled directly from official vendor rate cards, merchant payment schedules, and public terms of service — full methodology at [https://softwaretco.com/methodology/](https://softwaretco.com/methodology/) and live public audit log at [https://softwaretco.com/changelog/](https://softwaretco.com/changelog/).

**Disclosure:** SoftwareTCO earns referral commissions from some open partner programs listed in `vendors-rate-cards-2026-11.csv` (`monetized_affiliate=true`) at zero extra cost to buyers, and `$0` from unmonetized enterprise benchmark anchors (`monetized_affiliate=false`, including Mindbody, ServiceTitan, Toast, Clover, AppFolio, Buildertrend, Simpro, Zenoti, and Vagaro). Commission status never alters pricing math or table rows.

## Citation

> SoftwareTCO Research Desk (2026). *SoftwareTCO Open B2B Software Pricing & Hidden-Fee Datasets (Release 2026-11).* https://softwaretco.com/methodology/
