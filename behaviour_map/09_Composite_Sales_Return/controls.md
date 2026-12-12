# 09 Composite Sales Return — control inventory

Legend: **V** = verified live 2026-12-12 · **S** = skipped safety · **U** = untested enablement

| ID | Region | Caption / name | Type | Shortcut | Enabled on open (empty, Allow off) | Enablement rule | Action result | Risk | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| T1 | Toolbar | Edit Sales Return Tax | tile | — | en | needs selected line for detail | No line → Information; with line → Change Tax Structure Detail For Item | V | `030`/`032`/`067` |
| T2 | Toolbar | Change Sales Return Tax | tile | — | en | always (opens manager) | Tax Manager | V | `033` |
| H1 | Header | Help `?` (empty caption @1427,222) | button | — | en | — | No dialog observed | U | live click |
| BL | Header | Select Business Location + `...` | edit+btn | — | DIS | U | — | V/U | open inventory |
| SR | Header | Sales Return Number | link/static | — | shows next number | U click | Displays `Hyp-SR0000n` | U | open |
| DT | Header | Date | link/static | — | shows today | U click | Displays date | U | open |
| AW | Header | Allow to Return Without Invoice | check | — | en | toggle | On: enables Select Item, disables invoice side; Off: reverse. View Sales Invoice tends DIS until invoice/items | V | `010`/`011`/`050` |
| CU | Customer | Customer + `...` | edit+btn | — | en | — | Customer Manager | V | `021` |
| OB | Customer | Outstanding Balance | readonly | — | shows 0.00 | customer-driven | Display | V | open |
| WH | Customer | Warehouse + `...` | edit+btn | — | en | — | Select Warehouse (Search/OK/Cancel) | V | `probe_warehouse` |
| EM | Customer | Customer Email + Send email | edit+btn | — | email en; Send email en | S on Send | May send mail | S | — |
| SM | Customer | Mobile + Send SMS | edit+btn | — | mobile en; Send SMS DIS | U | SMS | V/U | mobile had value still DIS |
| BI | Select Item | Barcode / Item Name / Search Code + `...` | edits+btns | Alt hints in labels | DIS on open | Allow ON | `...` → Select Item | V | after Allow |
| IV | Select Invoice | Invoice Number + `...` | edit+btn | — | en on open | Allow OFF | Sales Invoice Manager | V | `051` |
| RF | Select Invoice | Reference Number + `...` | edit+btn | — | en on open | Allow OFF | Sales Invoice Manager (prior audit) | V/U | audit 025 |
| BN | Select Invoice | By Item Name | button | — | en when Allow OFF; DIS when Allow ON | Allow OFF | Select Item By Name | V | `069` |
| AA | Select Invoice | Add All Items from Invoice | button | — | DIS when Allow ON; en when Allow OFF | Allow OFF + invoice context | Loads lines; may Warning on expired items; enables Sales Tax Detail / View Sales Invoice | V | `053`/`055`/`060` |
| R1 | Refund | Issue StoreCredit | radio | — | en (default) | — | Selects refund mode; no dialog | V | click |
| R2 | Refund | Return Cash | radio | — | en | — | Selects mode; other modes stayed DIS | V | `068` |
| R3–R6 | Refund | GiftCard / Cheque / BankTransfer / Save Advance | radio | — | DIS | U | — | U | — |
| A1 | Actions | View Sales Invoice | button | — | DIS (Allow off, no invoice) / en with invoice lines | needs invoice context | Sales Invoice Details | V | `062` |
| A2 | Actions | Sales Tax Detail | button | — | DIS empty | needs line | Tax Structure Detail | V | `061` |
| A3 | Actions | Change Quantity F2 | button | F2 | en | line for dialog | Enter Batch Quantity (OK F8 / Cancel); empty = no-op | V | `065` |
| A4 | Actions | Change Price F3 | button | F3 | en | line for dialog | Change Price (Change F8 / Cancel); empty = no-op | V | `066` |
| A5 | Actions | Remove Item F4 | button | F4 | en | line for confirm | Confirm Delete Yes/No | V | `071` |
| A6 | Actions | Show/Hide Taxes F11 | button | F11 | en | — | Stays on CSR; toggles tax columns | V | `063`/`064` |
| CH | Charges | Additional Tax / Freight / Packing | fields | — | DIS/readonly here | U | Display 0.00 | V/U | — |
| SE | Charges | Sales Executive + `...` | edit+btn | — | en | — | Select Employee | V | probe |
| NT | Notes | Notes + Pick Message | edit+btn | — | en | — | Manage Document Note | V | `031` |
| TT | Totals | Total / Round Off / Grand / Subsidy / Pending | readonly | — | 0.00 empty | lines update | After Add All: Total/Grand 275.00 sample | V | `060` |
| P5 | Footer | Accept && Print (F5) | button | F5 | en | S | Persist + print | S | — |
| P8 | Footer | Accept (F8) | button | F8 | en | S | Persist return | S | — |
| CX | Footer | Cancel | button | — | en | — | Confirm Exit → Yes closes to main | V | `072`/`099` |
