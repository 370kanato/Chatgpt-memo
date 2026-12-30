# BeMod integration work checkpoint — 2026-12-30

## User direction
The project must not drift into endless reverse-engineering reports. The goal is a usable iOS Minecraft Bedrock MOD loader: install/manage user-created MODs from the built-in menu and actually execute supported MODs in Minecraft. Finish the reusable foundation as one integrated product, then refine Minecraft-build-specific adapters with evidence.

## Work performed in this checkpoint
Engineering repository: `370kanato/Bedrock-iOS-ModLauncher`
Working branch: `feature/bemod-foundation-integration-20261230`

Commits:
- `0d14e94d2062afd695283f790d3ac19ecffbd53e` — foundation completion architecture and gates.
- `51948e679620545ecd2806afdf894aa11c2ff246` — add `BeModInstallableWasmRuntimeCoordinator.swift`.
- `2a87ba78d05ece5768a9082d71ef3d191dda0407` — correct explicit disable vs process teardown semantics.
- `582ba5b8f7615cd8ecb57fc94bb611a0d639d422` — bind runtime identity to manifest + module contents.
- `591cb879ae8ad110ea467cd83620fbcfbc8d5bc9` — update completion plan with actual implementation status.
- `1abff801d8308fff0a8228715765aefa9df22ab0` — make repeated package startup idempotent.

## What the new coordinator does
- Re-discovers installed packages through the validated package store.
- Reconciles persisted enabled package references against installed package identities.
- Starts only exact user-enabled package versions.
- Restricts execution to iOS + Minecraft Bedrock + exact configured Minecraft version.
- Rejects resource-only packages from the WASM execution path.
- Rejects permissioned packages for now because the runtime's per-import permission dispatcher is not yet connected. This is intentionally fail-closed.
- Bounds WASM module size, requires a regular non-symlink payload inside the package directory, and reads the payload only after package-store validation.
- Binds runtime identity/quarantine to both manifest and module contents.
- Uses the existing startup recovery gate and runtime manager for session creation.
- Explicit MOD disable updates persisted package activation and runtime desired state.
- Host teardown stops sessions while preserving user enablement for the next launch.

## What is still NOT complete
- Coordinator is not yet wired into the live Mod Menu overlay / host composition root.
- Runtime XCFramework is not confirmed generated/linked in the actual host app.
- No per-import dispatcher connected to the permission store; packages requesting permissions are rejected.
- WASM runtime still exposes logging only.
- No Minecraft player/world/entity/tick/render adapter is implemented or proven.
- No lifecycle integration with actual game start/tick/render/shutdown.
- No end-to-end IPA packaging/release path verified.

## Freeze and validation
The user's explicit build freeze remains active. No build, test, CI, signing, IPA packaging, install, or device validation was run. The newly added Swift source has not been compiled. Static source review only; compile correctness remains to be checked after the full source-side integration gate is reached.

## Next engineering priorities
1. Add tests for package-to-runtime coordinator, especially disabled package, wrong target/version, permission request rejection, corrupt/missing payload, startup recovery, and session teardown.
2. Create the actual host composition root and wire coordinator into Bootstrap/overlay lifecycle without claiming game hooks exist.
3. Surface truthful runtime availability and package execution states in Mods + Settings.
4. Link the iOS Wasmi XCFramework reproducibly into the actual host app.
5. Add permission-aware host import dispatch, then capability registry/API.
6. Complete the exact-build Minecraft adapter only after callsites, object lifetime, and thread contracts are proven from binary evidence.
7. Static review all source/project inclusion and security/lifecycle paths; only then lift the build freeze per the user's standing authorization.
