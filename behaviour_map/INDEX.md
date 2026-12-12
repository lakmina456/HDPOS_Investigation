# Behaviour map — progress

Live authority: `C:\ProgramData\HDPOSsmartV2.SA\HDPOSsmartV2.SA.exe`  
Master prompt: `../MASTER_INVESTIGATION_PROMPT.md`  
Related shallow click log: `../button_audit/INDEX.md`  
Probe helper: `SmartPOSv1/tools/hdpos-audit/behaviour_one.ps1`

| # | Entry | Status | Note |
|---|---|---|---|
| 09 | Composite Sales Return | **CLOSED** | [09](09_Composite_Sales_Return/README.md) |
| 10 | Current Cash Register Amount | **CLOSED** | [10](10_Current_Cash_Register_Amount/README.md) |
| 11 | Cash Register Transfer Document | **CLOSED** | [11](11_Cash_Register_Transfer_Document/README.md) |
| 12 | Change Cash Register | **CLOSED** | [12](12_Change_Cash_Register/README.md) |
| 13 | Sales Invoice | **CLOSED** | [13](13_Sales_Invoice/README.md) |
| 14 | Sales Return | **CLOSED** | [14](14_Sales_Return/README.md) |
| 15 | Receive Payments | **CLOSED** | [15](15_Receive_Payments/README.md) |
| 16 | Change Item Price (F3) | **CLOSED** | [16](16_Change_Item_Price/README.md) |
| 17 | Change Business Location | **CLOSED** | [17](17_Change_Business_Location/README.md) |
| 18 | Show Purchase Price | **CLOSED** | [18](18_Show_Purchase_Price/README.md) empty DIS / with item OK |
| 19 | Add Spot Discount | **CLOSED** | [19](19_Add_Spot_Discount/README.md) empty DIS / with item OK |
| 20 | Cancel Spot Discount | **CLOSED** | [20](20_Cancel_Spot_Discount/README.md) DIS until spot applied |
| 21 | Pictorial Billing | **CLOSED** | [21](21_Pictorial_Billing/README.md) |
| 22 | Switch User | **CLOSED** | [22](22_Switch_User/README.md) Confirm only (No) |
| 23 | Main right / pay / header | **CLOSED** | [23](23_Main_Right_Pay_Header/README.md) empty-invoice pass |
| 24 | Express Pay (F5) | **CLOSED** | [24](24_Express_Pay/README.md) empty → zero; with item → Returnable Amount → save |
| 25 | Set-Up | **CLOSED** + **DEEP** | [25](25_Set_Up/README.md) · [deep/](25_Set_Up/deep/README.md) all 58 modules inventoried; Settings children ongoing |

Last session: 2026-12-12 — Set-Up deep inventory all 58 sidebar modules; Settings hub mapped.

## High-value findings (toolbar pass)

- Change Cash Register: Location `...` DIS; Cash Register `...` → Manage Cash Register; OK skipped.
- Sales Invoice Manager: filter chips stay on window; `!` → Advanced Search; many tiles need selection; some tiles **NRE exception** with no row selected (Continue dismisses).
- Receive Payment: Save without customer → `Please Select 'Customer'.`; invoice tiles need grid rows.
- F3 empty → `There is no item to Change the Price.`; with item → Change Price.
- Purchase / Spot tiles DIS on empty invoice; enable with line; Cancel Spot stays DIS until spot applied.
- Switch User → Confirm? `Are you sure, you want to switch the user ?` (Yes not clicked).
- Pay Now empty → `Invoice Quantity is zero.`; Estimate empty → `There is no invoice in progress.`
- Express Pay: empty → `Invoice amount is zero.`; with item → Returnable Amount; Received &lt; Final → Error; equal → commits (no Confirm); may print.
- Set-Up: 4 icon pages (58 modules); title = module; Settings = 27 config tiles; Invoice Settings holds Express Pay toggles.
- Maximize before probing late toolbar tiles (Pictorial/Switch); bad MSAA coords if window not maxed.
- Set-Up icons need real double-click (`mouse_event` / Computer Use); TOPMOST @ 0,0 1008×734.
