# 11 Cash Register Transfer Document

Status: **CLOSED** (parent)  
Parent entry: Main billing toolbar tile **Cash Register Transfer Document** (MSAA Idx 4)  
Window title: **Add New Cash Transfer**  
Date: 2026-12-12  
Verified against: live `HDPOSsmartV2.SA.exe`  
Screenshots: `screenshots/`  
Cross-link: `../../button_audit/screenshots/11_Window_Add_New_Cash_Transfer.md`

## Corrections vs older button_audit

- Mode radios **Empty Cash Register** vs **Transfer To Cash Register** change which destination lookup is enabled (not “nothing changed”).
- **Cancel** closes back to main **without** Confirm (unlike Composite Sales Return).
- **Pick Message** → Manage Document Note; OK with no selection → **Information**: `Please select note.` Use **Close** to dismiss the note picker (OK loops Information).
- **Show Additional Transaction Detail** (card strip tile) → **Credit Card Transaction Detail**.
- To Cash Register `...` → **Select To Cash Register** (not a no-op).

## 1. Entry

| | |
|---|---|
| From | Main billing |
| Trigger | Toolbar tile `Cash Register Transfer Document` |
| Enabled on empty invoice | Yes (**verified**) |
| Opens | **Add New Cash Transfer** |

Default (this DB): Cash Transfer Number `Hyp-TD00003`; Date today; Business Location locked; From Cash Register `01 - Manager's Drawer` locked; mode appears as Transfer-oriented (To Cash Register lookup enabled); Cash Amount prefilled with current cash; Card/Cheque/Food Coupon sections show expected totals matching register amount dialog; Total Expected / Total Submitted footers.

## 2. Window anatomy

1. Header: Cash Transfer Number · Date · Business Location (locked) · Help `?` · **Empty Cash Register** check/radio  
2. Transfer block: From Cash Register (locked) · **Transfer To Cash Register** · To Cash Register + `...` · To Bank + `...` · Select Bank Account + `...`  
3. **Cash Details**: Current Cash Amount Expected · Cash Amount (editable) · Select Denomination  
4. **Card Details**: amounts, slip counts, grid + tiles Select All / Unselect All / Invert Selection / Show Additional Transaction Detail  
5. **Food Coupon Details**  
6. **Cheque Details**  
7. Note + Pick Message · Total Expected · Total Submitted · Save & Print (F5) · Save (F8) · Cancel  

## 3. Mode enablement (**verified**)

| Control | Transfer To Cash Register mode | Empty Cash Register mode |
|---|---|---|
| To Cash Register + `...` | **enabled** → Select To Cash Register | **disabled** |
| To Bank + `...` | **disabled** | **enabled** (opens bank picker when exercised) |
| Select Bank Account + `...` | **disabled** | stayed **disabled** until bank chosen (**UNTESTED** after pick) |
| Business Location / From Register `...` | disabled | disabled |
| Cash Amount edit | enabled | enabled |
| Save / Save & Print | enabled (not clicked) | enabled |

## 4. Controls

See [controls.md](controls.md).

## 5. Flows

See [flows.md](flows.md).

## 6. Keyboard

| Key | Action | Notes |
|---|---|---|
| F5 | Save & Print | **NOT CLICKED** |
| F8 | Save | **NOT CLICKED** |

## 7. Messages

| Title | Body | Trigger |
|---|---|---|
| Information | Please select note. | Pick Message → OK with no note selected |

## 8. Children

| Child | Opened by |
|---|---|
| Select To Cash Register | To Cash Register `...` (transfer mode) |
| Bank / account picker | To Bank `...` (empty mode) — title captured when open succeeds |
| Manage Document Note | Pick Message |
| Credit Card Transaction Detail | Show Additional Transaction Detail tile |
| Information | note OK without selection |

Deep tile crawls of note picker: see `button_audit` Manage Document Note notes.

## 9. Not clicked

Save (F8), Save && Print (F5) — would persist cash transfer / print.

## 10. Unknowns / UNTESTED

- Exact title of To Bank picker (screenshot `024` when captured).
- Whether selecting a bank enables Select Bank Account.
- Select Denomination click target (label present; no clear button in inventory).
- Help `?` buttons (empty caption) — no dialog proven this session.
- Select All / Unselect All / Invert Selection effects on card/cheque grids (in-window selection only; no new window).
- Behaviour with invoice in progress on main.
- Validation messages on Save with empty destination.

## 11. Close criteria

- [x] Inventory + mode enablement  
- [x] Safe lookups / tiles probed  
- [x] Cancel exit verified (no confirm)  
- [x] Saves skipped  
- [x] Back on main  

## Parity hint

SmartPOS Add New Cash Transfer must gate To Register vs To Bank by Empty vs Transfer mode; Cancel should dismiss without Confirm; Cash Amount editable; card detail tile opens read-only card txn detail; never auto-OK note picker.
