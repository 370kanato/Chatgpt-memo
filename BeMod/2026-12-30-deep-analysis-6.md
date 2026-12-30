# BeMod Deep Analysis 6 — 2026-12-30

## Input and result
- User-provided bundle: `BeMod_Deep_Analysis_6.zip`.
- Read-only static analysis only; no build, test, CI, signing, packaging, installation, or device validation.
- Seven of eight top-level runs succeeded. `stub_windows` failed in `inspect_macho_stubs.py` because `__TEXT,__objc_stubs` has `reserved2=0`, while the inspector incorrectly required a fixed stride for every section named as a stub section.

## Mach-O evidence
- `__TEXT,__stubs`: flags `0x80000408`, size 22500, conventional symbol-stub section with a fixed stride.
- `__TEXT,__objc_stubs`: flags `0x80000400`, size 25888, instruction section without the `S_SYMBOL_STUBS` section type; `reserved2=0` is therefore not evidence of a malformed section.
- The analyzer's failure is a tooling limitation, not a malformed IPA finding.
- Deep function windows show:
  - `0x107c117c0` is a one-instruction unconditional branch veneer to `0x10fae6c00`.
  - `0x107c21fbc` is a one-instruction unconditional branch veneer to `0x10fbc2348`.
- These destinations must be inspected as bounded instruction windows inside their containing instruction sections; do not assume fixed-size stub entries or infer semantics from the veneer alone.

## Fixes committed
Engineering repo `370kanato/Bedrock-iOS-ModLauncher`, branch `feature/bemod-settings-files-optimization-20261229`:
- `b2246cc070fe4c446c997718f9c213f5d6040e2f`: distinguish `S_SYMBOL_STUBS` sections from instruction-only `__objc_stubs`; for the latter, report bounded instruction windows starting at the exact requested VA, without asserting an entry boundary.
- `9dd0ec8a3c301137b7d47de2db98a020c8947b53`: pin the corrected inspector and include branch destinations `0x10fae6c00` and `0x10fbc2348` in the next report.

## Next
1. Re-run the one-shot report using the updated script and upload the resulting ZIP.
2. Verify raw words and decode windows for the two veneer destinations and four previously identified `__objc_stubs` branch targets.
3. Continue resolving the queue and factory helpers; keep semantic claims bounded by the available control-flow evidence.
4. Finish the BeMod source integration audit and record remaining blockers.
5. Build remains frozen until all identified blockers are genuinely resolved and source checks are complete.
