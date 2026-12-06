# Transcribe prompt (v1 bridge for photos)

The trader has no image upload in v1. Instead she opens any chat tool that accepts images,
attaches her ledger photo, pastes the text below, and copies the reply back into the app.

Why a fixed shape: the app reads the reply with code, not eyes. Free prose would have to be
guessed at. A fixed line shape is read the same way every time.

Known weakness: we never see her image, so we cannot check her paste against it. The copied
raw line is the only anchor, which is why the prompt forces it.

## The exact text she pastes

```
Read the ledger photo I attached.

Reply in lines only. One line for each sale or money record. Nothing else: no intro, no
summary, no explanation.

Use exactly this field order, separated by a bar character | :

date | product | quantity | unit | unit price | total | buyer | credit | raw line

Rules:
1. date: copy the date written on the page. If there is no date, write UNCLEAR.
2. product: the item name as written.
3. quantity: plain digits only, no spaces.
4. unit: the word used on the page, such as bag, carton, crate, piece, dozen. If missing,
   write UNCLEAR.
5. unit price: plain digits only, no currency symbol, no spaces. Example 13500
6. total: plain digits only, no currency symbol, no spaces.
7. buyer: the person named. If none, write NONE.
8. credit: yes or no.
9. raw line: copy the exact text from the page for this record, unchanged.
10. If any field cannot be read, write UNCLEAR in that field. Never guess.
```

## What to check in the app

The reply is pasted as text and goes through the normal parse step. The parse step must
accept the bar separated shape and treat UNCLEAR as a question to ask, not as a value.

## Test before using with her

Run the prompt on 3 real ledger pages. Paste each reply. Check that one line becomes one row,
that UNCLEAR becomes a question, and that totals match the arithmetic.
