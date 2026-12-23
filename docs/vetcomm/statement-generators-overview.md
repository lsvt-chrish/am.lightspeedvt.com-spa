# Statement generators: how they work

Two related tools, both iframed into LightSpeedVT and reachable only by
direct URL (neither is linked from any nav):

| Tool | Route | Who the statement is about |
| --- | --- | --- |
| Personal statement | `/vetcomm/statements` | The veteran, in their own voice |
| Buddy statement | `/vetcomm/buddy-statements` | The veteran, in a **witness's** voice |

---

## Architecture

Four moving parts. Two of them are both "the VetComm API", and keeping them
apart is the single most common source of confusion here.

| Piece | Where | What it does |
| --- | --- | --- |
| Vue page | `frontend/src/views/` | Chromeless SPA route, iframed into LSVT. Reads the `LSVT_GUSERID` cookie from the host and injects the host's stylesheets so it looks native. |
| FastAPI proxy | `backend/app/api/vetcomm.py` | Validates input, holds credentials, shapes payloads. The browser never talks to VetComm directly. |
| **Generation** API | `portal.vetcomm.org` | Writes the statement text. Bearer + HMAC signed. **Stores nothing.** Client: `vetcomm_api.py`. |
| **Storage** API | `*.lsvt.workers.dev` | Save/resume. Separate ingest and read tokens. The only thing that persists anything. Client: `vetcomm_statements_api.py`. |

`meta.chromeless` on the route hides *this app's* sidebar (see `App.vue`), so
the LSVT host is not showing our admin chrome nested inside its own. It has
no effect on the host page -- nothing in these pages reaches outside the
iframe.

### Shared flow

Both tools run the same loop:

```
fill the form -> generate -> read it -> regenerate with feedback (max 5)
              -> save and/or export
```

Both use the same branch-of-service enum and the same condition categories.

---

## Personal statement

Output is short, sized for VA.gov's 400-character field, so the main
terminal action is **Copy**. **Download PDF** is also offered: a simple
letter in the veteran's own voice, with certification and signature lines,
via the browser print dialog. There is no VA Form 21-10210 option here.

The letter needs the veteran's name, which the form does not otherwise
collect. The result view has an editable name field, prefilled from the LSVT
user lookup (fail-open to blank) and required before downloading. The name is
used only on the PDF: it is not sent to the generation API or saved.

**Distinguishing input: `claim_path`.** It drives conditional validation,
enforced by a model validator rather than just the UI:

- `secondary` -> the deployment questions must be **omitted**
- anything else -> `happened_on_deployment` is **required**
- `happened_on_deployment: true` -> `combat_deployment` is **required**

**Save is one statement per veteran.** On load the page calls
`GET /vetcomm/statements/{user_id}/latest`; if a record comes back it resumes
straight into the result view with the form repopulated -- the statement plus
the exact request that produced it, so the whole interaction is restored
rather than bare text.

---

## Buddy statement

Output is long -- 1,500-2,000 characters -- and is meant to be signed on
paper, not pasted. The terminal action is **Download**, in two formats:

1. A simple PDF letter, via the browser print dialog.
2. The real **VA Form 21-10210**, filled server-side with pypdf
   (`va_form_filler.py`). That form is XFA-dynamic, so Acrobat ignores
   AcroForm values while `/XFA` is present -- the filler strips it, which is
   why the fill is actually visible in every viewer.

### How it differs structurally

- **Up to 5 independent blocks** on one page, one per witness. Each
  generates, saves and downloads separately.
- **No `claim_path`.** Instead the witness declares what they can speak to:
  `witnessed_event`, `witnessed_impact`, or both. At least one must be true,
  and each true flag makes its detail object required.
- **Save is per witness**, so restore returns a *list* and rebuilds every
  saved block. The idempotency key includes a hash of the witness name --
  without it, two witnesses saved at the same attempt number would collide.
- **Two prefills, both fail-open:** the veteran's name from the LSVT user
  lookup, and the condition from their latest saved personal statement,
  since buddy statements usually follow one.

Because the name prefill fails open to a blank field, the page validates it
before generating -- an empty `veteran_name` is rejected upstream as
`insufficient_input`, whose message names no field.

---

## The thing that trips people up

`vetcomm-buddy-statement-api.md` says buddy statements are **"not stored"**.

That is the **generation** API describing itself, and it is equally true of
personal statements -- that service stores only anonymous metadata either
way. Our save/resume goes to the **storage** API, a different service
entirely. See [witness-statement-storage-api.md](witness-statement-storage-api.md).

---

## Reference

| File | What it covers |
| --- | --- |
| [lms-statement-api.md](lms-statement-api.md) | Personal statement generation contract, auth, HMAC, rate limits |
| [vetcomm-buddy-statement-api.md](vetcomm-buddy-statement-api.md) | Buddy statement generation contract |
| [witness-statement-storage-api.md](witness-statement-storage-api.md) | Save/resume storage: payloads, idempotency, read envelope |
| [vetcomm-lms-statement-api-spec.md](vetcomm-lms-statement-api-spec.md) | Original spec |
