# v1 Features

The authoritative list of what v1 does, written as "the trader can...". This is the source
of truth for scoping. Features are added/removed here *before* we organize code around them.

Status legend: **[in]** = in v1. **[out]** = explicitly deferred (and why / the seam that
makes it cheap later).

---

## In v1

1. **Sign up / log in** — email + OTP, session stays valid for a while (no re-login every
   open).

2. **Onboarding** — a sequence of small, skippable questions (what they sell, opening
   stock, who owes / who they owe). Yes, this is a *feature* — it's the foundation that
   makes every later reconciliation correct.

3. **Record a sale/event** — type (or snap) a brain-dump; the AI converts it to proposed
   rows.

4. **Confirm/correct the read-back** — verify proposed rows before they're committed.

5. **See the ledger** — the sheet of transactions (the source-of-truth window).

6. **Ask a question** — "how much rice left?", "who owes me?", "did I make money?".

7. **Reconcile** — the system flags stock-vs-money discrepancies; the trader resolves them.

8. **Undo/correct a mistake** — void a row, write a correction row (void-not-delete).

9. **Export** — download the `.xlsx`.

10. **Stay logged in / log out** — secure session management.

## Explicitly out of v1

| feature | why deferred | seam that makes it cheap later |
|---------|--------------|--------------------------------|
| Voice notes | hard ML (noisy pidgin); not the smallest loop | `meta.input_source = "voice"` |
| OCR / ledger photos | separate hard problem; validate the loop first | `input_source = "photo"` + a specialized OCR model |
| Low-stock alerts / thresholds | cognitive load; optional config | `products.reorder_threshold` (already have the column) |
| Weekly/periodic analytics reports | just a new `/ask` query | computed from same ledger rows |
| Multi-shop (locations) | needs a second shop to matter | `locations` table + `location_id` column already exist |
| Notifications (push/email reminders) | not the core loop | `notify` module already exists |
| Multi-user / apprentice logins | apprentices stay on paper in v1 | `sold_by` column already captures this |
| Payments as a first-class UI flow | credit is captured via `type`/`is_credit` | `payments` table already exists |
| Word export / PDF reports | not asked for | export module is xlsx-first |

*(This "out" list is what keeps v1 minimal. Each entry notes the seam we built so adding it
later is an addition, not a redesign.)*

---

## Testing stance (decided)

**End-to-end tests are primary; unit tests are not where we spend effort.**

Reasoning: the risky part of this product is the *flow* — messy input → converted rows →
validation → reconciliation → correct ledger. That's a cross-module behavior, best caught
by walking the whole path, not by unit-testing each tiny function in isolation. An LLM can
generate plenty of unit tests, but isolated unit tests will pass while the integrated flow
is still broken (e.g. a number parsed correctly by one function but misplaced by the next).

Therefore:
- Build **end-to-end tests** that run the real recording loop (input → rows → committed).
- Write **unit tests only where a function is pure and error-prone without one** — e.g. the
  `amount = qty × unit_price` check, the `reconcile` arithmetic, the pidgin number parser.
  These are the deterministic money-math pieces worth pinning down.
- The LLM boundary (parse → JSON) is tested by *example sets* (real pidgin dumps with known
  expected JSON), not by hand-written unit tests of the model call itself.

*Push back if you think unit tests should carry more weight — this is a deliberate choice
favoring the integrated path, because that's where this product actually breaks.*
