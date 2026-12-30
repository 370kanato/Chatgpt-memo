# BeMod repository source audit — 2026-12-30

対象:
- Engineering repository: `370kanato/Bedrock-iOS-ModLauncher`
- Branch: `feature/bemod-settings-files-optimization-20261229`
- Audited head: `cb6e90a529a2707a2d97810f787de37c74908aed`
- Memo repository: `370kanato/Chatgpt-memo`
- Scope: GitHub source/tree/document inspection only. No build, test, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation.

## Executive summary

The repository already contains substantial source foundations: native Bootstrap and draft ABI, ModMenu, package/manifest/install/update stores, permission policy, runtime isolation, a Rust/Wasmi WASM engine source tree, Swift runtime-session/manager abstractions, IPA/Mach-O inspection tools, and extensive specifications.

The central missing proof is still the Minecraft game adapter: no verified, stable game/player/world/entity/render API is exposed. The existing native ABI explicitly says it is not a Minecraft game API. The README also explicitly says arbitrary native MOD installation/execution and WASM gameplay execution are not complete.

## Confirmed repository structure

- `Sources/BedrockBootstrap`: C Bootstrap loader and public ABI headers.
- `Sources/BedrockModMenu`: ModMenu UI/presentation/activation code.
- `Sources/BedrockModCore`: package, dependency, permission, update, isolation, and WASM session/policy abstractions.
- `Runtime/BeModWasmRuntime`: Rust staticlib/rlib crate using Wasmi 2.0.6.
- `SDK/Templates/wasm-v1`, `Examples/HelloMod`, `Sources/BeModPackageCLI`: sample/template and package CLI source.
- `Tools`: IPA/Mach-O/ARM64 static analysis scripts.
- `docs`: architecture, capability registry, runtime, lifecycle, security, UI, performance, and freeze-gate documentation.
- Tests exist as source under `Tests`; none were run during this audit.

## Source-level findings

### 1. Native Bootstrap and ABI

- `BIModAPI.h` labels the ABI as DRAFT and explicitly says no stable player/entity/world/render hooks or Minecraft game API have been established.
- Current `BIModHostAPI` exposes logging, host app version, and MOD data directory; game version callback is NULL in Bootstrap.
- `BIBootstrap.h` documents loading signed Frameworks already embedded directly in the host app's private Frameworks directory. This is not a general dynamic installation mechanism for arbitrary native code.
- The Bootstrap host loader and lifecycle callbacks must not be conflated with Minecraft's own extension points.

### 2. WASM runtime

- Rust crate declares `staticlib` and `rlib`, pins `wasmi = 2.0.6`, disables default features, and selects `std`, `validate`, `extra-checks`, `portable-dispatch`, and `deterministic`.
- Rust source contains a bounded interpreter/runtime design (fuel, memory/aggregate resource accounting, stack limits, instance caps, cancellation, logs, panic containment). This is source evidence, not proof that the runtime is built or integrated.
- Swift has `BeModWasmRuntimeBridge` protocol, `BeModWasmRuntimeSession`, and `BeModWasmModRuntimeManager`.
- `Package.swift` only adds the binary target and links it when `Runtime/BeModWasmRuntime/dist/BeModWasmRuntime.xcframework` exists. That artifact is absent from the audited repository tree. Therefore the Rust engine source and Swift orchestration are not evidence of a currently linked production WASM engine.
- Host API version registry currently advertises only `bemod.logging` 1.0.0. The documented game/player/world/entity/render capabilities remain planned/unverified.
- The runtime decision document itself says .bemod WASM payloads are currently inspected/stored but not executable until the integration spike and security review pass.

### 3. Permissions and isolation

- Permission declarations, persistent grants, load-plan gating, and WASM import policy have source implementations.
- Documentation explicitly distinguishes coarse activation gating from per-call enforcement and lists unfinished user-facing consent/revocation UI, runtime import enforcement integration, package permission flow, and device validation.
- Keep all permission-sensitive host imports fail-closed until the real engine dispatcher is demonstrably wired to current grant checks.

### 4. UI and package management

- The repository contains Mods/Settings UI source and documentation describing the left navigation, Settings controls, package import/remove/rescan, and presentation preferences.
- Files app import path is source-designed around `Documents/BedrockIOSMods/{Packages,Incoming,Imported,State}`; actual Files-app/device workflow is not proven by this source audit.
- UI and package management progress must not be treated as proof of game API or WASM gameplay support.

### 5. IPA analysis status

- The latest Deep Analysis 10 memo is present in the memo repository.
- Key unresolved static-analysis items remain: decode raw ARM64 words; inspect `0x100022be4`, allocator/deallocator helpers `0x107c117c0` / `0x107c117c4`, and `0x107c21fbc`; establish queue operation semantics; identify actual game tick/render lifecycle and thread contracts.
- Do not hook the queue or borrowed `getMinecraftGame` pointer based on current evidence. Respect shutdown invalidation and object lifetime.

## Priority order for continued static work

1. Complete queue helper/control-flow decoding and verify ARM64 instruction boundaries independently.
2. Continue game lifecycle tracing from factory/start/shutdown toward actual game tick, render, and callback registration; establish thread and lifetime contracts.
3. Inspect Bootstrap callback lifecycle/reentrancy/rollback and compare implementation with the freeze checklist without executing tests.
4. Trace the Rust C ABI functions and Swift bridge boundary; determine exactly what concrete adapter/linking code is absent, and document the required integration without building.
5. Audit API capability registry against actual host imports and native ABI; keep planned capabilities clearly separated from implemented ones.
6. Review Settings/ModMenu source against the required UX and record gaps; do not confuse UI completion with runtime completion.

## Freeze and evidence rules

The user authorized builds/tests only after all identified blockers are genuinely resolved. Continue source inspection and documentation only. Do not run build, test, CI, Cargo, XCFramework generation, packaging, signing, install, or device validation. For every finding, record whether it is static fact, source implementation, test source, CI evidence, or on-device/gameplay evidence.