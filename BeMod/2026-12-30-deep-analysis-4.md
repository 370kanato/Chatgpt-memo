# BeMod Deep Analysis 4 — stub windows decoded
Date: 2026-12-30

## Input and run status
- User-provided archive: `BeMod_Deep_Analysis_4.zip`
- All seven report passes succeeded: IPA inspection, chained slot, direct BL xrefs, lifecycle disassembly, ivar offset refs, deep function windows, stub windows.
- No build, test, CI, signing, patching, installation, or device validation was performed.

## Stub section
- VM address: `0x10fbbd050`
- Size: `0x57e4`
- File offset: `0x0fbbd050`
- Stub stride: 12 bytes
- `__TEXT,__stubs` inspector now correctly reads `section_64.reserved2` at +72.

## Decoded stub -> pointer-slot mapping
All five in-range stub entries use the same ARM64 import-veneer shape: `ADRP x16; LDR x16, [x16, #imm]; BR x16`.
- Stub `0x10fbbee2c`: ADRP page `0x111996000`, LDR offset 1904 (0x770), slot VA `0x111996770`.
- Stub `0x10fbc0c8c`: ADRP page `0x111996000`, LDR offset 936 (0x3a8), slot VA `0x1119963a8`.
- Stub `0x10fbc1418`: ADRP page `0x111996000`, LDR offset 2400 (0x960), slot VA `0x111996960`.
- Stub `0x10fbc1eb0`: ADRP page `0x111994000`, LDR offset 1552 (0x610), slot VA `0x111994610`.
- Stub `0x10fbc1ebc`: ADRP page `0x111994000`, LDR offset 1560 (0x618), slot VA `0x111994618`.

The existing chained-fixup result independently confirms slot `0x111996960` binds `_dispatch_async` from `/usr/lib/libSystem.B.dylib` (import ordinal 1323). This proves the slot binding and that stub `0x10fbc1418` branches through that slot; it does not identify a caller or prove a particular call path.

## Out-of-range targets
Four requested addresses (`0x10fbc4960`, `0x10fbc4e40`, `0x10fbc70c0`, `0x10fbc71c0`) are outside the reported `__TEXT,__stubs` range. They must not be treated as stubs based on their addresses alone. They are reached by tiny tail-branch functions at `0x107c12634`, `0x107c126d0`, `0x107c12b20`, and `0x107c12b40`; next classify their containing Mach-O section and inspect their actual bytes before interpreting them.

## Lifecycle / queue evidence retained
- `0x10001e410` is a separate function from `startApp`; it loads `mCreateGame` from the ivar at object offset 32 and invokes a field-derived function pointer at `0x10001e468`. The exact erased-callable target and ownership contract remain unresolved.
- `0x10001e628` computes the address of `mMainQueue` (ivar offset 2764) and calls `0x100022418`; the latter's exact queue operation is not yet proven.
- Queue teardown at `0x100020754` walks nodes and calls a vtable-derived destructor before deallocation helper `0x107c117c4`.
- Queue initialization at `0x10002082c` initializes fields and sentinel-like storage. Exact implementation and concurrency contract remain unresolved.
- No safe gameplay API, hook, thread-affinity contract, or object-lifetime contract is established.

## Tooling update
Updated `Tools/run_ipa_one_shot_report.py` to resolve all five computed stub pointer slots through `resolve_macho_chained_slot.py` and store results under `runs.chained_stub_slots`.
- Commit: `9b46185c5ced25c7f2b3ea58a4e04e6ce858691e`

## Next action
Run the updated one-shot analyzer on the same IPA to generate the next report archive. Inspect the five chained-slot results, then map the non-stub branch destinations to exact Mach-O sections. Do not infer import names from the ADRP/LDR sequence without the corresponding chained-fixup result.
