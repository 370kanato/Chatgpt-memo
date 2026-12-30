

## Refreshed IPA report: decisive ivar mapping and lifecycle evidence (2026-12-30)

Inspected the newly supplied `BeMod_IPA_OneShot_Report(2).zip`. All four analyzer stages report `ok`; the IPA and executable hashes match the earlier target.

The new Objective-C ivar decoder successfully extracted 19 ivars for `minecraftpeViewControllerBase`. Crucially:
- `_minecraftGame`: `unique_ptr<IMinecraftGame, std::default_delete<IMinecraftGame>>`, object offset 16, size 8; offset-global storage address `0x11212daec`.
- `_platform`: `unique_ptr<AppPlatform_apple, std::default_delete<AppPlatform_apple>>`, object offset 24, size 8; offset-global storage address `0x11212dadc`.
- Therefore the lifecycle code's `LDRSW` global at page+2796 maps to `_minecraftGame` and page+2780 maps to `_platform`. This is now directly grounded in decoded ivar records.

Lifecycle functions are now exactly aligned with `LC_FUNCTION_STARTS`:
- `getMinecraftGame`: `0x10001d5dc`, next function `0x10001d5ec`. It loads the pointer held by the `_minecraftGame` unique_ptr and returns it as `void *` (Objective-C encoding `^v16@0:8`). Treat as non-owning/borrowed for safety; ownership transfer is not established.
- `shutdownApp`: `0x10001e2c8`, next function `0x10001e374`. It clears both `_platform` and `_minecraftGame` storage, followed by indirect cleanup calls. This makes shutdown invalidation a concrete lifecycle requirement.
- `startApp`: `0x10001e374`, next function `0x10001e410`. It reads `_platform` and makes an indirect call through a vtable-like field at object offset 248 at `0x10001e3fc`; target and contract are still unknown.
- `.cxx_construct` and `.cxx_destruct` also exactly match function-start entries, but several instructions in destructor remain undecoded `.word`.

Implications: do not pass the raw game pointer into WASM, persist it across frames without a proven lifetime model, or keep it across shutdown/restart. Any internal native access must be gated and invalidated when shutdown clears the unique_ptr. Do not hook the startApp indirect call until its exact target and ABI are resolved. Static output does not establish thread affinity, runtime ordering, or safe gameplay APIs.

The report's four analyzer statuses are `ok`, but that means bounded static analysis completed—not that a hook or API is validated. No build, compile, tests, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was performed. Build/test freeze remains active.


## Second-pass lifecycle map: all relevant ivar globals resolved

Cross-referenced all ivar-offset globals used in the lifecycle functions against the decoded `minecraftpeViewControllerBase` ivar list. Exact matches (global displacement -> ivar -> object offset):
- 2720 -> `suspended` -> 820
- 2760 -> `mPickingCallback` -> 800
- 2764 -> `mMainQueue` -> 184
- 2780 -> `_platform` -> 24
- 2792 -> `_touchMap` -> 96
- 2796 -> `_minecraftGame` -> 16
- 2804 -> `_pointerView` -> 176
- 2808 -> `_keyboardView` -> 168
- 2812 -> `viewScale` -> 816
- 2816 -> `_dialogResultStatus` -> 128
- 2820 -> `_dialogResultStrings` -> 136
- 2824 -> `mCreateGame` -> 32
- 2828 -> `context` -> 8
- 2832 -> `displayLink` -> 120
- 2836 -> `_gameControllerHandler` -> 824
- 2840 -> `_keyboardAndMouseHandler` -> 832

Additional evidence:
- `startApp` writes `viewScale` and sets `suspended=1`, then accesses `_platform` and makes the unresolved indirect call at `0x10001e3fc`.
- `shutdownApp` extracts and clears `_platform` and `_minecraftGame` before passing them to helper `0x103465c28` and calling indirect cleanup entries. This is consistent with ownership transfer into a temporary cleanup pair; exact helper semantics still need resolution.
- `.cxx_construct` zeroes `_minecraftGame`, `_platform`, and `mCreateGame`, and calls `0x10002082c` with 1024 for the `mMainQueue` subobject. Do not infer the helper's full contract from the size argument alone.
- `.cxx_destruct` shows atomic reference-count handling for `mPickingCallback`, helper cleanup of `mMainQueue` and `_dialogResultStrings`, and destruction of `_platform` / `_minecraftGame`. Several vector-cleanup instructions are still undecoded.

This maps more of the native lifecycle and highlights candidate systems (factory, main queue, input handlers, display link), but none is yet a safe public MOD API. Thread affinity, exact callback contracts, and runtime ordering remain unproven. No build/test/CI/compile/sign/package/install/device validation was performed.

## Focused next-pass plan: factory, main queue, and dispatch contracts (2026-12-30)

Prioritized static work to avoid broad low-yield scanning:
1. `mCreateGame` (ivar object offset 32, size 64): recover exact type encoding and all references; trace initialization, captures, invocation, and destruction. Do not call or hook it until C++ type, target, ABI, ownership, and lifetime are proven.
2. `mMainQueue` (offset 184, size 616): trace constructor/destructor and every reference to its ivar offset. Resolve concrete type and queue/thread semantics from callsites, RTTI, vtables, or symbols. The constructor call's size argument 1024 alone proves neither type nor thread contract.
3. `startApp` indirect dispatch at `0x10001e3fc`: perform backward register reaching-definition analysis, resolve receiver/vtable provenance, compute slot `+248`, and identify target implementation. Require ABI, receiver type, lifecycle phase, and thread evidence before considering a hook.

Evidence format required: instruction VA + raw word, register reaching definitions, ivar type/offset, vtable address/slot, candidate target, confidence, and unresolved assumptions. Reject paths where a register is overwritten before load or where pointer/fixup provenance is not validated.

Current limitation: the latest report provides lifecycle windows and ivar cross-references but not the IPA binary or complete cross-reference/call-graph data. The IPA is on the user's iPhone; assistant-side progress can continue on existing evidence and source/docs, but cannot honestly claim new binary callsite resolution until a fresh report with the necessary windows is supplied.

Build/test/sign/package/install/device-validation freeze remains active. Continue static analysis and design only. Safety constraints remain: no raw C++/STL/vtable/unowned callback to WASM; invalidate game pointers on shutdown/restart; fail closed unless exact IPA fingerprint and lifecycle state match.


## Analyzer source audit and pinned dependency revision (2026-12-30)

Reviewed the current source of the lifecycle disassembler, IPA inspector/Objective-C ivar decoder, chained-fixup resolver, direct-BL scanner, and one-shot report orchestrator. The lifecycle disassembler source is intact and complete; the earlier concern about a truncated file was not borne out. The ivar decoder's record parsing is consistent with the standard 32-byte minimum `ivar_t` layout and its offset storage resolution is explicitly mapped through file-backed segments. This validates the parser approach, not every possible Mach-O encoding or runtime behavior.

Found and fixed a reproducibility/supply-chain weakness: the one-shot report previously fetched executable analyzer dependencies from a mutable branch URL and ran them without comparing the downloaded bytes to an expected digest. It now fetches the dependencies from immutable reviewed commit `145e0a7b47a96a853c49bc8416989b6bd11fcafe`. The update is in `Bedrock-iOS-ModLauncher` commit `e7674a9cf86ac8e3b261b152991dbc4deefcb731`.

This pins the source revision, but does not itself prove analyzer correctness or provide new IPA findings. No analyzer was run and no IPA was processed in this pass. Full register dataflow, indirect-call provenance, CFG, C++ ABI, ownership, and thread/lifetime contracts remain unresolved. Build/test/CI/compile/sign/package/install/device-validation freeze remains active.


## Fresh iPhone one-shot report review (2026-12-30)

Reviewed the newly supplied `BeMod_IPA_OneShot_Report(3).zip`. It contains the README and both JSON reports. All four bounded analyzers completed with status `ok`. Target fingerprint matches the prior report (IPA SHA-256 `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`; executable SHA-256 `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`).

Confirmed type encodings and offsets:
- `_minecraftGame`: unique_ptr<IMinecraftGame, default_delete<IMinecraftGame>>, +16, size 8.
- `_platform`: unique_ptr<AppPlatform_apple, default_delete<AppPlatform_apple>>, +24, size 8.
- `mCreateGame`: move_only_function<std::unique_ptr<IMinecraftGame>()>, +32, size 64.
- `mMainQueue`: MPMCQueue<std::function<void()>>, +184, size 616.

Lifecycle windows: `getMinecraftGame` at `0x10001d5dc` reads and returns the stored _minecraftGame pointer; `shutdownApp` at `0x10001e2c8` clears _platform and _minecraftGame storage before cleanup; `startApp` at `0x10001e374` ends at `0x10001e40c` and has unresolved BLR at `0x10001e3fc` via receiver offset +248. The separate function starts at `0x10001e410`; do not attribute its `0x10001e468` call to startApp.

The chained-fixup slot `0x111996960` binds `_dispatch_async`, but this does not establish a caller. Direct BL xrefs to `0x10fbc1418` remain 0. The false candidate at `0x105bb78b0` remains rejected because x8 is overwritten at `0x105bb78b4`.

The new report's lifecycle-disassembler and IPA-inspector dependency hashes differ from the previous report; the chained-slot and direct-BL analyzer hashes are unchanged. The IPA fingerprint itself is unchanged. This is not proof of additional callsite resolution. The report still does not resolve mCreateGame invocation/ownership, mMainQueue thread semantics, or the +248 dispatch target. No safe gameplay API/hook is established.

No build/test/CI/compile/sign/package/install/device validation was performed. Build freeze and all WASM/native pointer safety constraints remain active.


## Parallel static-analysis expansion (2026-12-30)

Re-read the raw ARM64 windows in the supplied report and separated the callsite roles:
- `startApp` uses the `_platform` ivar offset at `0x10001e3ec`, loads the platform pointer at `0x10001e3f0`, loads its first pointer at `0x10001e3f4`, loads the +248 entry at `0x10001e3f8`, then executes `blr x8` at `0x10001e3fc`. Metadata types _platform as `unique_ptr<AppPlatform_apple>`. This is virtual-dispatch-shaped, but the target method/vtable/implementation and hook safety are not known.
- `mMainQueue` is addressed and passed to helper `0x100020754` from `.cxx_destruct` (call at `0x10001e7e4`), and passed to helper `0x10002082c` from `.cxx_construct` (call at `0x10001e910`, x1=1024). This establishes constructor/destructor helper sites only, not queue semantics or thread affinity.
- `mCreateGame` is addressed in `.cxx_destruct` at `0x10001e83c–0x10001e854`; x9 is loaded from field +8 and called indirectly. This may be type-erased callable management; it does not prove the factory target is invoked in the destructor.

Added `Tools/find_macho_arm64_ivar_offset_refs.py` to scan for ADRP + LDRSW references to exact ivar-offset globals, with raw instruction windows and explicit limitations. Updated the one-shot orchestrator to derive current addresses from IPA metadata and scan `_minecraftGame`, `_platform`, `mCreateGame`, and `mMainQueue`. Scanner commit `b0216e2af16ffbbabbd59c55041937a0dc28461f`; orchestrator commit `b22cc3d54bee803b76262d0f3738c4d2beeee19b`. The new scan has not yet been run on the IPA; no additional xref results are claimed.

Build/test/CI/compile/sign/package/install/device-validation freeze remains active.
