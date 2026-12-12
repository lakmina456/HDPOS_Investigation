# 09 Composite Sales Return

Status: **CLOSED** (parent window)  
Parent entry: Main billing toolbar tile **Composite Sales Return** (MSAA Idx 1; leftmost yellow loop-arrows tile)  
Opened by: toolbar tile click (always enabled on empty invoice in this session)  
Date: 2026-12-12  
Verified against: live `HDPOSsmartV2.SA.exe` via `tools/hdpos-audit/`  
Screenshots: `screenshots/`  
Cross-link shallow audit: `../../button_audit/screenshots/09_Window_Composite_Sales_Return.md`

## Corrections vs older button_audit (2026-12-12)

- Tile Idx 1 is **Composite Sales Return**, not “Refresh”. Separate tile **Sales Return** (Idx 8) opens Sales Return Manager.
- `Change Quantity F2` / `Change Price F3` are **not** DB-destructive by themselves; with a selected return line they open dialogs. Empty grid: no dialog (silent no-op).
- `Remove Item F4` opens **Confirm Delete** (in-memory list); Yes would remove line, not post a saved return.
- `View Sales Invoice` / `Sales Tax Detail` are conditional; audit “nothing changed” was empty-grid state.
- `Add All Items from Invoice` enables when **Allow to Return Without Invoice** is unchecked (invoice mode), including when an invoice number is already present.
- `Cancel` does not close silently: opens **Confirm Exit**.

## 1. Entry

| | |
|---|---|
| From | Main billing (`HDPOS Smart V2`), empty invoice OK |
| Trigger | Toolbar tile MSAA name `Composite Sales Return` |
| Shortcut | None observed on main for this tile |
| Blocks open? | None observed on empty invoice (**verified**) |
| Opens | Modal-ish window titled **Composite Sales Return** |

Default on open (this DB): Business Location = store name (read-only + disabled `...`); Sales Return Number link `Hyp-SR00005`; Date `12/12/2026`; Allow Without Invoice unchecked; Customer empty; Outstanding 0.00; Warehouse = store; refund = Issue StoreCredit; grid empty; totals 0.00.

## 2. Window anatomy

1. **Toolbar** (2 tiles): Edit Sales Return Tax · Change Sales Return Tax · Help `?` (empty-caption button top-right)
2. **Header**: Business Location (locked) · Sales Return Number · Date · Allow to Return Without Invoice
3. **Customer / warehouse**: Customer + `...` · Outstanding Balance · Warehouse + `...` · Email + Send email · Mobile + Send SMS
4. **Select Item** (left group) vs **Select Invoice** (right group) — mutually gated by Allow checkbox
5. **Refund method** radios: StoreCredit · Return Cash · GiftCard · Cheque · BankTransfer · Save Advance Amount
6. **Grid** of return lines
7. **Blue action buttons**: View Sales Invoice · Sales Tax Detail · Change Qty F2 · Change Price F3 · Remove Item F4 · Show/Hide Taxes F11
8. **Charges / notes / executive**: Additional Tax · Freight · Packing · Sales Executive · Notes · Pick Message
9. **Totals**: Total Amount · Round Off · Grand Total · Subsidy · Customer Pending
10. **Accept & Print (F5)** · **Accept (F8)** · **Cancel**

## 3. Control inventory

See [controls.md](controls.md).

## 4. Disabled / conditional (summary)

| Control | Disabled when | Enables when |
|---|---|---|
| Business Location `...` | Always in this session | **UNTESTED** (likely multi-location / permission) |
| Select Item fields + `...` | Allow Without Invoice **off** | Allow **on** |
| Invoice Number / Ref `...`, By Item Name | Allow **on** | Allow **off** |
| Add All Items from Invoice | Allow **on** | Allow **off** |
| View Sales Invoice | No source invoice context | Invoice loaded / items from invoice |
| Sales Tax Detail | No line / no tax context | At least one return line present |
| Send SMS | Always DIS this session (mobile had value) | **UNTESTED** (config / checkbox / gateway) |
| GiftCard / Cheque / BankTransfer / Save Advance | Always DIS this session | **UNTESTED** (payment method setup / customer) |
| Freight / Packing / Additional Tax edits | Read-only / DIS this session | **UNTESTED** |
| Accept / Accept & Print | Enabled even empty | **NOT CLICKED** (persists) |

## 5. Flows

See [flows.md](flows.md).

## 6. Keyboard map

| Key | Action | Works when | Notes |
|---|---|---|---|
| F2 | Change Quantity | Line selected | Opens **Enter Batch Quantity**; empty grid = no-op |
| F3 | Change Price | Line selected | Opens **Change Price**; Cancel safe |
| F4 | Remove Item | Line selected | **Confirm Delete**; No keeps line |
| F5 | Accept & Print | Always enabled visually | **NOT CLICKED** |
| F8 | Accept (also OK in child dialogs) | CSR accept / qty OK | Accept on CSR **NOT CLICKED** |
| F11 | Show/Hide Taxes | Always | Stays on CSR; toggles tax columns (**verified** stay-on-window) |
| Esc | Close some dialogs | Varies | Prefer Cancel/No buttons; some need mouse click |

## 7. Messages catalogue

| Title | Body (exact) | Trigger |
|---|---|---|
| Information | Please select the Item to show the tax details. | Edit Sales Return Tax with no line |
| Warning | Item "Amul Pasturised Butter 100g" with Barcode "T00080" has an expiry date of "04/12/2017" this is "3531""days" earlier than today. | Add All Items (expired stock) — punctuation as shown |
| Confirm Delete | Are you sure, you want to remove "Amul Pasturised Butter 100g" from list? | Remove Item F4 |
| Confirm Exit | Are you sure, you want to cancel composite sales return? | Cancel |

## 8. Open children (open-level done)

| Child | Opened by | Deep note |
|---|---|---|
| Customer Manager | Customer `...` | `button_audit/..._Customer_Manager.md` |
| Select Warehouse | Warehouse `...` | open-level here |
| Select Item | Item Name / Search Code `...` (allow-without mode) | open-level |
| Select Employee | Sales Executive `...` | open-level |
| Manage Document Note | Pick Message | open-level / audit |
| Sales Invoice Manager | Invoice / Ref `...` | open-level / audit |
| Select Item By Name | By Item Name | open-level |
| Tax Manager | Change Sales Return Tax tile | open-level / audit |
| Change Tax Structure Detail For Item | Edit Sales Return Tax (with line) | open-level |
| Tax Structure Detail | Sales Tax Detail | open-level |
| Sales Invoice Details | View Sales Invoice | open-level |
| Enter Batch Quantity | F2 | open-level |
| Change Price | F3 | open-level |
| Confirm Delete / Confirm Exit / Information / Warning | as above | messages captured |

## 9. Not clicked (safety)

| Control | Why | Inferred purpose |
|---|---|---|
| Accept (F8) | Would save sales return | Persist return |
| Accept && Print (F5) | Save + print | Persist + print |
| Send email | May send / queue email | Customer email |
| Send SMS | Disabled anyway | Customer SMS |
| Change (F8) inside Change Price | Would alter line price | Price override |
| OK (F8) inside Enter Batch Quantity after edit | Would change qty | Qty change (Cancel used) |
| Yes on Confirm Delete | Would remove line | In-memory remove (No used) |

## 10. Unknowns / UNTESTED

- Help `?` button: click produced no new top-level window (**verified** no dialog); may open external help — **UNTESTED** further.
- Exact enablement for GiftCard / Cheque / BankTransfer / Save Advance Amount.
- Exact enablement for Send SMS (mobile populated still DIS).
- Whether Freight/Packing become editable under settings.
- Business Location `...` enablement.
- Date / Sales Return Number link click behaviour.
- Accept validation messages on empty return.
- Without-invoice full add-item → accept path.
- Reference Number picker distinct from Invoice Number (both opened Sales Invoice Manager in prior audit).

## 11. Close criteria checklist

- [x] Visible controls inventoried
- [x] Safe clickables exercised (or explained)
- [x] Disabled explained or marked UNTESTED with reason
- [x] Child windows documented at open-level / cross-linked
- [x] Returned to clean main (`HDPOS Smart V2`) via Cancel → Confirm Exit → Yes
- [ ] Full deep re-crawl of every Customer Manager tile — deferred to existing `button_audit` + future pass if needed

## Parity hint (observation only)

SmartPOS must treat leftmost main toolbar tile as **Composite Sales Return** (not refresh) if matching live HDPOS MSAA behaviour; keep separate **Sales Return** manager entry. Match Allow-checkbox mutual exclusion, Confirm Exit / Confirm Delete wording, expiry Warning on Add All, and F2/F3/F4/F11 behaviours above.
