# Workstation configuration (kit_config.toml)

Schema of the per-workstation kit_config.toml that overrides always-close slugs, dispute templates and state packs.

## Workstation configuration (`kit_config.toml`)

Three pipeline overrides, which biller slugs to always-close as correspondence-only, which slugs to route to a specific dispute template, and which slugs to load an additional state-pack for, load from a TOML config file outside the kit's source tree. Default location: `<HEALTHBILLS_ROOT>/kit_config.toml`. Override path via the `MEDBILL_KIT_CONFIG_FILE` env var. Missing file is fine; the kit ships with empty defaults.

Schema:

```toml
[always_skip_slugs]
# Slugs whose folders should always derive status = closed rather
# than triggering dispute actions. Used for insurer / agency /
# coverage correspondence that is not a billable provider claim.
slugs = ["my_insurer_correspondence_slug", "my_state_medicaid_slug"]

[folder_template_overrides]
# Map biller_slug -> dispute template key (from TEMPLATE_PATHS in
# draft_letters_by_state.py). Drives the dispute-letter branch when
# both gates are open. Valid keys: itemization, initial_dispute,
# no_surprises, fdcpa, erisa_appeal, dental_dispute, counter_offer,
# request_eob, records_request_hipaa, good_faith_estimate_request,
# ppdr_initiate, challenge_hospital_lien, subrogation_response,
# credit_report_dispute_fcra, request_insurer_initiate_idr,
# auto_med_pay, wc_carrier_redirect, dispute_reply,
# erisa_502c_penalty, encounter_combined.
my_dental_insurer_slug = "dental_dispute"
my_collector_slug      = "fdcpa"

[biller_state_overrides]
# Map biller_slug -> two-letter US state code (lowercase). Used when
# services were rendered in a different state from the patient's
# residence; the drafter loads the additional state pack so letters
# can cite that state's statutes.
out_of_state_hospital_slug = "ga"
```

The config file is per-workstation and must never be committed to any repo. The public kit ships with empty defaults so the pipeline runs without modification on a fresh checkout.
