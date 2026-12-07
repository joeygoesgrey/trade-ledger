# Decisions Log (ADR)

A running record of every locked design decision, so the spec never depends on anyone's
memory. Each entry: **what we decided**, **why**, **where it lives**. Before adding
anything new, diff against this list.

Status legend: **[locked]** = settled, build to this. **[open]** = undecided, revisit.

---

## Product & positioning

1. **[locked] Chat-first ledger, not an app.** The trader talks/snaps, the AI structures,
   our code does the math. No menu-heavy app. *(README: Core principles.)*

2. **[locked] The user is the shop owner, not the apprentices.** Apprentices stay on paper
   ledgers; the owner snapshots them in. *(README: "Who this is for.")*

3. **[locked] Spreadsheet is the source of truth window, but chat is primary.** The DB is
   invisible; the sheet is the trust anchor the trader reads. *(README: "One book, one
   sheet.")*

4. **[locked] Target: non-technical market traders selling physical goods.** Not services,
   not digital. *(README: "Who this is for.")*

## AI boundary

5. **[locked] The AI CONVERTS, never computes.** LLM turns messy input → versioned JSON.
   Our deterministic TypeScript does all math, validation, discrepancy detection, and DB
   writes. *(README: "The AI boundary.")*

6. **[locked] The AI never does arithmetic.** `qty × unit_price` is done by code, not the
   LLM. The AI outputs `{qty, price}`, code multiplies. *(README: "The AI boundary.")*

7. **[locked] The AI never queries analytics.** Analytics are computed by code (SQL over
   the ledger), handed to the LLM only to *narrate* in pidgin. **No MCP.** *(README:
   "Analytics: narrate, don't query.")*

8. **[locked] The AI has zero schema power.** It never designs/has write-to-schema access.
   It only maps input onto a hand-designed, fixed schema. *(README: "Rigid schema,
   flexible input.")*

9. **[locked] Stateless across sessions, stateful within one `/record`.** Context is
   discarded the moment the JSON is valid. Bounded context = no bloat/hallucination.
   *(README: "Statelessness.")*

10. **[locked] Versioned JSON contract.** Prompt + schema version move together atomically;
    old-version JSON is migrated, never silently broken. Additive schema changes preferred.
    *(README: "The JSON contract is versioned.")*

## Data model

11. **[locked] Ledger is the single source of truth; inventory/balances are DERIVED by
    summing rows.** No separate editable inventory table. `stock = opening + bought − sold −
    damaged`. *(docs/data-model.md)*

12. **[locked] Credit is double-entry, not a boolean.** A party can owe us *or* we can owe
    them. Modeled as `parties` + `payments`; `credit_status` is *computed*
    (`sum(sales) − sum(payments)`), never stored. *(docs/data-model.md: payments table.)*

13. **[locked] Opening balances are ordinary rows (`type = opening_*`), not separate
    tables.** Day-1 snapshot = opening_stock + opening_receivable + opening_payable, folded
    into the same ledger so all future math builds on them. *(docs/data-model.md: type
    enum.)*

14. **[locked] NO history migration.** We start *today*. The past collapses into opening
    balances. No backfilling months of paper. *(README: "Onboarding.")*

15. **[locked] NO "cash on hand" opening question.** Cash-on-hand is too vague/fragile to
    be useful. We track cash *transactions* and reconcile recorded-sales vs received-money
    instead. *(Decided: dropped after challenge.)*

16. **[locked] `unit` is user-defined free text, no conversion logic.** We never store
    "bag = 20 sachets". "Bag" and "sachet" are two products. Quantity = count of the
    trader's own unit. *(docs/data-model.md: products.)*

17. **[locked] Brands & variations = part of the product name, not separate tables.** No
    `brands` table, no WooCommerce-style `variants` hierarchy. *(docs/data-model.md:
    products.)*

18. **[locked] `locations` is a user-named, flexible table (called "shops" in UI).** Flat
    in v1 (no region→shop hierarchy). Column on `ledger_entries`, not a free-text tag.
    *(docs/data-model.md: locations.)*

19. **[locked] Thresholds are optional, per-product, user-set, default `0` (= "out of
    stock").** Not a v1 feature; when added, it's a code check, not AI. *(docs/data-model:
    products.reorder_threshold.)*

20. **[locked] Price frozen per record.** `ledger_entries.unit_price` is stamped at record
    time and never changed. `products.default_price` is a prompt-only hint, never applied
    retroactively. *(docs/data-model.md: price-change rule.)*

21. **[locked] `created_at` + `updated_at` on every table; NO separate `voided_at` (yet).**
    Because void is the *only* post-commit mutation in v1, `updated_at` already captures
    the void timestamp. Add `voided_at` only if we later allow other post-void edits.
    *(Decided: redundancy avoided per our own rules.)*

22. **[locked] Foreign keys on `product_id`, `party_id`, `location_id`.** Referential
    integrity enforced; you can't record against a nonexistent product/party/location.
    *(docs/data-model.md.)*

23. **[locked] Domain integrity via CHECK constraints.** `qty >= 0`, `unit_price >= 0`,
    `amount = qty × unit_price`, `reorder_threshold >= 0`, `status ∈ {active,void}`,
    `type` as enum. The DB rejects nonsense even if the AI/code errs. *(docs/data-model.md.)*

## Onboarding & flow

24. **[locked] Onboarding = a sequence of small, concrete, skippable questions — not a
    form.** *(README: "Onboarding.")*

25. **[locked] "Reason for using" comes FIRST, with specific relatable options** (track
    stock / who owes me / profit / apprentices), and it tails what we ask next. Open-ended
    prompts produce garbage. *(Decided: user suggestion.)*

26. **[locked] "Who owes you / who you owe" is asked LAST and is optional.** It's a
    hard sit-down-and-count question; defer it, don't block access on it. *(Decided.)*

27. **[locked] "For which day?" is mandatory; never backfill dates silently.** `entry_date`
    (event) ≠ `created_at` (recorded). *(README: core principle #7.)*

## Undo / corrections

28. **[locked] Void, don't delete.** Rows are never mutated/removed after commit. The only
    change is `status: active → void`. Corrections are new rows pointing back. Voided rows
    persist (audit trail) and are struck-through, excluded from totals. *(README:
    "Undo.")*

29. **[locked] Transient drafts (never committed) may be purged; committed rows (even
    voided) are not auto-deleted.** *(README: "Undo.")*

## Architecture / seams

30. **[locked] Five modules with hard seams: `parse`, `validate`, `reconcile`, `store`,
    `notify`.** Each one job, fixed I/O shape, swappable. *(README: "Modules & seams.")*

31. **[locked] Stack: Cloudflare Workers/Pages, D1 (SQLite), TypeScript/Next.js, Firebase
    Auth (thin adapter), cheap LLM for CONVERT only.** No Python, no WordPress, no MCP.
    *(README: "Stack.")*

32. **[locked] Firebase handles auth email; Brevo dropped (redundant).** *(Decided.)*

33. **[locked] Business data NEVER in a vendor's proprietary DB (Firestore etc.).** Own the
    ledger data; keep it portable. *(README: "Vendor lock-in stance.")*

34. **[locked] Mobile-first (chat primary), desktop = full sheet. Three screens: chat,
    ledger, analytics (on-demand).** *(README: "Screens & layout.")*

35. **[locked] Two slash commands only: `/record`, `/ask`.** *(README: "Chat interface.")*

## Pricing / go-to-market

36. **[locked] Recurring subscription (ledger is a daily habit), but DO NOT charge the
    first pilot user.** She's the co-designer + source of real ledger data. Price later
    from evidence. *(README: Risks / first slice.)*

37. **[locked] Export (.xlsx) always available, but never framed as the "exit door."
    Portability is a trust feature, not a farewell message.** *(Decided.)*

## Risks (accepted, tracked)

38. **[locked] Risk #1 = pidgin + handwritten-ledger number parsing.** Unproven; must test
    against real ledgers first. *(README: Risks.)*

39. **[locked] Cost risk is solved by AI-boundary (convert once, code does rest), not by
    over-optimizing the LLM bill.** *(README: "Unit economics.")*

40. **[open] Repo name (`trade-ledger`) is a placeholder.** Rename before launch.

41. **[locked] Two languages; default `pge`, switchable to `en`.** See `docs/i18n.md`.

42. **[locked] i18n files organized per PAGE, not per feature.** "Feature" is too vague to
    agree on; a page is concrete. *(docs/i18n.md.)*

43. **[locked] Three kinds of text, three homes:** fixed UI → i18n files; generated
    conversation → LLM (language flag in prompt); data → DB. Never mix them, never
    hard-code a user-facing string. *(docs/i18n.md.)*

44. **[locked] Testing: E2E primary, unit tests only for deterministic money-math.**
    *(docs/features.md.)*

45. **[locked] Firebase handles all email (auth OTP). Brevo is dropped — redundant.**

46. **[locked] Logging uses the 5 W's (who/what/when/where/why) as the shape of EVERY log
    entry — not just reconciliation.** Stream everything live; **persist only
    error/notable entries** (failures, anomalies, discrepancies, voids). Routine
    informational logs stay in the stream and are not persisted. Retention bounds the
    persisted log (roll off old entries) — respects Cloudflare's observability limits.

47. **[locked] Correlation ID = per request, generated at the edge, carried through every
    module + every log line + the response, crossing the LLM boundary.** One request → one
    ID → traceable end-to-end. Not "per user" (a user makes many requests). This is the
    joining key that makes the 5-W log lines reconstructable into a single trace.

48. **[locked] A `users` table EXISTS — Firebase auth does NOT replace it.** Firebase
    proves identity; our `users` table holds profile/state (language, onboarded) and links
    via `firebase_uid`. Business data never lives in Firebase. *(docs/data-model.md.)*

49. **[locked] OCR (deferred) uses grayscale + adaptive threshold + deskew — NOT naive
    black-and-white binarization** (which destroys faint handwriting). The engine is a
    **vision model**, not classic Tesseract (which is poor on handwriting). The original
    photo is always stored. *(docs/ocr-and-cost.md.)*

50. **[locked] Raw OCR text + confidence stored in `meta`; low-confidence/failed parses
    persisted as notable logs** (decision #46 applied). *(docs/ocr-and-cost.md.)*

51. **[locked] Track AI cost internally per user per month (tokens + OCR cost) in a derived
    `usage` table; NEVER show a credits/token meter to the trader.** Flat subscription,
    invisible internal usage. A soft internal threshold alerts the operator and may gently
    throttle — never a scary "out of credits" wall. *(docs/ocr-and-cost.md.)*

52. **[revised by #58] DeepSeek off-peak discount only applies to background/batch jobs...**
    *(Superseded: peak windows are narrow — 01:00–04:00 & 06:00–10:00 UTC Mon–Fri — so most
    interactive use, including evenings, is already off-peak. See #58.)*

53. **[locked] Build core loop before auth, but include `user_id` + a stub user + per-request
    correlation ID from day one** so auth drops in later with no schema migration.
    *(docs/ocr-and-cost.md.)*

54. **[locked] Images never go in D1. BUT no storage bucket is required in v1** — the typed
    loop has no images, and (later) images can be sent straight to the vision model and
    discarded. Add R2 only when *retention/audit* is wanted (30–90 day lifecycle).
    *(Revised: docs/ocr-and-cost.md.)*

55. **[locked] Photo batches are transcribed ONE image per vision-model call** (child
    correlation ID each), producing text that feeds the same parse→validate→reconcile→commit
    loop. Max images/size are config, not hard-coded. *(docs/ocr-and-cost.md.)*

56. **[locked] “OCR vs vision model” is not an either/or** — OCR is a task a vision model
    performs. The open question is *which* model handles handwritten pidgin ledgers (Risk
    #1), to be tested, not assumed.

57. **[locked] Transcription is two steps: TRANSCRIBE (image → raw text) then PARSE (text →
    rows + ambiguity list).** Questions come from the model (unreadable text) **merged with**
    code checks (structural gaps). Answers feed back, parse re-runs. Bounded round-trip, not
    endless chat. *(docs/ocr-and-cost.md.)*

58. **[locked] DeepSeek facts (verified): off-peak = half of peak; peak = 01:00–04:00 and
    06:00–10:00 UTC Mon–Fri only, all else off-peak (incl. weekends); vision on
    `deepseek-flash` only; OCR API ~$0.225/1k pages.** Flat subscription is comfortable.
    Price table in one config file. *(docs/ocr-and-cost.md.)*

59. **[locked] Questions come from three merged sources: missing fields, model-declared
    uncertainty, and CODE-detected implausibility.** Missing-fields alone cannot catch a
    confidently-wrong figure. *(docs/read-back.md.)*

60. **[locked] Read-back on EVERY commit, never skipped.** Human confirmation is the only
    backstop against plausible-but-wrong numbers. "Shared understanding" = trader confirms
    the read-back, not "columns filled". *(docs/read-back.md.)*

61. **[locked] Before commit = draft (free edits); after commit = void + correction row.**
    *(docs/read-back.md.)*

---

*This log is the authoritative list. If a decision isn't here, it's not decided. Update it
in the same commit as the change it records.*

62. **[locked] v1 has NO `import_batches` table and NO server side draft.** The unconfirmed
    draft lives in browser storage. Losing it on cleared data, a private tab, or another
    device is accepted for v1. Batch table and server drafts move to v2.

63. **[locked] Duplicate send in v1 is handled by disabling the correct button after one tap,
    plus void as recovery.** The server stores no send key, so a network retry can write
    twice; the trader voids the extra row, which the void flow already supports. Revisit if
    it actually bites.

64. **[locked] A small `commits` table stops double writes.** Columns: the commit key as
    primary key, user, created time. The key and the ledger rows are written in ONE
    transaction, so both land or neither does. A repeat send is refused by the primary key;
    we catch that named error and answer "already saved". Rejected: a `commit_key` column on
    `ledger_entries`, because the ledger answers what happened in the shop, not which message
    was already handled. This is not the v2 `import_batches` table: no drafts, no status.

65. **[locked] Plan AI cost at 4.50 US dollars per trader per month.** This is a cost ceiling,
    not a price. Reason it is far above the tidy per token math: every follow up question
    re-sends the schema, product list and draft rows, so a session of five questions pays
    that context five times. No hard caps. Guard is a per user spend alert plus a per user
    kill switch. Revisit from real logs after two weeks with the first trader.

66. **[locked] The AI spend meter is a table named `ai_usage`, one row per AI call.** Columns:
    id, user_id, correlation_id, purpose (record|ask|transcribe|voice), model, input_tokens,
    output_tokens, pages, seconds, amount_micros, price_version, created_at.
    `amount_micros` means millionths of a dollar, because one OCR page costs 0.000225 dollars
    and cents would round it to zero. The app always shows dollars, never micro.
    Rejected along the way: a `metric` + `quantity` meter with a rate column, and a free text
    `units_billed` column. Both were worse: the first needed more rows and a recompute, the
    second was untyped. *(docs/data-model.md.)*

67. **[locked] Pricing shape: 100,000 Naira setup on day one, then 20,000 Naira on day 30
    and every 30 days after, month to month, 14 days notice.** No free first month: the setup
    fee already covers the build, and a free month would be a second discount. Setup split
    option of 50,000 on day one and 50,000 on day 30. Four short items per fee, never an
    hourly rate. Hosting and AI stay inside the monthly fee, with fair use stated. Her data
    exports to Excel at any time. The 100,000 is named an introductory price for this first
    pilot, with 30 days notice before any change. *(docs/offer.md, a draft she has not seen.)*
