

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
