# 2026-12-30 One-shot IPA analysis workflow

The user asked to stop the slow loop of running one tiny analyzer, pasting output, and receiving another command. A one-shot read-only IPA report runner was added to the active BeMod branch.

Repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
Branch: feature/bemod-settings-files-optimization-20261229

Changes:
- Added Tools/run_ipa_one_shot_report.py.
- The user downloads only this script; it automatically fetches four required analyzer scripts from the same branch if missing.
- One invocation runs IPA/Mach-O inspection, resolves the known chained-fixup slot by finding its containing segment, scans direct BL references to the previously identified stub, and disassembles selected lifecycle methods.
- Outputs BeMod_IPA_OneShot_Report/report.json, ipa_inspection.json, and README_REPORT.md.
- Added docs/ONE_SHOT_IPA_ANALYSIS.md.
- This is static/read-only only; it does not build, test, run CI, compile, sign, patch, install, or validate on device.

Important correction:
- The user reran the GOT scanner and it still reported ADRP at 0x105bb78b0 / LDR at 0x105bb78d0 even though instruction 0xf943f508 at 0x105bb78b4 overwrites x8. Therefore this is still a false positive and the GOT scanner's implementation/result discrepancy is unresolved.
- The one-shot runner intentionally does NOT invoke that GOT scanner and marks the candidate as rejected/unresolved in the report.
- Chained slot binding to _dispatch_async does not prove a callsite, caller, queue semantics, or thread.
- No safe hook/game API is established.
- Existing build/test freeze remains in force until all identified blockers are resolved.

Commits:
- Runner initial: 7df4c6091c83d7feb1527c5b0b3610b0a5e4c2ef
- Segment-field fix: 6b5be6e7586fc13e856d5dc0fd212cc1d151cb11
- Self-bootstrap dependencies: f6b82a688f93a1a85f8363f6bbe19a4da8384f1e
- Workflow docs: 5ff28eecbaaeb030637bfd0cf1a4e765e7910c5e
- Docs one-file setup correction: afc3f8af0549472e3384991b5c3470eb28ea1485
