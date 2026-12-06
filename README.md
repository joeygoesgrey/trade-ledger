# Trade Ledger

An AI co-pilot for Nigerian market traders' bookkeeping and inventory.

**The one-line pitch:** a chat-first ledger. The trader talks (or snaps a photo of their
paper ledger), the AI converts it to structured data, our code does the math and flags
discrepancies, and the trader can always see and verify their own book — which renders as
a single readable sheet. Nothing is hidden behind a fancy UI.

---

## Who this is for

The user is a **shop owner** (non-technical, mobile-bound, often with apprentices — "boy
boy" — selling goods). The apprentices write in **paper ledgers**. The owner collects
those ledgers and needs to answer questions like:

- "Apprentice says he sold 32 units, but I only received money for 30. Where are the other 2?"
- "How many units do I actually have left right now?"
- "Who owes me money, how much, and did they pay?"

The real job is **accountability and reconciliation**, not just record-keeping.

---

## Core principles (non-negotiable)

1. **Ask, don't guess.** When anything is ambiguous — especially numbers, products, people,
   or dates — we ask. We never silently fill in a number or date.

2. **One book, one sheet.** The database has several normalized tables, but the trader's
   mental model is a single ledger page. The AI/projection work happens behind the scenes;
   the trader sees one sheet with a few "lenses" (full ledger, who owes me, stock, money).

3. **Rigid schema, flexible input.** The ledger columns are fixed for every goods business.
   The *language* the trader uses (pidgin, English, messy, abbreviated) is free-form. The
   AI's entire job is to map chaos onto a known, rigid target. We do **not** let the AI
   invent per-customer columns or design schemas.

4. **The agent is a conscience for the ledger, not a supervisor of humans.** It surfaces
   what the records imply and flags contradictions. It never issues verdicts about people
   or resolves money disputes on its own — the human settles them.

5. **Every number is clickable and jumps to its source row.** "Stock should be 37 but
   money says 32" — the `37` and `32` are links to the rows. This is the trust backbone.

6. **Plain pidgin/English, zero jargon.** No "reconciliation discrepancy detected." The AI
   talks the way the trader talks, in whatever language they used.

7. **"For which day?" is mandatory.** A trader records at 11pm about *today*, or dumps
   three days at once. We ask which day, and never silently backfill dates.

8. **The AI never does math, never touches the schema, never queries the database.**
   It converts input to JSON; our deterministic code does everything else.

---

## The AI boundary (the most important architectural decision)

Two jobs, two different pieces:

**Job 1 — CONVERT (the LLM).** Turn messy human input (typed dump, or later a photo) into
**one clean, structured JSON** — the proposed rows. It asks clarifying questions *only*
while the input is ambiguous. It does **not** compute totals, does **not** flag
discrepancies, does **not** touch the database, does **not** query analytics.

**Job 2 — VALIDATE & RECONCILE (our deterministic TypeScript).** Once the LLM returns
JSON, our code takes over: validates the rows against the schema and constraints, computes
all arithmetic, detects discrepancies (stock vs money etc.), and commits. All math is
plain addition/subtraction — always correct, always free, never hallucinated.

This split is what makes the product **cheap** (the LLM is called once per dump for a
small parse, not in a loop "implementing" anything) and **trustworthy** (the math is
deterministic code, not an LLM).

### The JSON contract is versioned

The LLM outputs a **fixed, versioned JSON schema**. The prompt is pinned to a schema
version. When the schema changes, we bump the version, migrate old data, and update the
prompt atomically. Old prompts keep working because they emit old-version JSON, which our
code migrates. Nothing silently breaks.

**Schema evolution rule: bias hard toward additive changes** (add a column, add a table) —
these are backward compatible. Avoid renaming/retyping columns. Additive-first avoids most
migration pain.

### Statelessness

The AI is **stateless across sessions** (forgets yesterday's dump, last week's sales, the
entire ledger), and **stateful only within one `/record` session** (holds the current dump
+ clarifying Q&A until the JSON is unambiguous). The session closes the moment the JSON is
valid, and its context is discarded. This keeps context tiny and bounded — the antidote to
context bloat and hallucination.

### Analytics: narrate, don't query

Analytics are computed by **our code** (deterministic SQL over the ledger). The result is
handed to the LLM with a simple instruction: relay it in plain pidgin. The AI never queries
for data; it narrates pre-computed answers. **No MCP** — the AI doesn't need tools.

---

## The recording loop

1. **Dump** — trader types a brain-dump or snaps a ledger photo.
2. **Attribute** — "Whose ledger? Which day?" (asked once, up front).
3. **Convert** — LLM → proposed rows in versioned JSON. Not committed.
4. **Read back** — proposed rows are shown; trader confirms before anything is written.
5. **Resolve** — anything ambiguous is asked; trader answers.
6. **Validate** — our code checks rows against schema/constraints.
7. **Reconcile** — our code cross-checks against stock and cash.
8. **Flag** — discrepancies are surfaced with clickable links to the exact cells.
9. **Settle** — the human resolves; nothing is silently fixed.

**The recording unit is a "brain dump" batch:** one `date`, one `sold_by`, many or few
sales. Sometimes "this one customer took X"; sometimes "today: 3 rice, 2 beans, Aisha took
1 on credit." Both are the same thing — a batch. Forcing per-customer forms creates errors
at record time; the batch is the trust boundary.

**When code detects a discrepancy**, it does **not** silently fix anything: it computes the
exact mismatch, suspends the commit (rows become "pending, flagged"), asks the trader in
plain pidgin with clickable numbers, and commits only on the trader's answer. The AI's role
in reconciliation is **zero** — the human always resolves.

---

## Credit is double-entry, not a boolean

Owing goes **both ways**: a customer owes you (bought on credit), *and* you owe a customer
(they overpaid / you didn't give change). So we model a **running balance per party**, not
a one-directional flag.

- **`parties`** — every person we do business with (customer or supplier; for now, all
  customers).
- **`payments`** — a payment is its own row (type "money received" / "money paid").
- **Balance** = sum of sales − sum of payments, computed, never stored as a frozen value.

Example: fridge sold at ₦150,000, customer paid ₦149,000 → balance owed ₦10,000
(`partial`). We don't mutate "owes 10k" to "owes 0"; we add a "+₦10,000 payment" row and
the sum becomes 0. `credit_status` is **derived**, not stored.

---

## Schema (v1)

> **Full ER diagram + integrity/normalization notes: [docs/data-model.md](docs/data-model.md)**
> (rendered diagram: [docs/images/er-diagram.svg](docs/images/er-diagram.svg))

The database is normalized. The trader never sees these tables — she sees **one sheet**
(projected from them) plus a few lenses. The AI has **no schema-creation power**; this is
hand-designed once, with integrity enforced by constraints the AI cannot violate.

| table            | purpose                                                        |
|------------------|----------------------------------------------------------------|
| `parties`        | customers/suppliers (name, phone)                              |
| `products`       | normalized product names ("Rice 50kg"), current price default  |
| `locations`      | stores/branches (**only when >1 shop; skip for a single shop**)|
| `ledger_entries` | the transactions (the main sheet rows)                         |
| `payments`       | money received / paid, linked to a party (settles credit)      |

`ledger_entries` columns (the "one sheet"):

| column        | type      | notes                                              |
|---------------|-----------|----------------------------------------------------|
| `id`          | uuid      |                                                    |
| `date`        | date      | which day it happened (NOT when recorded)          |
| `product`     | fk → products | normalized name                               |
| `qty`         | numeric   | `CHECK (qty > 0)`                                  |
| `unit_price`  | numeric   | frozen on the row at record time                    |
| `amount`      | numeric   | `qty × unit_price` (computed and stored)           |
| `sold_by`     | text      | which apprentice / owner                            |
| `type`        | enum      | `sale` \| `expense` \| `payment` \| `damage`       |
| `party_id`    | fk → parties | customer (nullable; relevant for credit)         |
| `location_id` | fk → locations | (only when multi-shop exists)                  |
| `is_credit`   | boolean   | does this sale create a debt?                       |
| `credit_status`| enum     | `unpaid` \| `partial` \| `paid` — **derived, not stored** |
| `status`      | enum      | `active` \| `void` (the only mutable field)        |
| `meta`        | jsonb/text| annotations (see below)                            |

`meta` (JSONB) is the **exhaust vent, not the structure**. It holds free-form annotations
that are never queried or aggregated: `input_source` (`text`|`photo`|`voice`),
`raw_text`, `confidence`, `note`. Anything you ever want to query/sum must be a real
column.

### Price is frozen per record

A product's price changes over time. The price is **stamped onto the sale row at record
time and never changed**. There is no global "current price" that silently rewrites old
rows. A "last known price" is only a *default prompt* for new entries ("rice don change to
₦15,400 now — you wan use am?"), never applied retroactively. If a price is missing, the
AI **asks** — it never looks up and fills in.

---

## How 4 tables become 1 sheet

Every transaction — sale, payment, expense — is a row in **one sheet**. The normalized
tables become *columns* (via human-readable names), not separate grids:

| Date | Product | Qty | Price | Amount | Sold by | Party | Credit | Status |
|------|---------|-----|-------|--------|---------|-------|--------|--------|
| Thu 1 Dec | Rice (50kg) | 3 | 4,500 | 13,500 | Sule | — | — | — |
| Thu 1 Dec | Fridge | 1 | 150,000 | 150,000 | You | Mrs. Obi | ✓ | Partial (owes 10k) |
| Thu 1 Dec | Money received | — | — | 149,000 | You | Mrs. Obi | payment | — |

- **`products`** → the Product column (picked from a fixed list, not typed freely).
- **`parties`** → the Party column.
- **`locations`** → a column *only* when there's more than one shop; otherwise hidden.
- **`payments`** → their own rows (visually distinct, e.g. green "received", indented
  under the sale they settle). This is the double-entry audit trail — slightly noisier,
  but correct and traceable.

The **other screens are lenses over the same rows, not new tables:**

- **"Who owes me"** = same rows, filtered `is_credit = true`, grouped by party, running
  balance. Tap a balance → jump to its source rows.
- **Analytics** = aggregates of the same rows (daily/weekly totals, stock left, cash
  expected vs actual).
- **Stock/products** = "opening stock − sold + purchased" computed from rows.

One book, several lenses, all tracing back to the same rows.

---

## Screens & layout

**Three screens:** Chat (primary), Ledger (the sheet), Analytics (on-demand).

**Mobile-first** (the trader's real device is a phone):
- **Chat is primary.** The trader talks and answers.
- The **sheet is one tap away**, rendered as narrow cards/list, not a 6-column grid.
  Tap a row for full detail.
- **Analytics is on-demand, full-screen**, with a floating chat for follow-ups.

**Desktop/tablet** (the power-user "read the full book" surface):
- **Sheet on the left** (full grid), **chat on the right**. Rows appear live as committed.
- Every number in chat links to its cell.

The spreadsheet grid is a desktop affordance; on mobile the trader asks and checks a
number, not "reads a spreadsheet."

---

## Onboarding: opening balance only, no history

We do **not** migrate a year of paper records. The trader starts *today*. Onboarding asks
for the **opening snapshot**: current products, current stock of each, and cash on hand.
A few questions, one at a time. The past lives in their paper ledgers.

The product's promise: **"from today, you always know your stock and your money."** If the
opening stock is wrong, every reconciliation is wrong forever — so onboarding is a
carefully-designed foundation, not froth.

---

## Auth & flow

1. **Auth** — email → OTP → in. **Firebase Auth**, wrapped behind a thin `AuthService`
   interface (`verifyToken()`, `getUser()`), with our own `users` table holding a
   `firebase_uid`. All business data lives in **our** D1, never in Firestore.
2. **Onboarding** — opening snapshot (above).
3. **Interface** — chat-first mobile, sheet + chat on desktop.

Sessions: OTP establishes identity; a short-lived JWT covers the session; expiry triggers
re-verification. (We don't force a login on every app open — that friction kills daily
use.)

---

## Stack (v1)

- **Runtime:** Cloudflare Workers + Pages. **TypeScript/Next.js** for everything; no
  separate Python service (xlsx export is a trivial TS library call, not "Excel
  manipulation" requiring pandas).
- **Database:** **Cloudflare D1** (SQLite, SQL with real constraints, nearly free at our
  scale, migration support). Portability over scale: it's just SQLite under the hood, so
  leaving Cloudflare later is an export, not a rewrite.
- **LLM:** a cheap model (e.g. DeepSeek) for CONVERT only. OCR, when added, is a separate,
  cheaper, specialized model — never a reasoning LLM reading a photo.
- **Auth:** Firebase Auth (thin adapter).
- **Email:** Brevo (or Firebase's built-in) for OTP.
- **Logging:** structured JSON on every turn/parse/commit (input, output, what got asked,
  what got committed) — the observability layer that lets us trace a bad row to its source.
  Built into the loop from line one, and mindful of Cloudflare's observability limits
  (log only what's critical, not everything).

### Vendor lock-in stance

Every SaaS will eventually change pricing. Mitigation: **couple on commodities (auth,
email) behind thin adapters, keep business data in a portable store, and keep the vendor-
specific surface small.** Firebase Auth is swappable via one interface; D1 is portable
SQLite. Never put ledger data in a vendor's proprietary DB.

---

## Undo / corrections: void, don't delete

- **Rows are never mutated once committed** (values frozen; code has no update path).
- A row's only post-commit change is `status: active → void` (struck through, like
  strikethrough in a document).
- **Corrections are a new row**, not an edit: void the wrong row, write the correct one
  with a `meta` note pointing back.
- **Voided rows persist** (they're the audit trail — "why is my total X?" is always
  answerable). They are excluded from totals.
- **Transient drafts** (abandoned input never committed) *can* be purged after N days.
  Committed rows, even voided, are not auto-deleted.

Display: voided rows render struck-through, never hidden. This "append-only, void-not-
delete" pattern is the industry standard for money records.

---

## Modules & seams (high cohesion, low coupling)

Five modules, each with one job and a fixed input→output shape. Nothing reaches across
seams. Swap any one without touching the rest.

| module     | responsibility                              | swaps when...              |
|------------|---------------------------------------------|----------------------------|
| `parse`    | convert input → versioned JSON (the LLM)    | change LLM vendor/price    |
| `validate` | check JSON against schema/constraints       | evolve rules               |
| `reconcile`| detect stock/cash discrepancies (code)      | add discrepancy logic      |
| `store`    | read/write D1 (the only DB-aware module)    | change DB / leave Cloudflare|
| `notify`   | send email (OTP, reminders)                 | change email vendor        |

Adaptability comes from **choosing seams where reality will surprise you**, not from
abstracting everything. Future additions (voice capture via `input_source`, second
location via `locations` table, weekly analytics as a new `/ask` query) slot in at these
seams without redesign.

---

## Chat interface: slash commands (minimal)

Two commands for v1:

- `/record` — start a brain-dump entry (typed text or photo).
- `/ask` — ask a question of the ledger (reconciliation/status lives here).

No `/analytics`, `/products`, etc., until a trader actually asks. Fewer commands = fewer
model turns = lower cost. Adding later is cheap; deleting a confusing command is expensive.

**Interaction rules:**

- **One question at a time.** Never a wall of questions.
- **Confirmation weight, not wait.** Low-stake writes (a normal sale) confirm fast with a
  single tap. High-stake actions (a discrepancy, "this money is missing", deleting a day)
  get a heavier confirmation that restates the consequence in plain language and requires
  an explicit "I've read it" action. No hard countdown timers — restate, don't just wait.
- **Pacing:** collapse long sessions into a single checkpoint; offer a break after a long
  stretch ("we don tire, I fit park this one continue tomorrow?").

---

## Risks (worst-case thinking)

1. **Pidgin + handwritten-ledger number parsing** — the hardest problem in the product.
   Test against real pidgin ledgers before anything else. This is risk #1.
2. **Unit economics** — solved by the "AI converts once, code does everything else"
   boundary. Never route photos/analytics/reconciliation through a reasoning loop.
3. **Trust / data lock-in** — the sheet is always visible/exportable; data is portable
   SQLite; auth is swappable.
4. **"She likes it" is a false signal** — the real test is whether she *stops* hand-ledgers
   and asks a *second* question (the discrepancy question) unprompted.
5. **Time-of-recording errors** — solved by the hard "which day?" rule and no backfilling.
6. **Access timing** — we can't meet the trader until we have a demo. So the demo's real
   job is to *capture the #1 unknown* (real pidgin ledgers) the moment we get the meeting.

---

## The first buildable slice

The smallest thing to put in front of one real trader:

1. Typed-pidgin brain-dump → proposed rows (no OCR yet — prove the loop first).
2. Read-back → resolve → commit to a visible sheet.
3. One question: the reconciliation/status question.
4. Clickable numbers jumping to source cells.

No OCR, no voice, no dashboards, no weekly analytics. Prove the loop earns daily use
before spending on anything else.

**The one metric that matters:** after a week, does she — unprompted — ask a *second*
question (the discrepancy question)? If yes, seed of a product. If she only records and
never interrogates, it's a fancier notebook with no moat.

---

## Status

Idea → architecture settled → now buildable. No code yet. This README is the living spec.
Update it as decisions are made.
