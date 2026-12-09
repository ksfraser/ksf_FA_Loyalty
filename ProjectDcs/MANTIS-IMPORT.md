# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Loyalty

**Repo:** `ksf_FA_Loyalty`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 1 total (1 active, 0 resolved historical) — Idea 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Ideas / Proposals

### Mantis #0000062 — Referral (Affiliate) Module
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000062 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=62
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> There are a number of referal plugins for Woo.
> 
> This may also be something we can do in CRM
> 
> 1st purchase referal module
> 
> *track who referred (add dropdown on customer entry screen or standalone)
> 
> *Config value - referal price group (pre sale)
> 
> *Config value - post sale price group
> 
> *Config value - what percentage discount on first purchase
> 
> *Config value - what percentage reward for referal fee on first purchase
> 
> *Config value - is referal fee flat or percentage
> 
> **can't be percentage unless also first sale config
> 
> *Config value - does referal be paid upon first sale or on lead creation?
> 
> **lead creation requires flat fee - no percentage to be calculated
> 
> *Config value - how is the referal fee paid?
> 
> On first purchase (need to check customer history), trap the sale. 
> 
> *Check against price book.
> 
> *If config value first sale, look up referal fee.
> 
> **Calculate referal fee
> 
> ***check to see if a referal for this customer has already been paid
> 
> *Calculate discount
> 
> *Change customer (branch?) price group from pre to post sale price group.
> 
> **Put a notice on the screen.
> 
> On customer payment
> 
> *Apply referal fee to referrer account through pre-payment or coupon or... (refer paid by config)

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000062](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=62) | UC | [`UC-LOY-001-referral-affiliate-module.md`](UC-LOY-001-referral-affiliate-module.md) |
