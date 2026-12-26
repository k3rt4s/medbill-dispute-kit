# tests/

Pytest suite for the optional helper scripts, covering the tracker-CSV validator, dispute-reply classifier, deduplication rules, DOI portal extraction, Ollama routing, Form 990 and SBC parsing, and the synthetic sample bills.

<!-- BEGIN CONTENTS (auto-generated, do not edit by hand) -->

- [__init__.py](__init__.py)
- [test_classify_dispute_reply.py](test_classify_dispute_reply.py): Tests for the deterministic written-dispute-reply classifier.
- [test_deduplication_rules.py](test_deduplication_rules.py): Structural checks for the LLM-read deduplication rules document.
- [test_doi_portal_extract.py](test_doi_portal_extract.py): Regression checks for DOI portal section boundaries and state coverage.
- [test_parse_990.py](test_parse_990.py): test_parse_990.py, verify offline Form 990 XML and dry-run behavior.
- [test_parse_sbc.py](test_parse_sbc.py): test_parse_sbc.py, verify deterministic SBC parsing with fictional text-layer fixtures.
- [test_sample_bills.py](test_sample_bills.py): Regress synthetic bill fixtures, schema conformance, and identifier guards.
- [test_validate_tracker.py](test_validate_tracker.py): Tests for scripts/validate_tracker.py.
- [test_ollama_route.py](test_ollama_route.py): Tests that the Ollama-routed scripts tolerate a leading <think> block and build a local client, with no model call.

<!-- END CONTENTS -->
