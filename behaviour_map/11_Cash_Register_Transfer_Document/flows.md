# 11 Add New Cash Transfer — flows

## Flow A — Open / cancel

1. Main → toolbar **Cash Register Transfer Document**.
2. **Add New Cash Transfer** opens with transfer number, expected cash/card/cheque totals.
3. **Cancel** → main immediately (no Confirm Exit).

**Verified.**

## Flow B — Transfer to another register

1. Select **Transfer To Cash Register** (default-oriented).
2. To Cash Register `...` enabled → **Select To Cash Register** (Search / OK / Cancel).
3. To Bank / Select Bank Account stay disabled.
4. Adjust Cash Amount if needed; optional note via Pick Message.
5. Save / Save & Print **not** run.

**Verified** through picker open+cancel.

## Flow C — Empty cash register to bank

1. Select **Empty Cash Register**.
2. To Cash Register lookup disables; To Bank `...` enables.
3. Open bank picker; Cancel out.
4. Select Bank Account may stay disabled until bank chosen (**UNTESTED** after OK).

**Verified** enablement flip + bank `...` enablement in clean Empty-mode dump.

## Flow D — Card additional detail

1. Card Details tile **Show Additional Transaction Detail**.
2. Opens **Credit Card Transaction Detail** (reference, merchant, approval, card number, etc.).
3. Close → back to transfer window.

**Verified.**

## Flow E — Pick Message edge

1. Pick Message → Manage Document Note.
2. OK with nothing selected → Information `Please select note.`
3. Close (not OK) exits note picker.

**Verified.**

## Flow F — Persist (blocked)

Save (F8) / Save & Print (F5) not clicked.
