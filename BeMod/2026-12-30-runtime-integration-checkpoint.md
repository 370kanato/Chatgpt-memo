# BeMod integration checkpoint — 2026-12-30 (runtime wiring)

## User priority
The immediate priority is to integrate BeMod into the Minecraft host IPA, not to keep producing analysis reports. Preserve the explicit build freeze: do not build, test, run CI, package/sign an IPA, install, or validate on-device until all identified blockers are genuinely resolved and source checks are complete.

## Direct source audit (engineering branch)
Repository: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`

### Verified existing foundations
- `Sources/BedrockBootstrap/Bootstrap.c`: embedded-framework discovery/registration and lifecycle callback handling exist. Its host API currently sets `get_game_version = NULL`; available concrete host services are logging, host-app version, and per-MOD data directory.
- `Sources/BedrockModCore/BeModWasmModRuntimeManager.swift`: manager/session lifecycle abstractions exist.
- `Sources/BedrockModCore/BeModWasmRuntimeBridge.swift`: Swift bridge protocol and conditional native implementation `BeModWasmRuntimeNativeBridge` exist under `BEMOD_WASM_RUNTIME_LINKED`.
- `Package.swift`: only links `Runtime/BeModWasmRuntime/dist/BeModWasmRuntime.xcframework` when that artifact exists. The runtime README says the XCFramework is not yet generated/linked.
- `Runtime/BeModWasmRuntime/src/lib.rs`: Rust Wasmi backend currently exposes only `bemod.log`. No game/player/world/entity/render host imports exist.
- `BeModWasmHostAPIVersionRegistry`: only `bemod.logging@1.0.0` is supported.
- `BeModGameAdapterEvidence.swift`: an evidence gate exists, but it is a validator/data structure, not an actual Minecraft adapter or hook implementation.
- `ModMenuActivationController`: manages activation selection and embedded native framework order. It does not itself start WASM sessions.
- No source call sites were found for `BeModWasmModRuntimeManager`, `BeModWasmRuntimeNativeBridge`, `BeModGameAdapterEvidenceGate`, or `ModMenuPresentation.makeViewController` in the default-branch GitHub code search. Treat this as a search result, not proof that no external host app integration exists.

### Integration blockers that matter
1. **No verified Minecraft game adapter / Tick / Render hook**: current native ABI exposes no stable game API. The current IPA static analysis still needs to establish the exact safe hook/dispatch point and object lifetime/thread contract. Do not invent offsets or hook signatures.
2. **WASM runtime not linked**: XCFramework absent, so the conditional bridge is not compiled into the iOS package.
3. **WASM host surface is logging-only**: even after linking, downloaded WASM MODs cannot affect Minecraft gameplay until a versioned game adapter and per-call permission-aware imports are implemented.
4. **Runtime manager/UI wiring**: manager and menu components exist as libraries, but no verified host composition path connects package import/activation to WASM session start/stop.
5. **Native embedded MOD signing / packaging**: embedded native frameworks require signed host IPA and compatible signing; this is a separate path from installable WASM packages.

### Immediate order of work
- Stop asking the user to run one-off disassembly commands until a command is known to work. The last attempt failed because `Tools/disassemble_macho_functions.py` was not present in `~/Documents/Tools`; the redirection created a 0-byte JSON file. The curl command did not produce evidence of a successful download.
- Continue source-side integration audit and identify the actual host app composition/IPA packaging entry point.
- Complete static IPA analysis from available evidence to determine the game lifecycle queue/helper semantics and candidate callback path. Require full function/callsite and ownership/thread evidence before implementing hooks.
- Wire WASM runtime lifecycle only after the XCFramework and app composition integration are source-complete; keep gameplay APIs unadvertised until adapter evidence passes.
- Keep all changes and decisions documented in this memo repository.

## Honest status
The previous test IPA milestone proved Minecraft startup and built-in Mod Menu/HelloMod activation only. It did not prove Minecraft gameplay API access or WASM gameplay execution. Do not describe the current source as a complete gameplay MOD runtime.
