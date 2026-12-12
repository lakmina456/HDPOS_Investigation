# 10 Current Cash Register Amount — controls

| ID | Region | Caption | Type | Shortcut | Enabled on open | Action | Risk | Evidence |
|---|---|---|---|---|---|---|---|---|
| L1 | Body | Business Location: + value | static | — | — | display | V | `001` |
| L2 | Body | Cash Register Number: + value | static | — | — | display | V | `001` |
| L3 | Body | Current Cash: + amount | static | — | — | display | V | `001` |
| L4 | Body | Number of Cheques: + count + with amount | static | — | — | display | V | `001` |
| L5 | Body | Number of credit card slips: + count + with amount | static | — | — | display | V | `001` |
| L6 | Body | Current Food Coupon Amount: + amount | static | — | — | display | V | `001` |
| L7 | Footer | Total: + amount | static | — | — | display | V | `001` |
| B1 | Footer | Print (F5) | button | F5 | en | **NOT CLICKED** | S | — |
| B2 | Footer | Close | button | — | en | closes modal → main | V | BM_CLICK |
