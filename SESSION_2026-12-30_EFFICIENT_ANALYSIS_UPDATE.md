# BeMod Efficient Analysis Update — 2026-12-30

## New finding from uploaded one-shot report
The uploaded `BeMod_IPA_OneShot_Report.zip` contains lifecycle pair-load/store disassembly strings where stack-frame base register 31 is rendered as `xzr`, e.g. `stp x20, x19, [xzr, #48]`. This conflicts with the current repository version of `disassemble_minecraft_lifecycle.py`, whose pair load/store decoder passes `sp=True` when formatting the base register. The most likely explanation is a stale analyzer script already present in a-Shell: the one-shot runner only downloaded dependencies when missing, so an old local copy could survive even after the repository tool was corrected.

## Corrective change
Updated `Tools/run_ipa_one_shot_report.py` on branch `feature/bemod-settings-files-optimization-20261229`:
- Always refresh all four analyzer dependencies from the branch before running.
- Download each dependency to a temporary sibling file, then atomically replace the local copy.
- Reject empty, oversized, or unexpected-content downloads.
- Record each analyzer dependency's SHA-256, byte count and source URL in `report.json`.
- Include dependency SHA-256 values in `README_REPORT.md`.

Commit: `65d6ea1c8d676aded7776cc0027dfe61883f14b5`.

## Efficient next pass
1. Re-run the refreshed one-shot runner once and inspect whether stack pair instructions now show `sp`; compare dependency hashes against repository source.
2. Use the corrected lifecycle listing as input to a focused static pass around `startApp`'s indirect callable invocation at `0x10001e468`; track register definitions, stack temporary, moves and the eventual owner field without guessing.
3. Trace all code references to chained-fixup slot `0x111996960`, including ADRP/ADD/LDR, register copies and indirect call instructions. The slot binding alone is not a callsite.
4. Correct the earlier GOT scanner's false positive using instruction-level register liveness rather than a narrow destination-write recognizer.
5. Update `ENGINEERING_STATUS.md` and this memo after evidence changes.

## Safety / validation gate
This is source-only tooling maintenance. No build, compile, test, CI, signing, IPA packaging, install or device validation was performed. The prior build/test freeze remains in force. No safe gameplay hook or API is established.
