# Read-back (the confirm-before-commit flow)

Read-back is the safety net that catches a **plausible-but-wrong** number. Missing-field and
plausibility checks reduce the *rate* of errors; only a human who knows the business catches
the residue. So read-back happens on **every commit**, never skipped.

## Questions come from three sources (merged)

1. **Missing** — a required column is empty.
2. **Model-declared uncertainty** — the parser/vision model flags an unreadable bit.
   (Useful, but *unreliable*: models are often confidently wrong. Never the safety net.)
3. **Code-detected implausibility** — deterministic, checked by our code, not the AI:
   - `amount ≠ qty × unit_price`
   - price wildly different from last known price
   - stock would go negative
   - quantity implausible for the product
   - total wildly off vs recent days
   - date in the future

Merged into **one short list, asked one question at a time**. Answers feed back and the
read-back re-renders.

## Typed input — what the trader sees

```
┌─────────────────────────────────────┐
│ Wetin I understand:                 │
│  • 3 bag rice × ₦13,500 = ₦40,500   │
│  • 2 beans × ₦15,000 = ₦30,000      │
│  • 1 bag rice → Aisha (credit) ₦13,500 │
│ Total today: ₦84,000                │
│  [E correct ✓]   [Change am ✗]      │
└─────────────────────────────────────┘
```

- Plain language, their numbers, **math shown** (`3 × 13,500 = 40,500`) so a bad figure is
  visible.
- One tap to confirm — **no countdown timer** (timers make people watch the timer, not the
  numbers).
- `Change am` → they restate in their own words → read-back re-renders.

## Photo / OCR input — source attached to every line

```
┌─────────────────────────────────────┐
│ From your paper (photo 3 of 5):     │
│  • 3 bag rice × ₦13,500 = ₦40,500   │
│    ↳ I read: "3 bag rice 13500"     │
│       [see the part] → image region │
│  • 2 beans  ₦30,000                 │
│    ↳ I read: "2 beans 15k"          │
│ ⚠ One thing I no sure: ₦40,500 or   │
│   ₦46,000?  [see the part]          │
│  [E correct ✓]   [Change am ✗]      │
└─────────────────────────────────────┘
```

- **`↳ I read: …`** shows the raw transcription next to the parsed row — the only way the
  trader catches "machine read 63,000, my book says 43,000".
- Uncertain items sit **above** the confirm button; uncertainty is asked before confirming.

## The order (always)

```
read-back shown → uncertain items asked (one at a time)
                → trader answers → card re-renders
                → trader taps "E correct ✓"
                → ONLY THEN: rows committed
```

## Behaviours

- **Draft vs committed:** before commit, corrections are free edits (no void). After commit,
  fixes are **void + correction row** (struck through), never an edit.
- **Big dumps:** show first few + "…and 12 more", or chunk by image ("photo 3 of 5"). The
  *batch* gets one final commit, not 20 separate ones.
- **Code flags are emphasised** distinctly from normal lines (e.g. a price jump).
- **Desktop:** same content, but the read-back highlights rows *in place* in the sheet, with
  the source snippet in a side panel.

## Stop condition for "shared understanding"

Not "all columns filled" — that can't catch a wrong-but-plausible value. It is:
**the trader confirms the read-back.** That's the real completion condition.
