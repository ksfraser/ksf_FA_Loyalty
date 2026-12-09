# UC-LOY-001 — Referral (Affiliate) Module

@BABOK Related: (standalone import — no BR ancestor) — imported from Mantis #0000062
Status: Imported (new / open) — needs review
Module: ksf_FA_Loyalty
Imported as: Use Case (Mantis type: IDEA)

## Primary Actor

_To be determined when promoted (from Mantis #0000062)._

## Flow / Detail (from Mantis)

There are a number of referal plugins for Woo.

This may also be something we can do in CRM



1st purchase referal module

*track who referred (add dropdown on customer entry screen or standalone)

*Config value - referal price group (pre sale)

*Config value - post sale price group

*Config value - what percentage discount on first purchase

*Config value - what percentage reward for referal fee on first purchase

*Config value - is referal fee flat or percentage

**can't be percentage unless also first sale config

*Config value - does referal be paid upon first sale or on lead creation?

**lead creation requires flat fee - no percentage to be calculated

*Config value - how is the referal fee paid?



On first purchase (need to check customer history), trap the sale. 

*Check against price book.

*If config value first sale, look up referal fee.

**Calculate referal fee

***check to see if a referal for this customer has already been paid

*Calculate discount

*Change customer (branch?) price group from pre to post sale price group.

**Put a notice on the screen.



On customer payment

*Apply referal fee to referrer account through pre-payment or coupon or... (refer paid by config)

## Relationships

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0000062](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=62) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `UC-LOY-001-referral-affiliate-module.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived use case is promoted._
