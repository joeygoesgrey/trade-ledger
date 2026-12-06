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

### Image storage: NOT required in v1

Images never go into D1 (blobs in a relational DB bloat it and slow every query). But a
bucket is **also not required** for v1:

- v1's core loop is **typed input only** — there are no images at all.
- When OCR lands, the **client can send the image straight to the vision model** (e.g.
  base64 in the request) and the server can **discard it**. The client already holds the
  photo — that's where the trader compares it against the read-back.
- Object storage (Cloudflare **R2**) buys **retention**: “show me the photo from three
  weeks ago”, re-parsing a failed image, evidence in a dispute. That is *deferred* value,
  not v1 value. Cost is not the constraint (R2 free tier ~10GB); **complexity** is.

**Rule:** no bucket in v1. When OCR arrives, choose per need — process-and-discard
(simplest) or R2 with a 30–90 day lifecycle expiry (audit + re-parse, still cheap). Add the
bucket when the *retention* is wanted, not before. If used, the DB holds only a **pointer**
(`meta.image_ref`), never the image.

### Two distinct steps (don't conflate them)

**Step 1 — TRANSCRIBE:** image → raw text (vision model or OCR API). Per image. No
questions yet.

**Step 2 — PARSE:** raw text → **structured rows + a list of ambiguities**. This is where
clarifying questions *originate*.

Questions come from **two sources, merged**:
- the model flags what it couldn't read (smudged number, unclear line), and
- our **code** flags structural gaps (unknown product, missing price, qty mismatch).

They are merged into **one short question list**, asked one at a time; the trader's answers
are fed back and the parse **re-runs** to produce final rows. This is a **bounded
round-trip**, not an endless chat — which is what keeps context small.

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

### DeepSeek pricing (verified from the live pricing page — may change)

| | off-peak | peak |
|---|---|---|
| Input /1M tokens (cache miss) | $0.15 | $0.30 |
| Output /1M tokens | $0.60 | $1.20 |

- **Off-peak is exactly half of peak.**
- **Peak = 01:00–04:00 and 06:00–10:00 UTC, Mon–Fri only** (excl. Chinese public holidays).
  Everything else, **including all weekends, is off-peak.** In WAT (UTC+1): 02:00–05:00 and
  07:00–11:00. **Evening recording is off-peak = half price.**
- **Vision is supported on `deepseek-flash` (not on `deepseek-v4-pro`).** Photo work must use
  Flash.
- **Dedicated OCR / file-parsing API: $0.225 per 1,000 pages** (~0.02¢/page) — the cheap,
  specialized OCR path. Likely best for printed text; handwriting quality must be tested.
- ASR (speech-to-text): ~$0.116/hour — voice notes are cheap too.
- **Estimates for one trader:** a 20-image batch ≈ 40k input + 20k output ≈ **$0.04 peak /
  $0.02 off-peak**. Daily recording for a month ≈ **$0.50–$1.50/month** worst case. A flat
  subscription is comfortably profitable.
- Keep the **price table in one config file** and update it; never hard-code.

---

## "Build core first, auth later" — what "in mind" means concretely

Building without auth yet must not force a later migration:

- Include **`user_id` on `ledger_entries`** from day one, seeded with a **single stub user**
  (`firebase_uid = "dev-local"`, `language = pge`, `onboarded = false`).
- Generate a **correlation ID per request** even in dev. Costs nothing; the trace works
  from day one.
- When Firebase lands, fill in real `firebase_uid`s — no schema change.
