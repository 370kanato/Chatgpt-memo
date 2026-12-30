# BeMod one-shot report status summary fix — 2026-12-30

## User-observed failure
The a-Shell run of `run_ipa_one_shot_report.py` stopped at the Markdown summary loop with:
`KeyError: 'status'` at the expression `result['status']`.

## Root cause
The top-level `bundle["runs"]` contains ordinary leaf-run dictionaries with a `status` key, but `chained_stub_slots` is a grouped dictionary keyed by slot VA. The report generator treated every top-level entry as a leaf run. The nested slot records themselves have statuses; the group container does not.

## Fix
Updated `Tools/run_ipa_one_shot_report.py` in Bedrock-iOS-ModLauncher:
- Added `status_summary()` to handle leaf results and grouped sub-runs.
- Markdown status generation now uses the helper and only prints error details for leaf errors.
- Final JSON console summary also uses the helper, preventing the same failure at the final print stage.
- Kept the evidence JSON structure intact; no analyzer or IPA data is discarded.

## Commit
Bedrock-iOS-ModLauncher commit: `01fe5591eab64e7678df515fec03d71801b750a2`
Branch: `feature/bemod-settings-files-optimization-20261229`

## Validation status
Static source change only. No build, test, CI, IPA signing, installation, or device validation was run. The user must rerun the read-only IPA analysis and provide the resulting ZIP so the actual analyzer findings can be reviewed.
