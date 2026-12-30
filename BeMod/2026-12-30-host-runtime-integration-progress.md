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


## Additional requested work: XCFramework, lockfile, Minecraft hooks, HUD/culling, updater (2026-12-30)

User explicitly requested the remaining runtime/game integration blockers be addressed and asked for an easy update mechanism as part of the BeMod foundation.

Engineering branch: `370kanato/Bedrock-iOS-ModLauncher` / `feature/bemod-foundation-integration-20261230`.

### Source changes made

- Added `Runtime/BeModWasmRuntime/Cargo.lock` (Cargo lockfile v4) for the pinned `wasmi = 2.0.6` runtime dependency graph. The seed was assembled from the official Wasmi v2.0.6 release lock graph and published crate checksums; it has **not** been verified by Cargo because the user's build/test/CI freeze remains in force. Treat Cargo `--locked` validation as pending.
- Tuned the Rust release profile for fat LTO and one codegen unit. Kept symbol stripping disabled so exported C ABI symbols remain available to the host linker.
- Hardened `Runtime/BeModWasmRuntime/build-xcframework.sh`: requires a non-empty lockfile, exact Rust 1.86.0 toolchain, installed `aarch64-apple-ios` and `aarch64-apple-ios-sim` targets, rejects output collisions before building, uses `cargo build --locked`, and checks both static-library slices and C headers after XCFramework creation.
- Added `.github/workflows/build-wasm-runtime.yml`, manual-dispatch only, to build and upload an unsigned iOS + iOS Simulator XCFramework. Workflow has not been run.
- Added Settings update controls: stable/beta channel selection, manual signed-feed check, and optional check-on-menu-open. Checks use HTTPS feed metadata and host-pinned Ed25519 keys, and do not commit anti-replay sequence until an artifact is accepted.
- Extended the IPA packager with `--release-feed-url` and repeatable `--release-public-key KEY_ID=BASE64`. It validates HTTPS, key IDs, Base64, and 32-byte Ed25519 keys, embeds `BeModReleaseFeedURL` / `BeModReleasePublicKeys` in the main app Info.plist, and checks output metadata. No endpoint or public key is configured by default. The Settings UI checks/presents a signed release; one-tap update apply is still pending. The Core update coordinator already provides download/inspect/install/activation/health-gated rollback primitives, but the menu action is not yet connected.
- Added `BeModEntityCullingPolicy`: fail-open distance policy that protects local player, targeted entity, and protected entity types. It is policy logic only, not connected to Minecraft draw calls.
- Added `BeModHUDOverlayView`: transparent screen-space telemetry renderer. It omits unavailable values and reports waiting for a verified adapter by default. It is not yet mounted over the game window or fed by a real adapter.
- Updated foundation/update/culling docs with honest implementation gates.

### Minecraft adapter status — deliberately blocked

The exact-build evidence ledger still does not prove a safe Tick/Render hook, game-thread scheduler, render interception point, or retainable game-object lifetime. `enqueueForMainThread:` remains only a scheduler candidate; `drawFrame` has unresolved thread/reentrancy and virtual-call behavior. `getMinecraftGame` is borrowed-pointer only. No fake adapter, hardcoded hook offset, or raw pointer cache was introduced. Actual Minecraft Tick/Render hooks and renderer-level Entity Culling remain blocked until those contracts are proven from the exact 1.26.71.01 executable.

### Freeze status

No Cargo command, build, compiler, tests, CI, XCFramework generation, IPA packaging/signing, installation, or device validation was run. The manual workflow was added but not dispatched. Static source review only.


### One-tap signed MOD update and HUD mounting follow-up

Latest engineering branch head at this checkpoint: `911e5b4089b08807d81c7a1196a2e09e2a7c8b01`.

- ModMenu Settings now exposes both signed-feed checking and a one-tap `Download and install signed MOD update` action.
- The action only applies signed `.bemod` artifacts with component IDs in the `mod.<id>` namespace. Host IPA releases are explicitly identified and must be installed via SideStore/another authorized installer.
- The packager now requires `--bemod-version` and `--bemod-api-version` when update feed configuration is supplied, then embeds those values alongside the HTTPS feed URL and pinned Ed25519 public keys.
- The apply action verifies feed signature, channel, host/API/Minecraft compatibility, artifact hash/size, package target and manifest, and current durable permission grants. It does not silently grant new permissions; new permission requests fail closed until a consent UI is implemented.
- It stops the currently running target MOD without clearing its saved package selection, runs the journaled install/activation transaction, starts the candidate runtime, and requires that MOD to be active as part of the health proof. Anti-replay sequence is committed only during the final release-trust health check, after candidate checks.
- On health failure the update coordinator restores the prior activation set. The overlay stops any candidate session and attempts to restart the restored package. If the process dies mid-update, startup recovery restores the previous installed version when available, or disables the candidate when no previous version existed.
- HUD Settings toggle now mounts/unmounts the transparent SwiftUI HUD as a child of the Minecraft host view controller. It shows only supplied telemetry; default state reports waiting for a verified adapter. It is not yet fed by live Minecraft data.
- Corrected SDK runtime README and packaged CLI README from ABI v2 to ABI v3; corrected stale runtime capability descriptions.
- No Cargo build, compile, test, CI, XCFramework generation, IPA packaging/signing, installation, or device validation was run. The Cargo.lock seed remains unverified by Cargo; the manual XCFramework workflow remains undispatched.

- Final updater UI refinement: signed feed checks now compare the offered SemVer against the installed MOD or current BeMod host version; the apply action skips a MOD release that is already installed at the same or newer version. Latest branch head: `911e5b4089b08807d81c7a1196a2e09e2a7c8b01`.

- Cargo.lock header now accurately identifies the file as a manually seeded lockfile with Cargo `--locked` verification pending; it no longer claims Cargo generated it. Latest branch head: `911e5b4089b08807d81c7a1196a2e09e2a7c8b01`.


### Community MOD ecosystem, Java-like F3 Debug, and host update direction

Engineering branch: `feature/bemod-foundation-integration-20261230`
Latest engineering commit after this planning update: `f361e091534e73cd699535a383bbb4e537f4b1ae`.

The user clarified that the platform must support freely adding/removing MODs later and enable community authors to create MODs, not just ship a few built-in features. The user also wants a Java Edition-like Debug screen.

Created `docs/COMMUNITY_MOD_ECOSYSTEM.md` and expanded `docs/BEMOD_FOUNDATION_COMPLETION_PLAN.md` with these requirements:

- Ordinary MODs remain independent signed `.bemod` packages. Add/enable/disable/update/rollback/remove without rebuilding the host IPA. Preserve per-MOD settings/data; resolve dependencies/conflicts; isolate failures; allow offline use after install.
- Keep normal community MODs on sandboxed WASM and data-only resources. Do not permit arbitrary downloaded native Framework/dylib execution.
- Deliver a first-class Java-like F3 experience: game/build identity, XYZ/block/chunk coordinates, rotation, dimension/world information, targeted block/entity, FPS/frame-time percentiles, memory/performance, entity/render counters, active MODs and diagnostics. Compact overlay + expanded page, configurable lines/groups/layout/scale/opacity/refresh. Each field must show real provenance/availability; never fabricate missing game values.
- Make authoring accessible with SDK/CLI workflows (`init/build/pack/inspect/validate/test/sign/publish/doctor/docs`), templates, sample MODs, generated API references, Mock Host, capability/permission linting, dependency lockfile, compatibility checks, reproducible builds and actionable diagnostics.
- Expand APIs in deliberate families (core, events, game read, UI/HUD, performance, render, input, mutations, resources), but advertise only capabilities with a real dispatcher and verified backing implementation. No raw Minecraft pointers/C++ objects cross into WASM.
- Separate MOD updates from BeMod host updates. MOD updates are signed package transactions with rollback. Host updates are signed full IPA artifacts handed to SideStore/authorized installer; iOS does not permit silently replacing the running app executable from Documents. Preserve user MODs/data and run explicit migrations/recovery after host upgrade.
- Priority sequence: verify Cargo/XCFramework; prove reversible exact-build Tick/Render contracts; implement 1.26.71.01 adapter and snapshots; live telemetry + F3; real Tick/Render MOD callbacks; renderer-connected culling; community SDK; signed host IPA update delivery.

This is requirements/design work only. No Tick/Render hook or live adapter was fabricated. The existing adapter registry is a contract, not an implementation. HUD still has no live game telemetry. Culling is still a pure policy. Cargo lock and updater remain unverified. Existing build/test/CI/sign/package/install/device-validation freeze remains active.


### Signed GitHub MOD Store, Files import, F3 Debug shell, SDK CLI, and host IPA update (2026-12-30)

Engineering branch: `feature/bemod-foundation-integration-20261230`
Engineering source checkpoint at implementation start: `8c0d24d8fc42ee6923b8ffa57f6b15e90622e44d`; status/plan documentation commits followed.

User chose both MOD distribution paths:
1. GitHub Releases: download a .bemod in Safari/Files and import via Mods → Import or Documents/BedrockIOSMods/Incoming.
2. In-game signed MOD Store in the left BeMod navigation, with an entry from Settings. It lists GitHub repositories and downloads signed catalogue artifacts.

Source changes:
- Added `BeModCommunityStoreClient.swift`: Ed25519-signed catalogue, host-pinned public keys, bounded metadata, monotonic sequence input, GitHub URL allowlist, artifact byte-size and SHA-256 verification.
- Added MOD Store navigation and Settings entry. Store downloads match signed catalogue ID/version/Minecraft target and flow through existing package inspection and permission consent. Store and Files import share the same package manager.
- Added `docs/COMMUNITY_MOD_STORE.md`, JSON schema, and `tools/sign_bemod_community_catalog.py`. The packager accepts `--community-store-catalog-url` and host-pinned `--release-public-key`. Store-only packaging also embeds `BeModHostVersion` and `BeModHostAPIVersion`.
- Current host IPA does NOT yet contain a configured catalogue URL/public key. A dedicated catalogue repo and Ed25519 key must be provisioned, then included in a future host IPA.
- Added `BeModHostUpdateCoordinator.swift`: validates signed `bemod.host` IPA metadata, compatibility, version progression, size/hash, exports verified IPA to Documents/BedrockIOSMods/HostUpdates, and leaves installation to SideStore. Added separate `--host-release-feed-url` and host trust-store state.
- Raised signed IPA maximum to 2 GiB (ordinary MOD packages stay 512 MiB) and allowed opt-in GitHub asset CDN redirects constrained to known GitHub hosts.
- Added CLI `build`, `test`, `doctor`; SDK quick-start and F3 sample design notes.
- Added expanded Java-style F3 Debug screen reachable from Settings. It shows live fields only if supplied; absent Minecraft metrics remain unavailable. The existing HUD still has no live game adapter feed.

Remaining hard blockers:
- No Cargo verification, no actual XCFramework, no Minecraft 1.26.71.01 Tick/Render hooks, no concrete Game Adapter, no live HUD/F3 telemetry, no renderer-connected culling, no guest HUD/render APIs.
- The community Store UI is source-integrated but requires an actual signed catalogue URL/public key to be provisioned and embedded into the next host IPA.
- Host IPA updater downloads and verifies artifact but does not silently install; user completes install via SideStore.
- SDK Mock Host simulates contracts only; it does not execute WASM or prove Minecraft callbacks.

Build/test freeze remains active. No Cargo command, compile/build, tests, CI, XCFramework generation, IPA packaging/signing, installation or device validation was performed in this checkpoint.


### MOD Store / host updater / SDK CLI / F3 telemetry pipeline follow-up (2026-12-30)

Latest engineering branch head: `abdf770076819b4f46850dc9bf2abe106a2b3a0f`.

Additional source changes after the previous Store checkpoint:
- Added separate signed host IPA feed configuration in the packager: `--host-release-feed-url`, host-pinned `BeModHostReleasePublicKeys`, host version/API metadata, and a separate anti-replay trust file. Host IPA download supports up to 2 GiB and GitHub Release asset CDN redirects constrained to known GitHub hosts. Added `tools/sign_bemod_release_manifest.py` for offline Ed25519 signing of MOD/host release manifests.
- MOD Store catalogue loading now respects the selected stable/beta channel and maintains per-channel anti-rollback sequence state. Store entries show compatibility and the downloaded package manifest is checked against the signed catalogue's MOD ID/version/Minecraft targets before import.
- Store configuration now requires host version/API metadata as well as catalogue URL and pinned public key. No actual catalogue URL or key has been provisioned in the current host IPA.
- Added a Java-style F3 Debug page reachable from Settings, and wired the existing HUD/F3 telemetry state into host runtime composition.
- The existing `BeModGameEventDispatcher` was extended rather than adding a duplicate dispatcher. Added `bemod.game.events@1.0.0` as an opt-in host-dispatched export capability, distinct from permission-gated `bemod.game.snapshot@1.0.0`. It dispatches only to MODs that declared events; guest callbacks run on a bounded/coalescing serial worker, not on Minecraft's game/render thread. Render is a frame-observer notification, not a drawing hook.
- Dispatcher publishes bounded copied snapshots to the host HUD/F3 sink. Snapshot payload includes game version, executable fingerprint, active MOD count, player/world values, sampled entity count/freshness, and render-derived FPS/frame time when available. Entity sampling is capped at 32 and refreshed every 10 game ticks; stale samples are invalidated on world generation changes. HUD telemetry publication is throttled to 10 Hz.
- Added `SDK/Samples/f3-debug` manifest, C sample and build script, opting into events + snapshot and logging JSON snapshots. It is not a renderer drawing sample and receives no real events until the exact-build adapter is registered.
- Aligned both SDK template Mock Host scripts with the actual ABI v3 imports (logging and permission-gated game snapshot). The self-test previously declared a non-existent storage import and attempted an undeclared snapshot call; corrected it. This was source-reviewed only, not executed.
- Added current status and implementation limits to README, F3 spec, API capability registry, runtime README, completion plan, and engineering status.

Important boundaries remain:
- Actual Minecraft 1.26.71.01 Tick/Render hooks and concrete Game Adapter are still absent. The new event dispatcher is the host bridge that will consume those hooks, not the hook implementation itself.
- There is no guest drawing/HUD command API yet. The built-in F3/HUD surface is fed by copied adapter snapshots only after a verified adapter is active.
- Cargo.lock remains unverified by Cargo; iOS XCFramework is not generated or linked.
- The signed Store and host IPA update flows are source-integrated but require actual catalogue/feed URLs and Ed25519 public keys embedded into a new host IPA. Host IPA installation remains a user action through SideStore.

No Cargo command, compiler/build, tests, CI, XCFramework generation, IPA packaging/signing, installation or device validation was performed. The user's existing build/test/CI/package/install/device-validation freeze remains active.


### Snapshot-only MOD delivery correction (2026-12-30)

Engineering branch: `feature/bemod-foundation-integration-20261230`

- Static review found a capability-separation bug in `BeModGameEventDispatcher.drain`: snapshot updates were sent only while iterating `gameEventMODIDs`. A MOD declaring `bemod.game.snapshot` without `bemod.game.events` therefore captured snapshots but never received them through the runtime bridge.
- Fixed dispatch to iterate the sorted union of snapshot subscribers and event subscribers. Snapshot data is delivered only to `gameSnapshotMODIDs`; lifecycle callbacks are invoked only for `gameEventMODIDs`. This preserves the separation between data-read permission and event subscription.
- Added a snapshot-only MOD to the Tick-to-WASM dispatcher test setup so this capability combination is represented in source tests.
- Commits: `7b97024b9b66e28c73fd02d440cbbda0ebbdb50a` (dispatcher fix), `7ca29bf478e3078d59c0c44d687a0cabd828554a` (test coverage).
- Tests were not run because the user's build/test/CI freeze remains active. This is source-level correction only; it does not provide a concrete Minecraft adapter or make live Tick events available.

- Tightened the dispatcher regression test so the snapshot-only MOD and event-only MOD are separate instances; the test no longer relies on a combined-capability MOD to make the shared fake bridge snapshot non-empty. Follow-up test commit: `5f97c23b1dffcc290a656770c631e47c3080c953`. Still not executed.


### ABI / adapter / integration follow-up (2026-12-30)

Engineering branch: `feature/bemod-foundation-integration-20261230`

- Cross-checked `BeModWasmHostAPIVersionRegistry`, Rust runtime ABI v3, Swift bridge, and the public C header. Swift and Rust both assign `bemod.game.events` mask bit `4`, but the C header exposed only logging `1` and snapshot `2`. Added `BEMOD_HOST_API_GAME_EVENTS = 4` to `Runtime/BeModWasmRuntime/include/bemod_wasm_runtime.h`. Commit: `629ea3d010ffff12a0bab14f430f4bc034fd2833`.
- Reviewed the adapter registry contract: exact fingerprint/evidence gate, callback thread requirements, bounded copied snapshots, generation-checked opaque handles, and teardown-waits-for-callbacks are required before registration. No concrete 1.26.71.01 adapter is currently evidenced/registered in source.
- The current available IPA analysis notes do not yet establish a verified Tick/Render call site, full calling convention, object lifetime, or safe reversible hook transaction. Therefore no guessed native hook or pointer dereference was added. Player/world data, HUD/F3 live telemetry, and render-path entity culling remain correctly unavailable until that evidence exists.
- Reviewed the community store client: signed catalog trust roots are pinned in the host, catalog and artifact sizes are bounded, HTTPS/redirect constraints and SHA-256 checks are enforced. A live catalog endpoint and signing keys are still deployment configuration; store source alone is not a live published catalog.
- No build, test, CI, XCFramework packaging, IPA signing, install, or device validation was run. The user's source-first build freeze remains in force.


## Follow-up: ABI v3 combined capability coverage (2026-12-30)

- Re-fetched the engineering branch at `feature/bemod-foundation-integration-20261230`; current head before this follow-up was `629ea3d010ffff12a0bab14f430f4bc034fd2833`.
- Re-reviewed the Rust runtime exports, C header, Swift ABI declarations, host API registry, package coordinator, adapter registry, and community-store import path.
- Added a source-level regression test that negotiates all three built-in APIs together and asserts mask `7`, with only `gameSnapshotRead` permission required. Commit: `b4cdaef05d88b9316c213b7f7097799496b850e4`.
- This is source-only coverage; it was not executed because the user's build/test/CI freeze remains in force.
- Confirmed the signed in-app MOD Store UI is present, but a live catalogue still requires the host IPA to embed a valid HTTPS catalogue endpoint and pinned Ed25519 public key(s). Until configured, the GitHub `.bemod` download + Files import route remains the available distribution path.
- Confirmed no concrete exact-build Minecraft adapter is registered. Therefore Tick/Render hooks, player/world/entity reads, live HUD telemetry, and render-call Entity Culling remain blocked on verified 1.26.71.01 binary evidence and a safe hook/lifetime/thread contract; no guessed offsets or hooks were added.
- No compile, test, CI, Cargo build, XCFramework build, IPA package/sign, installation, or device validation was run.

## Follow-up: package disable persistence correction (2026-12-30)

- Re-read the current engineering branch at `b4cdaef05d88b9316c213b7f7097799496b850e4` and inspected the package activation callback in `Sources/BedrockModMenu/ModMenuOverlay.swift`.
- Confirmed a concrete state bug: when a package was active in the runtime, disabling it called `runtimeComposition.stop(modID:)` but skipped `packageActivationStore.setEnabled(false, ...)`. The current process could stop the MOD while durable desired state remained enabled, causing it to be eligible for startup again.
- Corrected the order: persist the requested enabled/disabled state first, then stop the active runtime when disabling. This preserves the user's durable intent even if runtime shutdown reports an error.
- Engineering commit: `5e6b5dcff4fcf85c6705c2dabafa1e5cd3bc5f0d`.
- This is source-only review and correction. No build, compile, test, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was performed, in accordance with the user's build freeze.
- No additional user upload is required for this correction. Continue reviewing the remaining import, consent, community-store, and ABI paths from GitHub. Request only a specific small analysis artifact later if a source decision truly depends on evidence that is not present in GitHub.


## Follow-up: community-store download hardening (2026-12-30)

- Re-reviewed the signed catalogue download path and confirmed a destructive destination-handling flaw: the client removed an existing destination before moving the verified archive. If a caller accidentally supplied a directory, this could recursively delete that directory; if the subsequent move failed, an existing file could also be lost.
- Changed the client to reject any pre-existing destination without modifying it. Added a dedicated destinationAlreadyExists error and unconditional cleanup of URLSession's temporary download file on validation and failure paths (successful move leaves the cleanup path absent).
- Engineering commit: 320fd73a05a9fadb8b75211f5b906b2601eb80d1 (Sources/BedrockModCore/BeModCommunityStoreClient.swift).
- Source review also confirmed the Store caller persists per-channel catalogue sequence only after checking the signed catalogue's channel, and returns the downloaded package to the existing package-inspection/consent flow. Store endpoint and pinned signing keys remain unconfigured in the current host IPA.
- ABI review found Swift declarations and C header signatures consistent with Rust size_t/pointer-width usage for the current 64-bit iOS target. Event capability mask bit 4 is present in the C header from the earlier correction.
- No tests, compilation, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation were run. The source-first build freeze remains active.


### Community-store destination regression coverage (2026-12-30)

- Refactored the safe destination check into an internal validation helper so it can be covered directly without running a network download.
- Added source regression tests proving that an existing regular file is preserved, an existing directory and its contents are preserved, and a symbolic-link destination is rejected.
- Engineering commits: `8c8a16578012b9e53267f5182690129da67ee9e3` (validation helper) and `6543e6773c39fd439deb2aee329d10e7c81b5f41` (tests).
- Tests are committed but deliberately not executed due to the user's build/test/CI freeze.


### Startup activation transaction-race correction (2026-12-30)

- Static review found that `BeModInstallableWasmRuntimeCoordinator.startEnabledPackages()` reconciled persisted activation against a package snapshot gathered before acquiring the package transaction lock. A concurrent install could commit a new activation between that scan and reconciliation, after which the stale snapshot could erase the newly committed activation.
- Changed startup reconciliation to call the package-store overload of `InstallableModPackageUpdateCoordinator.reconcileActivation`, which re-reads the canonical installed-package references while holding the same transaction lock used by install/remove. The subsequent package scan is used only to resolve and start selected package identities.
- Engineering commit: `ae3c591f49a77930ebd076e4e3efac639f2039ad` (`Sources/BedrockModCore/BeModInstallableWasmRuntimeCoordinator.swift`).
- This was a source-level concurrency correction. No test, compile, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation was run.


### Cross-instance activation-store write serialization (2026-12-30)

- Found another concurrency hazard: each `InstallableModPackageActivationStore` instance had its own `NSLock`, while the UI, runtime coordinator, and update coordinator can construct separate instances that write the same activation file. Concurrent read/modify/write operations could overwrite one another.
- Changed activation-store synchronization to a process-wide lock shared by all instances. Added a concurrent regression test that creates separate store instances and verifies all 24 independent enablement writes remain persisted; test helper uses a synchronized error collector.
- Engineering commits: `91b16df13d85d78085684967a1dc1d839a8be403` (process-wide lock), `191d6cbe5602289d6269eeb8d2a9655152f217d0` (concurrency test), and `d2c5cf65e24a719c9d8c08d969cd6cbadcd3d1ff` (test concurrency-safe error collector).
- The regression test is committed but not run. No build, compilation, tests, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was performed.


- Follow-up source review corrected the new concurrent activation regression test's Swift string interpolation (the earlier source text had escaped the interpolation literally). Correction commit: `0e713de4b96dad7a1c827deef8ce216bda793b61`. Test remains unexecuted under the build/test freeze.


### Activation-choice transaction serialization (2026-12-30)

- Follow-up review found that the Mod Menu enable/disable callback and runtime stop path still wrote activation state outside the package transaction lock. Although individual file writes are now process-serialized, a multi-step install/update transaction could still overwrite a user toggle made between its activation read and commit.
- Added `InstallableModPackageUpdateCoordinator.setEnabled(...)`, which serializes user enable/disable choices with install/update/remove and validates that an exact package is installed before enabling it.
- Routed the Mod Menu toggle through this coordinator method. Runtime stop now clears the MOD's activation selection through the coordinator's transaction-locked `deactivate` operation before setting isolation records stopped and releasing the runtime instance.
- Engineering commits: `2be705f9c841650899d24e64d269e11b2835a2cc` (transaction coordinator), `830362e45dc3416b0dcad5a066a4e90c09b61683` (runtime stop), `1eeb72540d38ac35bac5801031e9bd26a67df9ba` (Mod Menu callback), and `af42a365e4e845ca37e9157ae3bea848281fab35` (explicit installed-package guard).
- These are source-only concurrency/state fixes. No build, compile, test, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was run.


### Atomic startup package/activation snapshot and incoming-import lock order (2026-12-30)

- Follow-up to startup reconciliation found that importing Files-dropped `Incoming` archives after activation reconciliation would defer newly imported packages until a later launch. Simply holding the transaction lock while importing was not safe because Incoming import itself enters the transaction coordinator and uses a separate import lock.
- Startup now imports Incoming archives before entering the package transaction, then calls `reconcileActivationAndLoadPackages(...)` to read installed packages and reconcile activation atomically under the same transaction lock and filesystem lock. This preserves immediate startup activation for permission-free Incoming packages while avoiding stale activation and lock-order inversion.
- Added `installedPackagesWithoutIncomingImport()` as the canonical non-importing package snapshot for transaction-locked callers.
- Engineering commits: `a12eeda7f021dc3c4ac72dd19586539eb48e76ba` (store snapshot API), `7231530b7b5acee817d8e266daa0e89a44a30168` (startup import ordering), `0e44b805ae3761dcff1db03c52b0a29d4bd23918` (atomic coordinator snapshot), and `567f82086ac31105cef0cfa7a2aaf9887e574683` (runtime coordinator integration).
- Source review only. No tests, compilation, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was run.


## Parallel runtime/game integration pass (2026-12-30)

- Added real host-process physical-footprint telemetry using Darwin `TASK_VM_INFO.phys_footprint`; the bounded game snapshot and HUD/F3 model now carry this measured value. It is explicitly the host process footprint, not a fabricated per-MOD allocation. An injectable provider and JSON serialization assertion were added for regression coverage.
- Engineering commits: `ad952a393bde043aab01f7771a22d65b8b7f41ef`, `e546a4dae85e3f0d901a7ba51a38ed24aa8a5afe`, `0248c29cab6997a6cb651f348b1e5dd552776944`, `94dde9825807ee0870bd195a09e3abfcdc66b0ae`, `6ac18df36d595f599a6eb24613426f54d069f1c4`.
- Static Cargo review: Wasmi 2.0.6 exists; documented normal dependencies and feature flags are consistent with the committed manifest/lock seed. This is not a Cargo lock verification; no Cargo command was run.
- XCFramework remains absent. A follow-up static audit closed the intended packaging-path question: `.github/workflows/build-hello-mod.yml` requires the XCFramework slices, compiles BedrockModCore with `BEMOD_WASM_RUNTIME_LINKED`, and links the Rust static archive into BedrockModMenu; `prepare_minecraft_ipa_dual.py` embeds ModMenu and Bootstrap. This is source-level confirmation only, not a linker/build result.
- Reconfirmed from the exact-build evidence ledger that the main-thread queue is not proven to be the game-thread scheduler, `drawFrame` is not a safe hook on current evidence, and no concrete 1.26.71.01 Tick/Render adapter is registered. The default verifier denies adapters. Do not invent offsets or bypass this gate.
- The HUD callback is connected to the composition root but cannot receive live Minecraft data until an approved adapter is registered and activated. Coordinates/world/entity values and true render FPS therefore remain unavailable. Entity Culling remains a pure fail-open policy with no draw-call integration.
- Full audit committed in engineering repo: `Docs/analysis/2026-12-30-parallel-runtime-game-integration-audit.md`, commit `c2e28b435fd56bd5f4dc30703aa89e14b7c136a5`.
- No build, test, CI, Cargo, XCFramework generation, IPA packaging/signing, install, or device validation was run; source-first freeze remains active.


## HUD process-memory refresh follow-up

- The HUD/F3 state now refreshes the host process physical footprint once per second independently of Minecraft game hooks. This means the measured process memory remains available even while the game adapter is correctly blocked/unavailable.
- Game-derived values (player/world/entity and render-callback FPS) still require the verified adapter; the timer updates only the memory field and preserves every other telemetry field.
- Added a UI-model regression test verifying that a memory-only update preserves game telemetry.
- Engineering commits: `95c9222b84d599421ac4826b6c2c22448022edc2` (preserve HUD state while replacing memory), `2bb4e0b728dcc760518a90e50cb3995a7cf4a016` (one-second process memory refresh), `2e4cf5aba85815a1a39809a3306388b4fe9fc3c2` (state-preservation regression test).
- Test remains unexecuted under the source-first build/test freeze.


## Callback-path and source integration follow-up (2026-12-30)

- Added \`Tools/trace_minecraft_direct_callers.py\` to enumerate direct ARM64 \`BL\` callers of selected exact-build VAs and emit bounded full caller-function windows with Capstone register read/write annotations. It is designed for the existing a-Shell IPA, and has not been executed here.
- Exact next targets: resolved \`_dispatch_async\` stub \`0x10fbc1418\`, \`enqueueForMainThread:\` \`0x10001e628\`, \`getMainThreadQueue\` \`0x10001e668\`, \`startApp\` \`0x10001e374\`, \`shutdownApp\` \`0x10001e2c8\`, and borrowed \`getMinecraftGame\` \`0x10001d5dc\`. Direct-call scanning will not discover Objective-C message sends, vtable dispatch, or indirect consumers; zero matches are not proof of no callers.
- Apple's Dispatch docs confirm that non-main dispatch queues execute on a system-managed thread pool and do not guarantee a specific thread. Therefore \`_dispatch_async\` and a selector named \`enqueueForMainThread:\` still do not prove Minecraft game-thread affinity. The queue consumer and actual callback path must be traced.
- Static ABI review: C header, Rust ABI v3 exports, and Swift native bridge agree on ABI version, status codes, host API mask bits, and function signatures. \`bemod.game.events\` is a negotiated host bit; the host invokes guest lifecycle exports through \`bemod_instance_call\`, rather than exposing Minecraft callbacks as guest imports.
- Static workflow review confirms the intended link route: the iOS WASM XCFramework is built separately; the ModMenu framework workflow compiles Core with the native bridge and links \`libbemod_wasm_runtime.a\` into ModMenu; the IPA packager embeds ModMenu and Bootstrap.
- Hardened \`BeModGameAdapterRegistry\`: it now releases the state lock before adapter-owned code runs, uses in-flight leases for snapshot/handler/capability operations, and waits for leases before lifecycle transitions. Added a regression test simulating a handler-registration wait on a callback thread that re-enters the registry.
- Engineering commits: \`2c9009bce92846b85f670015d4860b4c312a459c\`, \`58d3236565df26afe3ef271aa602f491bf18b8af\`, \`ccebad38084d49f8c23af85e0f9d471349ea2bcb\`, \`9047e41499b12b31a10bd6c6317081666a70cd63\`, \`c8ba229b0920c825ea950e2bb558dc5351fb25c2\`, \`90cd7895660adff47b6f1f57e44fae18c0bf0985\`.
- Updated engineering audit: \`Docs/analysis/2026-12-30-parallel-runtime-game-integration-audit.md\`.
- Still not implemented: concrete Minecraft 1.26.71.01 adapter, proven Tick/Render hook points, per-entity pre-draw callback, and live Entity Culling. Existing dispatcher/HUD/WASM path is prepared but cannot receive real game data without the verified adapter.
- The original source-first freeze remains active. No syntax checks, tests, builds, CI, Cargo verification, XCFramework generation, IPA packaging/signing, installation, or device validation was performed. All newly added regression tests remain unexecuted.


## a-Shell Capstone compatibility follow-up (2026-12-30)

- User successfully downloaded `trace_minecraft_direct_callers.py` and its shared lifecycle helper into `~/Documents/Tools/`; execution reached Python import, then failed because the a-Shell environment does not have the third-party `capstone` module (`ModuleNotFoundError`). The output JSON was zero bytes and is not analysis evidence.
- Updated the engineering script to make Capstone optional. When unavailable, it falls back to the repository's bounded ARM64 partial decoder, preserves raw instruction bytes/words, and marks register read/write annotations unavailable. This allows direct `BL` callsite discovery without requiring a Capstone wheel in a-Shell, while explicitly lowering the decoder confidence.
- Engineering commit: `51d9658abe6350e65682123839561a4755800a36`.
- Next user-side step: download the updated script from the branch and rerun the same command. Do not treat the fallback output as full disassembly; any decisive caller needs raw-word/independent decode review. No build/test/Cargo/XCFramework work was performed.


## a-Shell tracer import correction (2026-12-30)

- Follow-up review found the previous optional-Capstone change had accidentally left an unconditional Capstone import above the guarded import. This explains why the user's second run still raised `ModuleNotFoundError`; the earlier note overstated the fix as complete.
- Removed the stale unconditional import. The remaining guarded import sets `Cs = None` when Capstone is unavailable, and the caller tracer uses the project's `decode(word, pc)` fallback while retaining raw instruction bytes and marking register annotations unavailable.
- Corrective engineering commit: `32dc5af844b61d5e6d11df9e86052789d92d2a9f`.
- User should re-download the script and rerun the exact command. The previous zero-byte JSON is invalid; no IPA analysis has yet been produced. No test, build, Cargo, XCFramework, packaging, or device validation was run.


## Raw download cache diagnosis (2026-12-30)

- User's retry still downloaded a 7,973-byte script whose line 20 unconditionally imported Capstone. The committed corrected file is 9,268 bytes and line 20 imports only the local lifecycle helper; Capstone is imported inside a guarded `try/except` at lines 22-25.
- Verified the corrected content through GitHub at immutable commit URL `https://raw.githubusercontent.com/370kanato/Bedrock-iOS-ModLauncher/32dc5af844b61d5e6d11df9e86052789d92d2a9f/Tools/trace_minecraft_direct_callers.py`. Use the commit-pinned raw URL rather than the mutable branch URL to avoid stale raw content/cache.
- The repeated 0-byte output remains invalid. No IPA analysis evidence exists yet; no tests/builds were run.
