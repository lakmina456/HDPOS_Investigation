# 10 Current Cash Register Amount — flows

## Flow A — Open and close

1. Main billing (empty or with items).
2. Toolbar **Current Cash Register Amount**.
3. Modal **Cash Register Amount Details** shows register summary; main disabled.
4. **Close** (`BM_CLICK`) → main restored.
5. **Esc** does not close.

**Verified.**

## Flow B — Print (blocked)

Print (F5) enabled always on open. **Not clicked** (printer / side effects).

## Flow C — With invoice in progress

Tile stays enabled with a line on the invoice. Dialog opens same way. Closing does not clear the invoice. (Test line cancelled afterwards via Cancel Invoice F10 → Confirm Yes.)

**Verified.**
