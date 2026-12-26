# scripts/

Optional Python helpers for the medbill-dispute-kit: generic, dependency-free tools any patient can run against a tracker CSV, plus a local-ops pipeline that OCRs, indexes, benchmarks, audits, and drafts letters automatically from scanned medical mail using a local Ollama server. The kit is instruction-only at its core; nothing in `scripts/` is required to use it from an LLM. These tools exist for two purposes:

1. **Generic, instruction-only helpers** that anyone can run against any tracker CSV. (`validate_tracker.py`, `deadline_watch.py`.) No third-party dependencies, no API keys.
2. **A local-ops pipeline** for the workstation use case where the patient drops mail into an `inbox/` folder and the scripts route, OCR, match, and draft dispute letters automatically. This pipeline uses local Ollama (gemma3:4b for vision, qwen3:8b for text) for OCR, classification, field extraction and drafting; nothing leaves the machine. It expects a specific folder layout under a personal `Health_Bills/` directory.

## On this page

- [Generic helpers](#generic-helpers)
- [Local-ops pipeline](#local-ops-pipeline-workstation-specific)
- [Workstation configuration](#workstation-configuration-kit_configtoml)
- [Privacy notes](#privacy-notes)
- [Requirements](#requirements)
- [When to extend](#when-to-extend)

## Generic helpers

### `validate_tracker.py`

Validates a tracker CSV against the TOML schemas in `../schemas/`. Returns exit code 0 if the file conforms, 1 if it has structural problems, 2 on usage errors. Checks header row, ISO 8601 dates, decimal-parseable amounts, boolean conformance, enum membership, and semicolon-separated findings vocabulary.

```bash
python scripts/validate_tracker.py my_tracker_2026-05-18.csv
```

### `deadline_watch.py`

Reports overdue and upcoming bill actions from a tracker CSV. Groups bills into Overdue / Due soon / Upcoming based on `next_action_due`. Exits 1 if anything is overdue. Useful in Task Scheduler / cron for weekly check-ins.

With `--sol --state <CODE>`, the script also reports accounts whose written-contract statute of limitations has expired or expires soon. SOL data comes from `references/sol_by_state.md` and the bundled state table in this script (keep both in sync). The SOL group is informational; the patient should not act on a near-SOL flag without first researching the state's re-aging rule (acknowledging the debt or paying restarts the clock in most states).

```bash
python scripts/deadline_watch.py my_tracker_2026-05-18.csv
python scripts/deadline_watch.py my_tracker_2026-05-18.csv --window 14
python scripts/deadline_watch.py my_tracker_2026-05-18.csv --as-of 2026-06-01
python scripts/deadline_watch.py my_tracker_2026-05-18.csv --sol --state TN
python scripts/deadline_watch.py my_tracker_2026-05-18.csv --sol --state FL --sol-facility-rule
```

## Local-ops pipeline (workstation-specific)

The scripts below form a state-machine pipeline that takes scanned medical-bill mail, OCRs it, organizes it into a per-biller folder structure, links bills to EOBs, and drafts the right next letter based on the evidence we currently have.

The key design rule: **never draft a substantive dispute letter until we have BOTH the bill's EOB from the insurer AND the bill's itemized statement from the provider.** If either is missing, the script drafts a request letter to obtain it instead. This prevents premature disputes that the biller can dismiss for lack of evidence.

The full chain, in order:

```text
classify_rename_medical_bills.py    intake — split mixed inbox/ into Billers/ and EOB/
text-extraction step                 (out of scope for this kit — use file-iq's file_management
                                      Stage 5 `extract_documents.py` or any equivalent that produces
                                      `<file>.extracted.txt` sidecars next to each source file)
restructure_to_billers_eob.py       one-time migration if older `providers/` layout exists
index_bills_and_claims.py           per-folder _bills.csv and _claims.csv via Ollama
match_claims_to_bills.py            link each EOB claim to a bill it adjudicates
fetch_price_benchmarks.py           per-folder _benchmarks.csv vs Medicare PFS rates
audit_billing_errors.py             per-folder _audit.csv flagging duplicates, NCCI unbundling, late fees
check_completeness.py               derive per-bill has_eob / has_itemization / benchmarks gates, cluster encounters
draft_letters_by_state.py           draft the next letter for each dispute group, with encounter context
log_interaction.py                  append a phone call / mailing / response to the action log
bundle_evidence.py                  zip the full artifact set per dispute group for offsite backup
```

Usage, options and behavior for each script in this chain are in [docs/pipeline-scripts.md](docs/pipeline-scripts.md).

## Workstation configuration (`kit_config.toml`)

Three pipeline overrides (always-close slugs, dispute template per slug, extra state pack per slug) load from a per-workstation TOML file outside the kit's source tree, default `<HEALTHBILLS_ROOT>/kit_config.toml`, override path via `MEDBILL_KIT_CONFIG_FILE`. The schema is in [docs/workstation-config.md](docs/workstation-config.md). The file must never be committed to any repo.

## Privacy notes

The local-ops scripts send bill / EOB images and extracted text only to your local Ollama server (`$OLLAMA_HOST`, default `http://localhost:11434`). They also write index CSVs and the master tracker to your log directory (default `~/.medbill-dispute-kit/tracker/`, override via `$HEALTHBILLS_LOG_DIR`) containing patient name, provider name, claim numbers, dates of service, and dollar amounts. Treat that directory as sensitive: keep it on local disk (not synced to multi-user storage), and back up encrypted.

All model scripts talk only to the local Ollama server (`$OLLAMA_HOST`, default `http://localhost:11434`) and need no credentials or `.env` file. Text scripts use qwen3:8b (override `$MEDBILL_TEXT_MODEL`); vision scripts (`classify_rename_medical_bills.py`, `parse_spd.py`) use gemma3:4b (override `$MEDBILL_VISION_MODEL`). Azure is no longer used.

Same rule for `kit_config.toml` (see the "Workstation configuration" section above): per-workstation, never committed.

## Requirements

- Python 3.11+
- `PyMuPDF` (fitz) for PDF rendering, used by `classify_rename_medical_bills.py`
- `openai` as the client for Ollama's OpenAI-compatible endpoint
- A running local Ollama with `qwen3:8b` and `gemma3:4b` pulled
- Tesseract OCR (optional, on PATH), the text extractor falls back to vision OCR for image-only PDFs, so Tesseract is not required by these scripts

`validate_tracker.py` and `deadline_watch.py` have no third-party dependencies and need no API keys.

## When to extend

If you have a new biller pattern that the alias map doesn't cover, edit `BILLER_ALIASES` near the top of `classify_rename_medical_bills.py`. If you have a new dispute scenario (e.g., a new state's medical-debt protection law), add a template under `../templates/` and a corresponding entry in the `DISPUTE_TEMPLATE_PICKER` or `FOLDER_TEMPLATE_OVERRIDES` map in `draft_letters_by_state.py`.

The kit's roadmap (`../roadmap.json`) is the source of truth for what's planned next. Open an issue or PR.
