# 11 Add New Cash Transfer — controls

| ID | Region | Caption | Type | Enabled (transfer mode) | Enablement / action | Risk | Evidence |
|---|---|---|---|---|---|---|---|
| H1 | Header | Cash Transfer Number | static | — | next number | V | `001` |
| H2 | Header | Date | static | — | today | V | `001` |
| H3 | Header | Business Location + `...` | edit+btn | DIS | locked | V | `001` |
| H4 | Header | Empty Cash Register | check/radio | en | enables To Bank path; disables To Cash Register | V | `012` |
| H5 | Header | Help `?` (empty) | button | en | no dialog proven | U | — |
| F1 | From | From Cash Register + `...` | edit+btn | DIS | locked to current | V | `001` |
| M1 | Mode | Transfer To Cash Register | check/radio | en | enables To Cash Register `...` | V | `013` |
| T1 | Dest | To Cash Register + `...` | edit+btn | en in transfer | Select To Cash Register | V | `020` |
| B1 | Dest | To Bank + `...` | edit+btn | DIS in transfer / en in empty | bank picker | V | empty dump / `024` |
| B2 | Dest | Select Bank Account + `...` | edit+btn | DIS | likely after bank; U | U | — |
| C1 | Cash | Current Cash Amount Expected | static | — | display | V | `001` |
| C2 | Cash | Cash Amount | edit | en | prefilled; editable | V | live |
| C3 | Cash | Select Denomination | label/? | — | U click target | U | — |
| K1 | Card | Card Amount / slips / submitted | statics+grid | — | display + selection tiles | V | `001` |
| K2 | Card | Select All / Unselect All / Invert | tiles | en | selection only | V | tiles |
| K3 | Card | Show Additional Transaction Detail | tile | en | Credit Card Transaction Detail | V | `022` |
| FC | Food | Food coupon amounts | static | — | display | V | `001` |
| CH | Cheque | Cheque amounts / counts | static+grid | — | display + selection tiles | V | `001` |
| N1 | Footer | Note + Pick Message | edit+btn | en | Manage Document Note; OK empty → Information | V | `021` + msg |
| N2 | Footer | Total Expected / Submitted | static | — | display | V | `001` |
| S5 | Footer | Save && Print (F5) | button | en | **NOT CLICKED** | S | — |
| S8 | Footer | Save (F8) | button | en | **NOT CLICKED** | S | — |
| X1 | Footer | Cancel | button | en | closes to main, **no Confirm** | V | cancel |
