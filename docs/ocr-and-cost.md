# OCR & Cost Tracking

Two concerns that must be designed now (even though OCR and pricing are deferred from v1's
core loop) so they don't force a redesign later.

---

## OCR (deferred feature, but designed)

**Status:** not in the v1 core loop. The first slice proves the *typed* loop. OCR comes
after, but the seams exist now (`meta.input_source = "photo"`, `meta.raw_text`).

### The misleading "convert to black & white" idea

Converting to pure binary (black & white) before OCR **destroys faint biro/pencil strokes**,
which is exactly what traders' handwritten ledgers are made of. Do not do naive
binarization.

**Real preprocessing pipeline:**
1. **Grayscale** (color usually carries no signal here).
2. **Adaptive threshold** (handles uneven lighting/shadows across the page) — or keep
   grayscale and skip binarization.
3. **Deskew** (straighten a photo shot at an angle — traders always shoot at angles).
4. **Crop + contrast** (trim background clutter).

### Classic OCR is the wrong tool for handwriting

Tesseract-style OCR is genuinely poor on **handwritten** text. These ledgers are handwritten.
So the real engine is likely **a vision model** (cheap multimodal LLM) or a
handwriting-capable OCR service — *not* threshold-plus-Tesseract. Preprocessing still helps
feed a vision model better; the binarize-then-OCR mental model is outdated for this job.

### Always store the original image

Never let preprocessing discard the source. Store the **original photo** so:
- the trader can compare it against the read-back ("is this right?"), and
- we can debug parse failures.

### Image storage: object storage, not the database

Images never go into D1. Use **object storage** (Cloudflare **R2** — cheap, S3-compatible,
no egress fees). The database holds only a **pointer** (R2 key/URL) in the batch record
and/or `meta.image_ref`. Blobs in a relational DB bloat it and slow every query.

### Upload / transcribe flow

```
client uploads N images → R2
  → creates ONE import batch (date, sold_by, user_id, correlation_id)
  → for each image, ONE vision-model call (child correlation id):
       vision model → raw text → parse step → proposed rows
  → read-back per image / per batch
  → questionnaire for anything ambiguous or low-confidence
  → trader confirms → commit rows (each meta.image_ref → its source image)
```

- **One image per call**, not all 20 in one call: a bad photo fails alone, progress is
  showable, cost is bounded and measurable per image.
- **Vision output feeds the same loop** as typed input: text → `parse` → validate →
  reconcile → commit. OCR is just another `input_source`.
- **Caps are config, not hard-coded:** max images per batch (e.g. 20) and max file size.
  An unlimited upload is an unlimited bill.

### Log OCR output and failures (decision #46 applied)

- Store **raw OCR text + confidence** in the entry's `meta`.
- **Low confidence / failure → persist as a notable (error-level) log** with the
  correlation ID. So "this ledger photo failed" is traceable and improvable.
- Failure path: image saved → OCR logged → low confidence flagged → AI asks the trader →
  trader resolves → commit. Same loop, same settle logic.

---

## Cost tracking (internal only, never shown as a meter to the trader)

**Goal:** know per-user AI spend so pricing is sustainable — *without* making the trader
feel rationed.

### Track

- **Per LLM call:** input tokens, output tokens, model, plus the correlation ID — as part
  of the structured log line (a `what` detail).
- **Per user, per month:** aggregate into a small internal `usage` table (user_id, month,
  tokens, cost, request_count). Derived, internal — not business data.
- **OCR cost too**, not just tokens: many OCR/vision services bill per image, not per
  token. Count it in the same usage meter.

### Never show it

A "you have 47 credits left" counter on a non-technical trader is *fear-inducing* — they
ration, hesitate, and churn. Pricing is a **flat subscription**; internal usage is
**invisible**.

### But keep an internal budget guard

Even with nothing shown, we must *know* when a user burns ~20x the expected tokens (a bug
loop, a giant image storm, abuse). Soft internal threshold per user/month →
(a) alert the operator, (b) if egregious, softly throttle or offer the gentle "let's take a
break" (which doubles as cost control). **Never a scary "out of credits" wall.**

### DeepSeek off-peak pricing — caveat

DeepSeek has an off-peak discount window, but:
- The **record loop is interactive** — the trader waits for the read-back *now*. Cannot be
  deferred to off-peak without breaking the product.
- Only **background/batch work** (nightly analytics recompute, photo backlog) can be pushed
  off-peak.
- **The exact hours/discounts change** — keep the price table in ONE config file and update
  it; compute `cost = tokens × current rate`. Never hard-code a remembered schedule.
- **Interactive cost estimates assume PEAK pricing** (the safe, higher estimate) —
  overestimate rather than underestimate.
- **Vision/image billing is often per-image, not per-token** — measure per call.

**Whether a given vision model is good enough on handwritten pidgin ledgers is RISK #1 and
must be tested against real photos, not assumed.**

---

## "Build core first, auth later" — what "in mind" means concretely

Building without auth yet must not force a later migration:

- Include **`user_id` on `ledger_entries`** from day one, seeded with a **single stub user**
  (`firebase_uid = "dev-local"`, `language = pge`, `onboarded = false`).
- Generate a **correlation ID per request** even in dev. Costs nothing; the trace works
  from day one.
- When Firebase lands, fill in real `firebase_uid`s — no schema change.
