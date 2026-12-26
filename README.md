# ViRit OCR Extractor Tool Demo

Phase 2 #7 (tool × data/AI × SMB/consumer): upload image/PDF/document ->
extracted text + structured fields, history, public search. Fake data only.

- Stack: `tool-ocr-extractor` (`stk_2bu25s0gez8w`), 12 components, 4 tables,
  8 guarded flows (`oc*`), index `oc-public`.
- Note: this stack was not empty when built — the ViRit Assistant had already
  added `ocr-text`, `pdf-text-extractor`, `document-text` and an `extractions`
  table (0 flows, "(no reply)"). Those were kept and used; flows mirror every
  extraction into the Assistant's table.
- How to read: run steps in order on the demo page. Green = worked, red
  "must refuse" steps should fail. Private extractions are never indexed;
  structured fields are caller-typed (flows have no text-parsing step).
- Findings: `findings.md`. Prepared Dec 25, 2026 — not yet shared with Tony.
