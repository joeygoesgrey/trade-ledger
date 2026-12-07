# Data Model (v1)

Entity-relationship diagram and full schema with integrity constraints and
normalization notes. The database is **D1 (SQLite)**, but this model is portable to any
relational DB.

## ER diagram

```mermaid
erDiagram
    parties ||--o{ ledger_entries : "transacts"
    products ||--o{ ledger_entries : "is sold/bought"
    locations ||--o{ ledger_entries : "happens at"
    parties ||--o{ payments : "pays / is paid"
    ledger_entries ||--o{ payments : "settles credit"
    users ||--o{ ledger_entries : "owns"
    users ||--o{ ai_usage : "spends"

    ai_usage {
        uuid id PK
        uuid user_id FK
        text correlation_id
        text purpose "record|ask|transcribe|voice"
        text model
        integer input_tokens "default 0"
        integer output_tokens "default 0"
        integer pages "default 0"
        integer seconds "default 0"
        integer amount_micros "millionths of a dollar"
        text price_version
        timestamp created_at
    }

    users {
        uuid id PK
        text firebase_uid "UK, unique"
        text language "pge|en"
        boolean onboarded
        timestamp created_at
        timestamp updated_at
    }

    parties {
        uuid id PK
        text name
        text phone "nullable"
        text kind "customer|supplier (enum)"
        timestamp created_at
        timestamp updated_at
    }

    products {
        uuid id PK
        text name
        text unit "free-text, e.g. bag/crate/pair"
        numeric default_price "prompt-only hint, never retroactive"
        integer reorder_threshold "optional, default 0"
        timestamp created_at
        timestamp updated_at
    }

    locations {
        uuid id PK
        text name "user-named, e.g. Shop 1 / Warehouse"
        text note "nullable"
        boolean active "soft delete"
        timestamp created_at
        timestamp updated_at
    }

    ledger_entries {
        uuid id PK
        date entry_date "the REAL event day"
        timestamp created_at "when recorded (differs from entry_date)"
        timestamp updated_at "last change (only void flip in v1)"
        uuid product_id FK "nullable for cash/payment rows"
        numeric qty "CHECK qty >= 0"
        numeric unit_price "frozen at record time"
        numeric amount "qty * unit_price (stored)"
        uuid party_id FK "nullable"
        uuid location_id FK "nullable"
        text sold_by "which apprentice/owner"
        text type "sale|expense|payment|damage|opening_stock|opening_receivable|opening_payable"
        boolean is_credit
        text status "active|void"
        uuid user_id FK "owner"
        json meta "input_source, raw_text, note, confidence"
    }

    payments {
        uuid id PK
        uuid entry_id FK "the sale/credit being settled"
        uuid party_id FK
        date paid_date
        numeric amount "CHECK amount > 0"
        text note "nullable"
        json meta
        timestamp created_at
        timestamp updated_at
    }
```

## Table-by-table, with integrity & normalization

### `users` — who owns the ledger (the bridge to Firebase identity)

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `firebase_uid` | text | NOT NULL, UNIQUE (links to Firebase Auth) |
| `language` | text | `pge` \| `en` (default `pge`) |
| `onboarded` | boolean | NOT NULL, default false |
| `created_at` | timestamp | NOT NULL, default now |
| `updated_at` | timestamp | NOT NULL, default now, bumped on change |

- **Why this table exists:** Firebase Auth proves *who you are* (identity), but it does
  **not** know about your language, onboarding state, or ledger. Our `users` table holds
  that app-specific state. `firebase_uid` is the join between Firebase's identity and our
  data. **Business data never lives in Firebase.**
- **Entity integrity:** `id` PK; `firebase_uid` UNIQUE (one row per Firebase identity).
- The `user_id` FK appears on `ledger_entries` so every row is traceable to its owner.

### `parties` — people we do business with (customers & suppliers)

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `name` | text | NOT NULL, UNIQUE |
| `phone` | text | NULL |
| `kind` | text | `customer` \| `supplier` (enum/CHECK) |
| `created_at` | timestamp | NOT NULL, default now |
| `updated_at` | timestamp | NOT NULL, default now, bumped on change |

- **Entity integrity:** `id` is a surrogate PK; `name` is the natural key (UNIQUE).
- **3NF:** every attribute depends on the key (`id`), nothing else. Phone/kind are facts
  *about the party*, not about any transaction.
- Why separate: a party persists across many transactions. Storing name+phone on every
  ledger row would be redundant (violates 2NF/3NF).

### `products` — what we sell/buy (the *sellable* unit)

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `name` | text | NOT NULL, UNIQUE |
| `unit` | text | NOT NULL, free-text (e.g. "bag", "crate", "pair") |
| `default_price` | numeric | NULL — **prompt-only hint**, never applied retroactively |
| `reorder_threshold` | integer | NULL, default `0` (optional low-stock alert) |
| `created_at` | timestamp | NOT NULL, default now |
| `updated_at` | timestamp | NOT NULL, default now, bumped on change |

> **Price-change rule (explicit):** the *frozen* price lives on `ledger_entries.unit_price`,
> which is stamped on each row at record time and never changed. `default_price` here is a
> *separate* "last known price" used ONLY as a convenience prompt for new entries ("rice
> don change to ₦15,400 now — you wan use am?"). It is deliberately nullable and
> non-authoritative, so a price change never silently rewrites history. `amount =
> qty × unit_price` is enforced per-row, never derived from `default_price`.

- **1NF:** no repeating groups — each product is one row, unit is a single atomic value.
- **Domain integrity:** `reorder_threshold >= 0`.
- **Design rule:** "Rice 50kg" and "Rice 25kg" are *two products* (variations/brands are
  part of the name, not separate tables). No `variants` hierarchy, no `brands` table.

### `locations` — places (shops/warehouses/branches), user-named

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `name` | text | NOT NULL, UNIQUE (user-named: "Shop 1", "Warehouse") |
| `note` | text | NULL |
| `active` | boolean | NOT NULL, default true (soft delete) |
| `created_at` | timestamp | NOT NULL, default now |
| `updated_at` | timestamp | NOT NULL, default now, bumped on change |

- **3NF:** location facts live only here; a location change (lost a store) is one row
  edit/deactivation, not a rewrite of history.
- **Flat in v1** — no region→shop hierarchy until someone actually has it.
- Not required in a single-shop business, but the column exists so it never forces a
  migration.

### `ledger_entries` — THE source of truth (one row = one event)

Every sale, purchase, expense, payment, opening balance, damage, and correction is a row
here. **Inventory and balances are *derived* from this table — never stored separately.**

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `entry_date` | date | NOT NULL (the real event day) |
| `created_at` | timestamp | NOT NULL, default now (when recorded — may differ from `entry_date`) |
| `updated_at` | timestamp | NOT NULL, default now (in v1, the only bump is `active → void`) |
| `product_id` | uuid FK → products | NULL (null for cash/payment-only rows) |
| `qty` | numeric | `CHECK (qty >= 0)` |
| `unit_price` | numeric | `CHECK (unit_price >= 0)` — frozen at record time |
| `amount` | numeric | `= qty * unit_price` (enforced by CHECK/trigger) |
| `party_id` | uuid FK → parties | NULL |
| `location_id` | uuid FK → locations | NULL |
| `sold_by` | text | NULL (which apprentice/owner) |
| `type` | text | enum (see below) |
| `is_credit` | boolean | NOT NULL, default false |
| `status` | text | `active` \| `void` (only mutable field) |
| `user_id` | uuid FK → users | NOT NULL (owner of this row) |
| `meta` | json/text | annotations only |

- **Domain integrity (the big one):** `qty >= 0`, `unit_price >= 0`, `amount = qty *
  unit_price`, `type` ∈ fixed set, `status` ∈ {`active`,`void`}. These constraints mean the
  AI (or any buggy input) **cannot** write nonsense into the book — the DB rejects it.
- **Referential integrity:** `product_id`, `party_id`, `location_id` are FKs. You can't
  record a sale against a product/party that doesn't exist.
- **Append-only:** `status: active → void` is the *only* post-commit mutation. No UPDATE to
  values. Corrections are new rows.
- **Timestamps:** `created_at` (when recorded) vs `entry_date` (when the event happened)
  are deliberately separate — a trader dumps yesterday's sales at 11pm, so they differ.
  `updated_at` doubles as the void timestamp in v1, *because* void is the only possible
  mutation (see Decisions Log for why we don't keep a separate `voided_at` yet).
- **2NF/3NF:** everything depends on the `id` key. Product name/unit live in `products`,
  not here (avoids repetition). Party name lives in `parties`.

**`type` enum:**
- `sale` — sold goods
- `expense` — gist/transport/electricity/etc.
- `payment` — money received/paid (settles credit)
- `damage` — spoilage/casualty
- `opening_stock` — day-1 stock anchor
- `opening_receivable` — day-1 "someone owes me"
- `opening_payable` — day-1 "I owe someone"

(Opening types exist so *all* history collapses into ordinary rows — no special tables.)

### `payments` — money movements that settle credit

| column | type | constraint |
|--------|------|-----------|
| `id` | uuid | PK |
| `entry_id` | uuid FK → ledger_entries | NULL (the sale/credit being settled) |
| `party_id` | uuid FK → parties | NOT NULL |
| `paid_date` | date | NOT NULL (the real payment day) |
| `amount` | numeric | `CHECK (amount > 0)` |
| `note` | text | NULL |
| `meta` | json/text | annotations |
| `created_at` | timestamp | NOT NULL, default now |
| `updated_at` | timestamp | NOT NULL, default now, bumped on change |

- **Entity integrity:** `id` PK; a payment is its own event, never a mutation of the sale.
- **Referential integrity:** `entry_id` and `party_id` are FKs.
- **Why separate from `ledger_entries`:** a credit sale (e.g. fridge ₦150k) may be settled
  by *multiple* payments over time (₦149k now, ₦1k next month). One sale → many payments.
  This is the "double-entry" that lets "who owes me" be *computed*:
  `balance(party) = sum(opening + sales) − sum(payments)`.

> **Note:** an alternative is to fold payments into `ledger_entries` (type = `payment`).
> The dedicated `payments` table is chosen because payments have their own identity
> (which sale they settle, when) and we want `entry_id` to point back. Either works; this
> is the cleanly-normalized version.

### `ai_usage` — the AI spend meter (internal only)

One row per AI call. Never shown to the trader as credits. Used for two decisions only: is
this trader under the monthly cost ceiling, and did any single day jump enough to look at.

| column | type | constraint |
|--------|------|-----------|
| `id` | text (uuid) | PK |
| `user_id` | text (uuid) FK → users | NOT NULL |
| `correlation_id` | text | NOT NULL (the request trace id) |
| `purpose` | text | `record` \| `ask` \| `transcribe` \| `voice` (enum) |
| `model` | text | NOT NULL (e.g. `deepseek-flash`) |
| `input_tokens` | integer | NOT NULL, default 0, `CHECK >= 0` |
| `output_tokens` | integer | NOT NULL, default 0, `CHECK >= 0` |
| `pages` | integer | NOT NULL, default 0, `CHECK >= 0` (OCR bills per page) |
| `seconds` | integer | NOT NULL, default 0, `CHECK >= 0` (speech bills per second) |
| `amount_micros` | integer | NOT NULL, `CHECK >= 0` (millionths of a dollar) |
| `price_version` | text | NOT NULL (date of the price list used) |
| `created_at` | timestamp | NOT NULL, default now |

- **Why the money column is in millionths of a dollar:** one OCR page costs 0.000225 dollars.
  In cents it rounds to zero, so a thousand pages would cost nothing. Micro keeps tiny
  calls countable. The app always displays dollars, never micro.
- **Why amounts are stored, not derived:** deriving later needs a price history table and a
  join, and a price edit would silently change past totals. Storing freezes each charge at
  the price of its day; `price_version` points at the list that produced it.
- **One row per call, not per meter.** A text call fills tokens, an OCR call fills pages, a
  voice call fills seconds. The unused counters stay 0. `model` already names the provider.
- **No text and no images are stored here**, only counts and money.
- **Rare failure:** if a provider bills and the call dies before this row is written, that
  spend is missing. This table is a meter for alerts and pricing, not billing proof.

## Normalization summary
| form | rule | how we satisfy it |
|------|------|-------------------|
| 1NF | atomic values, no repeating groups | scalar columns; one product per ledger row; payments split out |
| 2NF | no partial dependency on part of key | surrogate `id` PKs; no composite keys with partial deps |
| 3NF | no transitive dependency | name/unit live in `products`, phone/kind in `parties`; `ledger_entries` stores only FKs + facts of the event |

**Lookup tables:** `parties`, `products`, `locations` are lookup tables (stable reference
data). `type` and `status` are **enums** (small fixed sets) via CHECK constraints, not
free text — that's what prevents the "Ajah vs Ajay" drift.

## The "one sheet" projection (what the trader sees)

The trader sees a single sheet, projected from `ledger_entries` joined with
`products`/`parties`/`locations`:

```
Date    | Product       | Qty | Price | Amount | Sold by | Party     | Credit | Status
Dec 1   | Rice (50kg)   | 37  | —     | —      | —       | —         | —      | opening
Dec 2   | Rice (50kg)   | 5   | 4500  | 22500  | Sule    | —         | —      | active
Dec 2   | Fridge        | 1   |150000 |150000  | You     | Aisha     | yes    | active
Dec 2   | Money received| —   |  —    | 2000   | You     | Aisha     | payment| active
```

"Who owes me", "stock left", and "money this week" are all **queries** (filter + sum) over
these same rows — never separate tables the trader must maintain.
