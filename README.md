# Trade Ledger

An AI co-pilot for Nigerian market traders' bookkeeping and inventory.

**The one-line pitch:** a spreadsheet with a chat sidecar. The trader talks (or snaps a
photo of their paper ledger), the AI transcribes and writes clean rows into the sheet,
and asks before it guesses. The trader can always see and verify the sheet. Nothing is
hidden behind a fancy UI.

---

## Why this exists

Bumpa, Kippa, Zoho, OZÉ — there are many inventory/bookkeeping tools in Nigeria. Most are
*apps*: menus, forms, buttons. A non-technical trader doesn't want to learn an app. They
already know how to write a ledger. They already know how to talk.

This product does the opposite: it keeps the trader in their familiar world (talking,
snapping a photo of their paper book) and does the fiddly work for them. The interface is
a conversation; the ground truth is a spreadsheet they can read.

### The real customer and their real problem

The user is a **shop owner** who has **apprentices ("boy boy")** selling goods for them.
The apprentices write in paper ledgers (they won't use software). The owner collects those
ledgers and needs to answer questions like:

- "Apprentice says he sold 32 units, but I only received money for 30. Where are the other 2?"
- "How many units do I actually have left right now?"
- "Who owes me credit money, and did they pay?"

The tool's real job is **accountability and reconciliation**, not just record-keeping.

---

## Core principles (non-negotiable)

1. **Ask, don't guess.** When the AI is unsure — especially about numbers, products, people,
   or dates — it asks. It never silently fills in a number or date.

2. **The spreadsheet is the source of truth, not an export.** The trader's mental model is
   "there's a sheet I can read, and I talk to it." The database behind it is an
   implementation detail. Export (`.xlsx`) is a trivial button, not the product.

3. **Rigid schema, flexible input.** The ledger columns are fixed for every goods business.
   The *language* the trader uses (pidgin, English, messy, abbreviated) is free-form. The
   AI's whole job is to map chaos onto a known, rigid target. Do **not** let the AI invent
   per-customer columns.

4. **The agent is a conscience for the ledger, not a supervisor of humans.** It surfaces
   what the records imply and flags where they contradict. It never issues verdicts about
   people or resolves money disputes on its own — the human settles them.

5. **Every number the AI cites is clickable and jumps to its source cell.** When the chat
   says "your stock should be 37 but money says 32," the `37` and the `32` are links to the
   rows. This is the trust backbone that separates this from a generic chatbot.

6. **Plain pidgin/English responses.** No jargon. No "reconciliation discrepancy detected."
   The AI talks the way the trader talks.

7. **"For which day?" is mandatory.** A trader records at 11pm about the day *today* — or
   dumps three days at once. The AI asks which day and never silently backfills dates.
   Dates are the axis every analytics question spins around.

---

## The recording loop

Every sale, expense, and credit goes through the same shape:

```
1. Dump        — owner types a brain-dump or snaps a ledger photo.
2. Attribute   — "Whose ledger? Which day?" (asked once, up front).
3. Parse       — OCR / text → proposed rows. NOT committed yet.
4. Read back   — AI proposes a list and asks "is this right before I write it?"
5. Resolve     — AI asks about anything ambiguous; owner answers.
6. Commit      — rows are written to the sheet, live, owner watches.
7. Reconcile   — AI cross-checks new rows against stock counts and cash received.
8. Flag        — discrepancies surfaced with clickable links to the exact cells.
9. Settle      — owner confirms or corrects. Nothing is silently fixed.
```

The **recording unit is a "brain dump" batch**, not a per-sale form:

- One batch = one `date`, one `sold_by` (apprentice or owner), many or few sales.
- Sometimes it's "this one customer took X"; sometimes it's "today: 3 rice, 2 beans,
  Aisha took 1 on credit." Both are the same thing — a batch.
- Forcing per-customer forms creates errors at record time (the trader mis-remembers or
  invents boundaries that didn't exist). The batch is the trust boundary.

The **read-back** (step 4) is where "check and balancing" actually happens. It's the
moment "ask, don't guess" becomes visible and earns trust.

---

## Schema (v1)

Fixed columns — these are mandatory and never change per customer:

| column        | type      | notes                                              |
|---------------|-----------|----------------------------------------------------|
| `id`          | uuid      |                                                    |
| `date`        | date      | which day it happened (NOT when it was recorded)   |
| `product`     | text      | normalized product name                            |
| `qty`         | numeric   |                                                    |
| `unit_price`  | numeric   |                                                    |
| `amount`      | numeric   | `qty × unit_price` (computed but stored)           |
| `sold_by`     | text      | which apprentice / owner — **exists from day one** |
| `type`        | enum      | `sale` \| `expense` \| `damage` \| `credit`        |
| `customer`    | text      | only relevant for credit sales; nullable           |
| `credit_status`| enum     | `paid` \| `unpaid` \| `partial`; nullable          |
| `meta`        | jsonb/text| annotations (see below)                            |

`meta` (JSONB) is the **exhaust vent, not the structure**. It holds metadata that will
*never* be queried or aggregated:

- `input_source`: `text` \| `photo` \| `voice` (voice reserved for future — the seam exists now)
- `raw_text`: the original pidgin/English dump
- `confidence`: how sure the parser was
- `note`: free-text ("customer angry, gave discount", "Sunday market")

**Rule of thumb:** anything you ever want to query or sum (who sold it, how much, what
product) must be a real column. The JSON is for annotation only.

**Onboarding: no history migration.** Start the system *today* with the trader's current
stock count and current cash as an opening balance. Past paper ledgers stay on paper. The
product's value is "from today, you know your stock and money." Backfilling months of
history = weeks of free transcription + AI errors on old data the trader can't verify +
destroyed trust in the *new* data. One `opening_balance` / `starting_stock` entry on
onboarding handles this.

---

## The v1 analysis (the whole product)

One question, and it's the entire point of v1:

> **"Given what I've sold and the money received, what should my stock and cash be,
> and where does it not match?"**

Everything else — profit, "who owes me", "how many units left", weekly analysis — is
eventually a *query* run against the same rows. Build the recording loop rock-solid first;
every future feature is just a new question the co-pilot can answer from the same data.

---

## Chat interface: slash commands (minimal)

The co-pilot is chat-first. For v1, ship exactly **two** slash commands:

- `/record` — start a brain-dump entry (typed text or photo).
- `/ask` — ask a question of the ledger (the reconciliation/status question lives here).

Do **not** ship `/analytics`, `/products`, etc., before knowing the trader actually asks
those questions. Adding a command later is cheap; deleting a confusing one is expensive.
Fewer slash commands also = fewer model turns = lower cost.

---

## What is NOT in v1 (and the seam that makes it painless later)

| deferred feature      | seam already reserved                              |
|-----------------------|----------------------------------------------------|
| Voice notes           | `meta.input_source = "voice"`                      |
| Apprentice capture    | `sold_by` column exists from day one               |
| Credit dashboard      | `credit_status` column exists                      |
| Weekly analytics      | just a new `/ask` query against existing rows      |
| Per-business fields   | `meta` JSONB — but **do not** add custom columns   |
| Notifications         | none needed; add later as a scheduled `/ask`       |

---

## Risks (worst-case thinking)

These are the things most likely to kill the product. Ranked:

1. **Pidgin + handwritten-ledger number parsing.** This is the hardest problem in the
   product. Pidgin has its own number grammar ("two jẹrrycan", "na credit", "don pay half").
   OCR of biro-on-paper ledgers in mixed languages with drifting columns is genuinely hard.
   **Must be tested against real pidgin ledgers before anything else.** This is v1's #1
   risk, above everything.

2. **Unit economics / cost.** Do **not** route photos through an expensive reasoning agent.
   OCR is a separate, cheaper, specialized model. The LLM's only job is parse→map→read-back,
   which is small (DeepSeek or a small local model). Doing anything else = the "it don't
   become cheap" fear becomes "we go broke."

3. **Trust / data lock-in.** If the ledger is stuck in our infra and we go down (see:
   Bumpa in maintenance mode), a trader loses access to their livelihood's records.
   Mitigation: the sheet is always visible, exportable, and the database is a boring
   portable file (SQLite).

4. **"She likes it" is a false signal.** The real test is whether she *stops* doing her
   ledger by hand and asks a *second* question unprompted — specifically the discrepancy
   question. Docile satisfaction is a trap.

5. **Time-of-recording errors.** Solved by the hard "which day?" rule and never backfilling.

---

## Infrastructure (v1)

- **Database: SQLite, one file.** For a single trader (or hundreds of traders), SQLite is
  more than enough, zero ops overhead, and the fixed schema maps cleanly onto real tables.
  NoSQL's flexibility is exactly the swamp to avoid. Move to Postgres only if/when
  multi-user write concurrency actually bites.
- **The JSONB `meta` is a `TEXT` column holding JSON** — flexible annotation without a
  NoSQL database.
- **Cloudflare for serving the app/edge** is fine; do not marry the data to it.
- **Principle: portability over scale.** The trader must always be able to get their data
  out. SQLite file + `.xlsx` export = the trader owns their data. Design for that, not
  "web-scale."

---

## Languages

- **Nigerian Pidgin + English are v1 first-class languages.** Not an afterthought. Pidgin
  is its own thing, not "sloppy English" — treat it as sloppy and the numbers get mangled,
  and in a money product that's catastrophic.
- The clarification flow must **converse in pidgin too**. If the AI asks questions in stiff
  English, the trader gives up and returns to paper.
- Formula: **pidgin input → rigid columns → cheap model.**

---

## The agent's authority boundary

> "Boy-boy answers to you, you answer to the agent, the agent answers to the ledger."

The *right* version: the agent's only authority is over the **record**, never people or
judgment. It says "the records imply X, and here's where they contradict Y" — then the
human decides. The moment the agent "manages the boys" or issues money verdicts, three
things happen: the trader distrusts it, we're liable for AI mistakes about people and
money, and support costs explode.

The agent is a **conscience for the ledger, not a supervisor of humans.**

---

## The first buildable slice

The smallest thing to put in front of one real trader (the woman who sparked this):

1. Typed-pidgin brain-dump → proposed rows (no OCR yet — prove the loop first).
2. Read-back: "is this right?" → resolve → write rows to a visible sheet.
3. One question: the reconciliation/status question.
4. Clickable numbers that jump to source cells.

That's it. No OCR, no voice, no dashboards, no weekly analytics. Prove the loop is
something she'd actually use before spending on OCR, voice, or anything else.

**The one metric that matters:** after a week, does she — unprompted — ask a *second*
question (the discrepancy question)? If yes, seed of a product. If she only records and
never interrogates, it's a fancier notebook and there's no moat.

---

## Design / UX rules

- **One question at a time.** Never a wall of questions. A non-technical user facing five
  questions at once either guesses or gives up. The AI asks one, waits, then asks the next.
- **Pacing and checkpoints.** After a long dump/session, collapse into a single checkpoint
  — "today I've got 14 sales, want me write all of them?" — instead of 14 separate
  confirmations. After a long stretch, the AI offers a break: "we don tire. I fit park this
  one and continue tomorrow?"
- **The JSON is internal only.** The AI's parse output is structured JSON for *us* (logs,
  traces, parsing). The trader must never see it. JSON in, plain pidgin out.
- **Responses mirror the trader's language.** If they type pidgin, the AI replies in
  pidgin. If English, English. Never stiff formal English to a pidgin speaker.

## Interface sketch (v1)

Two panels, one screen. The **spreadsheet is the left panel** (always visible, always the
source of truth). The **chat co-pilot is the right panel** (the hands, not the brain).
The trader is *looking at the sheet* the whole time; the chat just mutates it.

```
┌─────────────────────────────────────┬──────────────────────────────────┐
│  LEDGER            [today ▾] [export]│  You                              │
│                                      │                                  │
│  Date     Product  Qty  Price  Amt   │  ▸ /record                        │
│  ───────  ───────  ───  ─────  ───── │  3 rice, 2 beans, Aisha don      │
│  11-30    rice      3   4500   13500 │  collect 1 bag on credit          │
│  11-30    beans     2   3000    6000 │                                  │
│  11-30    rice      1   4500    4500 │  AI: make I confirm for 11-30?   │
│                        (credit)      │      • 3 rice = ₦13,500          │
│  11-29    sugar     5    800    4000 │      • 2 beans = ₦6,000          │
│  ───────  ───────  ───  ─────  ───── │      • 1 rice (credit, Aisha)    │
│  [ row the AI is working on         ] │          = ₦4,500 — she never     │
│    highlighted live                  │          pay yet?                 │
│                                      │                                  │
│  Stock check (clickable ↷):          │  [Yes, correct ✓]  [No, fix ✗]   │
│   rice: 37 left · cash should be     │                                  │
│   ₦46,000 · but ledger shows ₦43,000 │  ▸ /ask                           │
│   ⚠ 32 vs 30 — which one correct?    │  "how many rice I get left, and  │
└─────────────────────────────────────┴──────────────────────────────────┘
```

**Why this shape:** the `37`, `₦46,000`, and `₦43,000` are all clickable and jump to the
exact cells they came from. The trader watches rows appear as they confirm, so they never
feel like the AI is doing secret math. The stock-check line at the bottom of the sheet is
the *entire v1 analysis* — one line, not a dashboard.

**Mobile (the trader's real device) collapses to:** chat on top, since the trader will
mostly *talk* and glance at the sheet; the sheet is one tap away, full-screen, and every
number in chat still links to its cell. On a phone, a trader will never "read a
spreadsheet" — they'll ask. So chat-first on mobile, but the sheet must always be one tap
away and never hidden.

## Stack (v1)

- **Cloudflare Workers** for the app/API edge.
- **SQLite** (D1-compatible) for data; `meta` JSON as a TEXT column.
- **DeepSeek (or a small cheap model)** for parse→map→read-back. **OCR is a separate,
  cheaper, specialized model** — never route a photo through a reasoning LLM.
- **Structured JSON logging** on every AI turn, every parse, every commit: what was input,
  what the parser returned, what got asked, what got confirmed. This is the observability
  layer that lets us trace a bad row back to its source. Build it *into* the loop from the
  first line of code, not bolted on later.

## Observation on access

The stated path is: build a minimal version first, *then* meet the trader (access is gated
on having something to show). This flips the usual advice — normally we'd scrape real
ledger photos *before* code. Accept the flip, but treat the demo as the **instrument to
collect the #1 unknown** (real pidgin / handwritten ledger samples), not as the product.
The first thing the demo must do after the meeting is capture those samples so we can
validate the single highest-risk piece: pidgin number parsing and ledger OCR.

## Status

Idea → being pressure-tested. No code yet. This README is the living design doc (call it
an ADR if you prefer). Update it as decisions are made, not as an afterthought.
