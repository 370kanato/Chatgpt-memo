# BeMod IPA One-shot Report Review — 2026-12-30

## Input and scope
- User-provided archive: `BeMod_IPA_OneShot_Report.zip`.
- Archive opened and all three entries inspected:
  - `README_REPORT.md`
  - `report.json`
  - `ipa_inspection.json`
- Static inspection only. No build, compile, test, CI, signing, patching, packaging, installation, or device validation was performed.

## Runner result
All four bundled analyzer stages report `ok`:
- `ipa_inspection`
- `chained_slot`
- `direct_bl_xrefs`
- `lifecycle_disassembly`

## Artifact identity recorded in report
- Bundle ID: `com.mojang.minecraftpe`
- Version/build: `1.26.71` / `1.26.71.01`
- IPA SHA-256: `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`
- Executable SHA-256: `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`
- Mach-O UUID: `2420A368-8C38-342D-BB29-73DDDF3B0D73`
- `__TEXT` SHA-256: `6e39ea75cd706de32b6ef0975a4303e7c989db4238ad16885e7fa0c2ab081e33`

## Confirmed static evidence
1. Chained-fixup slot VA `0x111996960` is a bind pointer:
   - raw pointer `0x801000000000052b`
   - import ordinal 1323
   - symbol `_dispatch_async`
   - library `/usr/lib/libSystem.B.dylib`
   - library ordinal 33
   - pointer addend 0; weak import false.
   This proves the slot's import binding, not that a particular code path calls it.
2. Direct BL xref scan for target VA `0x10fbc1418` found 0 callsites in `__TEXT,__text`. The scanner explicitly excludes indirect calls, tail branches, data pointers, veneers and other sections; therefore this is not evidence of no callers.
3. Lifecycle disassembly includes methods:
   - `shutdownApp` at `0x10001e2c8`
   - `startApp` at `0x10001e374`
   - `.cxx_destruct` at `0x10001e780`
   - `.cxx_construct` at `0x10001e8b4`
4. In `startApp`, `0x10001e468` is `blr x11`; preceding instructions load x11 from an object reached via the field at self+0x20 (the known mCreateGame field). This is consistent with invoking the stored callable, but exact C++ ABI semantics and the callable's concrete target are not proven by this report.
5. The function continues with movement/storage/cleanup operations around stack temporary at `sp+0x18` and a field indexed from self+0x20. This is not enough to identify the exact destination as `_minecraftGame` at self+0x10.
6. `shutdownApp` and `.cxx_destruct` contain field clearing and indirect destructor/deleter calls. This reinforces the requirement to invalidate any observed game reference at shutdown and avoid long-lived raw-pointer caching.

## Important decoder/report limitations
- README says this is a bounded analyzer bundle, not a complete ARM64 disassembler or symbolic executor.
- No indirect BLR/BR dataflow, full register propagation, complete CFG, or all non-text references are resolved.
- C++ factory/store semantics, runtime thread, object lifetime, and safe hook/API are not established.
- The rendered instruction strings include suspicious stack save/restore operands such as `[xzr, #48]` where the base is expected to be interpreted with ARM64 register-31 stack-pointer semantics in these instruction classes. Treat those displayed operands as a decoder presentation defect until raw-word decoding is independently corrected. Do not infer stack corruption from these strings.
- Direct BL scan count 0 and successful chained slot resolution must not be conflated into proof of a call path.

## Current engineering conclusion
No safe Minecraft gameplay API or hook point is established. Keep the adapter fail-closed. The next static-analysis work should independently correct/validate ARM64 decoding (especially pair load/store base register 31 and atomic instructions), then perform CFG-aware indirect-call dataflow from the `startApp` callable invocation and trace the returned unique_ptr's exact destination/ownership. Separately search all code/data references to the resolved dispatch slot and trace its consumers; do not treat the import binding alone as a callsite.

## Build/test freeze
The user's prior explicit condition remains in force: do not build, compile, test, run CI, package/sign IPA, install, or perform device validation until all identified blockers are genuinely resolved and source checks are complete.
