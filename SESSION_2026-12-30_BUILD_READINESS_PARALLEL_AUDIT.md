# BeMod build-readiness parallel audit — 2026-12-30

## Scope and working rule

This session continued the BeMod pre-build work across Minecraft binary evidence, WASM runtime, permission/isolation, updater/recovery, SDK/CLI, Bootstrap, and iOS IPA packaging workflow.

- Active project branch: `feature/bemod-settings-files-optimization-20261229`
- Branch HEAD after this session: `8a128db61c513290ae17bf9943153f7b89b28c3f`
- Project status ledger: `docs/ENGINEERING_STATUS.md`
- Minecraft binary evidence ledger: `docs/MINECRAFT_1_26_71_BINARY_EVIDENCE.md`
- The build/test freeze remains in force. No build, compiler, test, CI, Cargo command, XCFramework generation/link, IPA packaging/signing, installation, or device validation was performed. Regression-test source was added but not executed.

## Work completed

### 1. Minecraft 1.26.71 static analysis

User-supplied `minecraft-factory-window.json` and follow-up PDF were reviewed.

- `LC_FUNCTION_STARTS` establishes a distinct function range `[0x10001e410, 0x10001e628)`.
- `0x10001e468` is an indirect call through the runtime target stored in `mCreateGame`, not a fixed VA or Objective-C method dispatch.
- `x8 = sp + 0x18` immediately before the indirect call strongly indicates a hidden result buffer for the logical `std::unique_ptr<IMinecraftGame>()` result.
- Corrected the earlier overstatement: the reviewed function does not directly store to `self+0x10` (`_minecraftGame`). It performs callable/result movement and internal cleanup.
- `startApp` separately reads `self+0x10` and calls vtable byte offset `+0xf8` at `0x10001e3fc`; target semantics, type, thread, lifetime and reversibility remain unknown.
- `getMinecraftGame` is a borrowed pointer candidate; it does not transfer `unique_ptr` ownership.
- `shutdownApp` clears `_platform` and `_minecraftGame` before destroying saved objects. Any cached observation must be invalidated at shutdown entry.
- `enqueueForMainThread:` proves a queue-related path only; its consumer thread and ordering relative to game tick/render remain unknown.
- The 152-instruction partial-decoder JSON misrendered 14 LDP/STP stack-base operands as `xzr`; raw register-31 base semantics are `sp`. Six atomic words represented three LDAXR/STLXR retry loops. The partial decoder was corrected and regression-test source added.
- No gameplay API, player/world/entity access, or safe hook point is proven. Keep the adapter fail-closed.

### 2. WASM lifecycle and limits

Source changes:

- Fixed the normal-disable path: a running MOD transitions to `stopping`; only `bemod_on_stop` is allowed in that state, while ordinary callbacks remain denied. Disabling a merely-ready MOD now returns it to `discovered`.
- Added regression-test source for the stop callback, state transition, and full session disable path.
- Aligned current engine policy to actual fixed ceilings: 1 MiB stack, 4 KiB host payload, at most 16 instances.
- Runtime manager now enforces `maximumInstances` and prunes destroyed sessions before counting.
- Made session construction internal so external callers must use the manager and cannot bypass the global instance ceiling.
- Current Wasmi backend has no interruptible wall-clock deadline. Default policy now uses `wallClockLimitMilliseconds = 0`; a nonzero deadline is rejected before native instance creation rather than silently ignored.
- Added regression-test source for policy ceilings, unsupported wall-clock deadline rejection, and manager instance limits.

Remaining:

- Rust runtime currently exposes only `bemod.log`; no general host dispatcher, guest buffer API, Minecraft API, or permission-bearing host callbacks.
- `BeModHostImportPolicy.authorizeCall` and `BeModWasmHostCallBudget` remain policy primitives, not wired into a dispatcher.
- Guest calls are synchronous and fuel-bounded; there is no wall-clock deadline or mid-call cancellation. Never run them on the game/render thread until a safe execution model exists.
- Rust and Swift locks are held across guest execution. Future host callbacks must not re-enter the same session or call back into the same Rust instance while its mutex is held.

### 3. iOS build workflow source corrections

Updated `.github/workflows/build-hello-mod.yml`:

- Replaced a stale hand-maintained list of 25 Core Swift files with `Sources/BedrockModCore/*.swift`, so the manual iOS Core compile includes the types referenced by update, recovery, and WASM source files.
- Added conditional linking for `Runtime/BeModWasmRuntime/dist/BeModWasmRuntime.xcframework/ios-arm64`: if present, the workflow requires `Cargo.lock`, verifies the static library/header, defines `BEMOD_WASM_RUNTIME_LINKED` for Core, and links the Rust static library after Core/ZIPFoundation archives.
- If the XCFramework is absent, the workflow explicitly reports `WASM_RUNTIME=DIAGNOSTIC_ONLY`.
- Kept Bash argument arrays non-empty for macOS Bash 3.2 compatibility under `set -u`.
- Corrected Rust static library link order so it follows the archives that reference it.

These are source-only changes; the workflow has not been run.

### 4. SDK, updater, permission UI and packaging

- Corrected copied WASM template `bemod.project.json`: runtime ABI 2, same MOD ID as `mod.json`, and `bemod.log` import.
- Verified that installable `.bemod` UI has permission-preview consent and Settings grant/revoke UI. Revoke deactivates the package before revoking. This does not imply Rust permission enforcement.
- Updated README to describe updater source accurately: signed feed verification, Ed25519 rotation/revocation, bounded artifact download, anti-replay sequence, compatibility and health-gated package install/rollback exist in source, but production roots, Keychain anti-rollback, app startup recovery and UI integration remain missing.
- Confirmed `.bedatapack` application has a protocol/receipt contract but no concrete Minecraft resource adapter.
- Confirmed IPA packaging workflow exists to build Bootstrap/ModMenu/HelloMod Frameworks and produce an unsigned packaging-input bundle; final SideStore signing remains user-controlled. It has not been rerun after current source changes.

## Remaining build-readiness blockers

1. `Runtime/BeModWasmRuntime/Cargo.lock` is absent; the XCFramework is absent.
2. WASM runtime is not connected to app startup or ModMenu; current UI explicitly says WASM packages are validated/stored only.
3. No general Rust host dispatcher or permission-enforced host APIs; only logging works.
4. No hard wall-clock deadline or mid-call cancellation; synchronous guest calls cannot be used on game/render thread.
5. `BeModHostStartupRecoveryGate` is not connected to actual Bootstrap/app startup; updater trust roots are not production-provisioned; anti-rollback state remains file-backed.
6. `.bedatapack` has no concrete resource activation adapter.
7. Minecraft `+0xf8` virtual method remains unidentified; game thread, pointer lifetime, safe read APIs and reversible hook contract remain unproven.
8. Native Framework MODs are trusted in-process code, not sandboxed. Third-party MOD ecosystem should use WASM once its runtime and host API are complete.
9. Source regression tests and workflow changes are unexecuted. No current-branch build validation exists.

## Next parallel tasks

- Continue bounded disassembly around the direct helper call `0x107c22014` and related cleanup helpers to understand how the factory result reaches `_minecraftGame`.
- Trace all production call sites for runtime-manager and health-gate construction; app-facing ModMenu/Bootstrap sources currently do not construct them.
- Finish updater trust-root provisioning/recovery integration inventory.
- Complete .bedatapack adapter design and exact game resource activation evidence.
- Continue source-only SDK and package contract review.
- Maintain the build/test freeze until all identified blockers are resolved.


## 2026-12-30 follow-up — exact factory window and expanded analyzer

The Library's `minecraft-factory-window.json` and its follow-up PDF were re-read. The evidence confirms that `0x10001e410` is a distinct function spanning `[0x10001e410, 0x10001e628)`; `0x10001e468` invokes the runtime erased-callable target loaded from `mCreateGame` internal state. The logical type is `std::move_only_function<std::unique_ptr<IMinecraftGame> ()>`, but the concrete target and complete hidden-result ABI remain unknown. Do not attribute this call to `startApp`; `startApp` ends at `0x10001e410` and separately performs the game object's unresolved vtable +0xf8 dispatch at `0x10001e3fc`.

Added `Tools/disassemble_macho_functions.py` (commit `fc048cde40228d24411307fe5e5146620ce10966`) to report bounded containing-function windows for selected VAs using `LC_FUNCTION_STARTS`. Updated the one-shot IPA report to run this over the factory and cleanup helpers, queue constructor/destructor helpers, `enqueueForMainThread:`, `getMainThreadQueue`, and shutdown helper (commit `47141a4bc846818d219ab6bdbf8af0d6626352dc`). Updated engineering status in commit `69eb34045067dc4e692ce7155f8559ffcea01890`.

This expanded analyzer has not yet been run on the IPA. Build/test/CI/compile/sign/package/install/device-validation freeze remains active.
