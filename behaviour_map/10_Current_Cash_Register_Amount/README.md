# 10 Current Cash Register Amount

Status: **CLOSED**  
Parent entry: Main billing toolbar tile **Current Cash Register Amount** (MSAA Idx 3)  
Opened by: toolbar tile  
Date: 2026-12-12  
Verified against: live `HDPOSsmartV2.SA.exe`  
Screenshots: `screenshots/`  
Cross-link: `../../button_audit/screenshots/10_Window_Cash_Register_Amount_Details.md`

## Corrections vs older button_audit

- Window title is **Cash Register Amount Details**.
- **Close** does close the dialog (older audit said “nothing visible changed” — wrong; use `BM_CLICK`).
- Dialog is **modal**: while open, main `HDPOS Smart V2` is disabled (`DIS`).
- **Esc does not close** (verified). Close button required.
- Only interactive controls: **Print (F5)** and **Close**. All amounts are static labels.

## 1. Entry

| | |
|---|---|
| From | Main billing |
| Trigger | Toolbar tile `Current Cash Register Amount` |
| Enabled | Empty invoice **and** invoice-with-item (**verified** both) |
| Blocks open? | None observed |
| Opens | **Cash Register Amount Details** (modal) |

## 2. Window anatomy (read-only summary)

Values observed this session (live DB; will change over time):

| Label | Value seen |
|---|---|
| Business Location | Hyper Drive Grocery Store |
| Cash Register Number | 01 - Manager's Drawer |
| Current Cash | 87,17,644.45 |
| Number of Cheques | 1 · with amount 11,775.00 |
| Number of credit card slips | 5 · with amount 6,998.76 |
| Current Food Coupon Amount | 0.00 |
| Total | 87,36,418.21 |

Layout: header location/register · cash · cheque count/amount · card slips count/amount · food coupon · footer Total + Print (F5) + Close.

No toolbar tiles. No editable fields. No grid.

## 3–4. Controls / disabled

See [controls.md](controls.md). No conditionally disabled controls besides none — Print and Close always enabled on open.

## 5. Flows

See [flows.md](flows.md).

## 6. Keyboard

| Key | Action | Notes |
|---|---|---|
| F5 | Print | **NOT CLICKED** (print/persist risk) |
| Esc | — | Does **not** close (**verified**) |

## 7. Messages

None for open/close path. Print path untested.

## 8. Children

None.

## 9. Not clicked

| Control | Why | Purpose |
|---|---|---|
| Print (F5) | May print / hit printer spooler | Print current register amount summary |

## 10. Unknowns

- Exact Print destination (printer dialog vs silent).
- Whether Total = Current Cash + cheques + cards + coupons (arithmetically plausible here: cash + cheques + cards ≈ total; food coupon 0).
- Multi-register values after Change Cash Register (depends on entry 12).

## 11. Close criteria

- [x] Inventory complete  
- [x] Close verified  
- [x] Enablement empty + with-item verified  
- [x] Print skipped with reason  
- [x] Back on main; test invoice cancelled (Confirm Yes) after with-item probe  

## Parity hint

SmartPOS cash-register amount dialog should be modal read-only summary with matching labels, Print (F5) + Close, Esc not required to match if Close works; do not treat as editable form.
