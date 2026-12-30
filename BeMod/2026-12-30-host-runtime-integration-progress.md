# BeMod host/runtime integration progress — 2026-12-30

Engineering repository: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-foundation-integration-20261230`
Current head at checkpoint: `ce7d3b6dd3066350d524839dbebfad669079a859`

## User's non-negotiable objective
Deliver an iPhone Minecraft Bedrock MOD loader where people can install/manage MODs from the built-in Mod Menu and have supported MODs execute inside the game. Do not drift into analysis reports as the end goal. Complete the reusable foundation first, then correct exact-build adapters through evidence-driven iteration.

## Source implementation added/changed
- `BeModInstallableWasmRuntimeCoordinator.swift`: joins validated installable v2 packages, persisted activation, permission grants, runtime isolation identity, and WASM session manager. Revalidates exact target, API versions, payload path/type/size, hashes manifest+module together, and fails closed on missing permission grants or unsupported APIs.
- `BeModHostRuntimeComposition.swift`: composition root for package/activation/permission/isolation stores, startup recovery gate, runtime manager, package coordinator, and exact-build game adapter registry.
- `BeModWasmRuntimeBridgeFactory.swift`: selects native ABI v2 bridge only when linked; otherwise reports unavailable rather than returning a fake success.
- `ModMenuOverlay.swift`: Bootstrap-installed overlay now triggers enabled WASM package startup after package recovery and when foregrounded; stops live sessions on background; exposes runtime status to Settings; stops active packages before permission revocation, removal, or disable.
- `ModMenuView.swift` / `ModMenuPresentation.swift`: package next-launch enable/disable control and Settings runtime availability status.
- `BeModHostGameFingerprintProvider.swift`: obtains exact running Minecraft bundle identity, Mach-O architectures/arm64 UUIDs, and streaming SHA-256. Executable inspection is off the main thread; the fingerprint is now required by the composition root.
- `BeModGameAdapterRegistry.swift`: defines exact-build evidence-verified adapter registration, safe game/render thread contracts, bounded snapshot-read contracts, Tick/Render callback surfaces, and validated copied read-only player/world/entity snapshots using generation-checked opaque handles. Registry exposes no capability unless a verifier-approved adapter is registered and activated.
- `BeModGameEventDispatcher.swift`: coalesces Tick/Render events on a serial worker queue, snapshots only when authorized MODs need them, sends bounded JSON through ABI v3, and invokes optional guest callbacks only while the read grant remains valid. Teardown drains queued callbacks before stopping instances.
- `BeModWasmHostAPIRegistry.swift`: central per-API permission metadata. Current admitted API is only `bemod.logging@1.0.0`, which is permission-free.
- `Bootstrap.c` / `BIModAPI.h`: native Bootstrap's `get_game_version` now returns only the explicit `BeModMinecraftVersion` Info.plist key; absent/invalid value returns NULL.
- `tools/prepare_minecraft_ipa_dual.py`: optional `--minecraft-version X.Y.Z[.W]` writes the explicit key; omitting it removes the key so target matching fails closed.
- `Package.swift`: `BEMOD_REQUIRE_WASM_RUNTIME=1` guard refuses a release package build without the XCFramework.
- `.github/workflows/build-hello-mod.yml`: full ModMenu framework build now requires iOS + simulator XCFramework slices and links the static Rust runtime; no diagnostic-only fallback is accepted.
- Added tests for API permission metadata, ABI v3 snapshot permission/revocation/size limits, exact-build adapter registry behavior, optional lifecycle exports, and a fake-adapter Tick-to-WASM snapshot flow. They have not been run.

## Critical limitations that remain
1. The actual `BeModWasmRuntime.xcframework` is not present and `Runtime/BeModWasmRuntime/Cargo.lock` is absent. Therefore no actual iOS binary link has been produced yet. The source link wiring and workflow enforcement are present, but link completion is not proven.
2. Rust Wasmi still admits only `bemod.log`. Swift now checks package-declared grants and defines API permission metadata, but there is not yet a per-import dispatcher for file/network/game APIs.
3. Tick/Render/player/world/entity are currently typed adapter interfaces and fail-closed registry contracts, not concrete Minecraft hooks. No adapter has been registered. No gameplay API is advertised to WASM.
4. The target IPA's exact callsites, ABI, object ownership/lifetime, and thread contracts for Tick/Render/player/world are not fully established. The prior MPMCQueue findings are not sufficient evidence for those APIs.
5. The host must package explicit `BeModMinecraftVersion`. The overlay now independently fingerprints the running executable; a version string alone is not used as an adapter identity.
6. The host's generic update-health rollback callback is intentionally fail-closed until a concrete atomic restore implementation is wired.

## Build freeze
No build, compile, test, CI, Cargo build/test, XCFramework generation, IPA packaging, signing, install, or device validation was performed. Source-only work and GitHub edits only. Do not violate the user's standing stop condition. Source correctness remains unverified until the gate is reached.

## Next priorities
1. Finish Rust/Swift permission-aware host import ABI, with tests; keep unknown imports rejected.
2. Produce and commit a real Cargo.lock from the pinned Rust toolchain, then generate and link iOS/simulator XCFramework after the source-completion gate.
3. Add real adapter evidence ingestion and a verifier backed by checked-in artifacts; implement the concrete exact-build Minecraft adapter.
4. Continue reverse engineering only the exact Minecraft game lifecycle callsites needed for the adapter, then implement the first narrow Tick + read-only player/world snapshots with proven thread/lifetime contracts.
5. Add real rendering/HUD and entity-culling capabilities only after their game-thread/render-thread contracts are proven.
6. Complete rollback implementation and static security/lifecycle review before the build freeze lifts.
