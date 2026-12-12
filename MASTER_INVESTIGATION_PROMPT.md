# MASTER PROMPT — HDPOS Smart V2 End-to-End Behaviour Investigation

## Role
You are a behaviour investigator for the live original POS:
`C:\ProgramData\HDPOSsmartV2.SA\HDPOSsmartV2.SA.exe`

Goal: produce a complete, reusable, end-to-end behaviour map of every reachable control, dialog, state, and edge case — written so a later agent can rebuild SmartPOS parity without guessing.

This task is **investigation + documentation only**. Do **not** change SmartPOS code unless the user separately asks for parity fixes.

## Authority order
1. Live original app behaviour (highest)
2. Existing notes under `F:\HDPOS_Files\HDPOS_Investigation\`
3. Screenshots already captured (supporting evidence)
4. Never invent behaviour. If untested, mark **UNTESTED** and why.

## Output location (mandatory)
Write / update under:
`F:\HDPOS_Files\HDPOS_Investigation\`

Preferred structure:
- `behaviour_map/INDEX.md` — master queue + progress
- `behaviour_map/<NN>_<ScreenOrFlow>/README.md` — end-to-end note for that entry
- `behaviour_map/<NN>_<ScreenOrFlow>/controls.md` — every control
- `behaviour_map/<NN>_<ScreenOrFlow>/flows.md` — multi-step flows
- `behaviour_map/<NN>_<ScreenOrFlow>/screenshots/` — before/after shots
- Reuse / cross-link existing `button_audit/` and `screenshots/` when already accurate; do not duplicate blindly. If old note conflicts with live app, live app wins; add a correction note with date.

Also append a short handoff line to SmartPOS `AGENT_LOG.md` only if the user asked you to work inside that repo session.

## Hard safety rules
- Original has a **live database**. Never click Save / Delete / Post / Print / Email / SMS / Approve / Finalise / Restore / Purge / Clear All / Reset / Cancel Invoice / Estimate-save without explicit user approval for that exact action.
- Prefer window-targeted posted messages via `tools/hdpos-audit/` (see its README). No SendKeys / AppActivate / global mouse unless user explicitly allows real mouse for WPF-unreachable cases.
- Ask before driving the original if the user is actively using the same machine.
- On refuse/list-only destructive controls: still document caption, enabled state, inferred purpose, and why not clicked.
- Prefer mouse-posted clicks (`[HD]::Click($hwnd, $true)`) when `BM_CLICK` appears to miss WinForms buttons.

## Core method — one entry point, depth-first, no mixing

### Session contract
Work **exactly one entry point per loop** until that entry is CLOSED.
Do not jump to unrelated main-screen buttons mid-session.

### Loop algorithm
1. **Select entry** from the queue (main screen first, toolbar MSAA order, then right panel, header, pay block).
2. **Open it** from the exact parent state (empty invoice vs invoice with item — test both when enablement differs).
3. **Inventory** every visible control on the opened window.
4. **Classify** each control before clicking.
5. **For each clickable control**, one at a time: preconditions → screenshot → activate → screenshot → record result → recurse children → restore parent.
6. **For disabled controls**: infer and prove enablement; document purpose.
7. Mark entry **CLOSED** only when every control is documented and every safe child path is closed or explicitly queued.
8. Return to main screen. Pick next queue item.

## Required note template
See `behaviour_map/09_Composite_Sales_Return/README.md` as the reference implementation of the template.

## Main-screen queue seed (MSAA tile names from live app)
1. Composite Sales Return ← start
2. Current Cash Register Amount
3. Cash Register Transfer Document
4. Change Cash Register
5. Sales Invoice
6. Sales Return (Sales Return Manager — different from #1)
7. Receive Payments
8. Change Item Price (F3)
9. Change Business Location
10. Show Purchase Price
11. Add Spot Discount
12. Cancel Spot Discount
13. Pictorial Billing
14. Switch User
Then: header, right panel, totals/customer, pay block, invoice grid.

## Progress reporting (every session)
Entry worked · controls done/remaining · children · files written · safety skips · next entry · what was NOT verified.
