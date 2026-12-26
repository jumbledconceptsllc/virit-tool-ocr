# ViRit OCR Extractor Tool — Phase 2 #7 (Dec 25, 2026)

**How to read this:** a tool (one job: file in → text out) tested live on one
ViRit stack with invented documents. "Real" = the stack, flows and results
below actually ran. "Invented" = every invoice, amount and token. Green-path
steps should work; "must refuse" steps should fail. **Not shared with Tony.**
Nothing was sent anywhere; no real documents were used.

## What was built

- Stack `tool-ocr-extractor` (`stk_2bu25s0gez8w`), shape **tool** × domain
  **data/AI** × buyer **SMB/consumer**.
- **Assistant data point:** this stack was NOT empty. The browser mistakenly
  used the ViRit Assistant, which added `ocr-text`, `pdf-text-extractor`,
  `document-text` and a table `extractions`, created **0 flows**, and replied
  "(no reply)". Those parts were kept and used as-is; every flow mirrors its
  result into the Assistant's `extractions` table. The component picks were
  correct for an OCR tool, but the job was left unfinished with no explanation.
- Added 9 components (12 total): search-engine, cache, templates, pdf-builder,
  flagsmith-flags, access-control, input-validation, ids, python-slugify.
  No credential components, no substitutions.
- Tables: `extractions` (Assistant's), `oc_extractions`, `oc_fields`, `oc_audit`.
- 8 flows: `ocSetupDemo`, `ocExtractImage`, `ocExtractPdf`,
  `ocExtractDocument`, `ocParseFields`, `ocListHistory`,
  `ocSearchExtractions`, `ocDeleteExtraction`. Index `oc-public`
  (public extractions only; private never indexed).

## Journey evidence (tag ocyswib, fake data)

- Setup: stranger 403, bad email 400, owner 200.
- Image OCR exact: `INVOICE 6400 / Fake Supplies Co / TOTAL 250.00 /
  DATE 2027-03-09 / zqxocyswib` (4,568 ms first call). Duplicate code 409,
  stranger extract 403. Parallel same-code extracts serialized [200, 409].
- Private extraction (`SECRET privocyswib`) extracted fine; public search for
  the private token: **0 hits**. Public token search: 1 hit (the public row).
- PDF extract exact (2,013 ms). Tika document extract: mediaType
  `application/pdf`, text exact (17,724 ms first Tika call, 949 ms warm on
  HTML receipt, mediaType `text/html; charset=windows-1252`).
- Structured fields saved + 1-page PDF summary; stranger parse 403, unknown
  extraction 404, parse-after-delete 409.
- Blank image: status `done`, text `""`. Corrupt image 400 with a plain
  message (internals in details). Non-PDF to PDF extractor 424. PDF sent to
  image OCR 400. Spanish invoice read mostly right but accents stripped
  (`Compania Falsa`, `nino café`; `€` and `250,00` kept). Rotated 90° image:
  garbage text, still `done`. Small 14px text read exactly.
- Delete: stranger 403, owner 200, search token gone (0 hits), re-delete 409.
- History: owner only (stranger 403); cache agreed (`done`).

## Defects (all recurrences; recorded in tracker OCC-OC-001..010, program 20)

### VIR-OC-001 S1 — Flagsmith cold start 503 after 75,389 ms (VIR-M-002)
First `flagsmith-flags.createFlag` on this stack: 503 `component_unavailable`,
retryable, "still starting… send it again in about 20 seconds".

### VIR-OC-002 S1 — Assistant half-built the stack and said "(no reply)" (VIR-M-009)
Assistant added the 3 right extraction components + an `extractions` table,
created 0 flows, and gave no reply explaining what it did or left undone.
A buyer following the Assistant ends with parts, not a working tool.

### VIR-OC-003 S1 — No rollback: failed parse still marks extraction parsed (VIR-M-003)
`ocParseFields` with a duplicate field code returned 409, but the earlier
status update persisted: extraction E3 shows `parsed` with no fields row.
Retry with a fresh field code is the only way forward; no partlyDone signal.

### VIR-OC-004 S1 — Run state/history expose private data (VIR-M-004)
Flow run records carry the full input (entire base64 file, `privateNote`) and
step state; owner history output includes `private_note` and full extracted
text of private rows. Output shaping is not a privacy boundary.

### VIR-OC-005 S1 — Feb 30 document date accepted (VIR-M-007)
`ocParseFields` stored `docDate: 2027-02-30` and rendered it into the summary
PDF. No date validation in the flow path.

### VIR-OC-006 S1 — Search does not auto-index table inserts (VIR-M-008)
Direct `data.insert` of a public extraction never appeared in search;
indexing is manual in-flow only.

### VIR-OC-007 S3 — OCR API thinness: blank/rotated/Spanish (VIR-M-027)
Blank image → `done` + empty text (no manual-review signal). Rotated 90° →
garbage (`TTU'TTT WLOL…`) still `done`. Spanish accents stripped
(`Compañía`→`Compania`, `niño`→`nino`). No confidence, language, orientation
or bounding-box output to build quality gates on. Corrupt-file errors leak
engine internals in details (Leptonica paths, `PDFSyntaxError`).

### VIR-OC-008 S2 — Fields and char_count are caller-asserted (VIR-M-012)
Flows have no regex/text-parse or string-length step, so invoice number,
amount, date, vendor and `charCount` are whatever the caller sends:
`charCount: 999` stored against 70 actual characters, unchecked.

### VIR-OC-009 S2 — Empty-index search is a 424, not 0 hits (VIR-M-015)
Searching `oc-public` before any document defined its schema: 424
`Could not find a field named title in the schema`.

### VIR-OC-010 S2 — Cold first calls vs warm (VIR-M-022)
First OCR 4,568 ms, first Tika 17,724 ms, first setup flow 6,131 ms;
warm calls 419–1,354 ms. A demo's first click is the slow one.

## Limits / not proven

- Large-image ceiling not proven: a 361k-char base64 PNG exceeded the local
  helper's argv limit before reaching ViRit (tooling seam, not a ViRit
  result). Largest image actually extracted: ~23k-char base64, exact text.
- Handwriting, scanned-PDF OCR routing, encrypted PDF password: not tested.
- OCR accuracy beyond clean synthetic print: not claimed.

## Tracker

Occurrences OCC-OC-001..010 recorded Dec 25, 2026 (program 20,
tool-ocr-extractor); tracker total 199 → 209. Nothing sent to Tony.
Publish pending Joel's client-key paste (scoped to the 8 oc* flows) →
repo `virit-tool-ocr`, Pages main/root.
