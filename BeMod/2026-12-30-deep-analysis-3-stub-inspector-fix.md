# BeMod Deep Analysis 3 — stub inspector correction
Date: 2026-12-30

## Input
- User-provided archive: `BeMod_Deep_Analysis_3.zip`
- Archive contents: `README_REPORT.md`, `report.json`, `ipa_inspection.json`
- Static-only scope; no build, test, signing, patching, installation, or device validation.

## Report outcome
- Successful: `ipa_inspection`, `chained_slot`, `direct_bl_xrefs`, `lifecycle_disassembly`, `ivar_offset_refs`, `deep_function_windows`.
- Failed: `stub_windows`.
- Failure: `ValueError: invalid __stubs reserved2/stride` in `inspect_macho_stubs.py`.

## Root cause
The Mach-O `section_64` structure fields are:
- `flags`: section offset +64
- `reserved1`: +68
- `reserved2`: +72 (stub size / stride for `S_SYMBOL_STUBS`)
- `reserved3`: +76

The inspector read +68, which is `reserved1`, instead of +72. The IPA inspection independently reports `__TEXT,__stubs` at VA `0x10fbbd050`, size 22500, file offset 263966800. The report did not include reserved fields, so the failure occurred before decoding any stub.

## Correction committed
Repository: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`
- `Tools/inspect_macho_stubs.py`: read `reserved2` at section_64 offset +72 and include stride/size in validation error.
  - Commit: `976b8c7b48ae37e899b03ab54e64baec8a55f5eb`
- `Tools/run_ipa_one_shot_report.py`: update immutable analyzer dependency pin to the corrected inspector commit.
  - Commit: `0580d7eb0e0284f3a61352c64638ae22ac04ff4e`

## Next action
Re-run the one-shot report against the same IPA to produce `BeMod_Deep_Analysis_3.zip` again (or use the next numbered output folder to avoid overwriting). Inspect the resulting `stub_windows` instructions, then resolve each ADRP/LDR pointer slot through chained fixups. Do not identify imported symbols from stub bytes alone.

## Interpretation guard
The earlier candidate at `0x105bb78b0` remains rejected as proof of a GOT reference because x8 is overwritten at `0x105bb78b4`. No safe Minecraft gameplay API, hook, or runtime thread/lifetime contract is established by this report.
