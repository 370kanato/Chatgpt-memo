# BeMod iOS Minecraft project memory

Last updated: 2026-12-30 (JST)

## Purpose
Build BeMod, an iOS Minecraft Bedrock MOD loader/manager for iPhone, with a built-in Mod Menu and a path toward user-installable third-party MOD packages. The long-term goal is a distributable, beginner-friendly tool and SDK, not just a one-off test IPA.

## User environment
- iPhone 16e, iOS 27.2.1
- SideStore and a-Shell available
- The user keeps the Minecraft IPA and build artifacts in a-Shell `~/Documents`.
- Preserve the original Minecraft IPA and existing test IPAs. Never overwrite them.

## Latest device milestone (2026-12-28)
- Built `Minecraft_BeMod_test4_diagnostic.ipa` from the original Minecraft IPA plus Bootstrap, ModMenu, and HelloMod frameworks.
- Packager reported `RESULT=PASS`, `BOOTSTRAP_LOAD_COMMAND=inserted`, `EMBEDDED=BedrockBootstrap.framework,BedrockModMenu.framework`, `EMBEDDED_NATIVE_MODS=1`, `LOAD_ORDER_IDS=org.bedrockios.hellomod`, and `ORIGINAL=UNCHANGED`.
- IPA size was 709,084,821 bytes. ZIP CRC test returned `None`.
- Verified the following paths exist inside `Payload/minecraftpe.app/`:
  - `Frameworks/BedrockBootstrap.framework/BedrockBootstrap`
  - `Frameworks/BedrockModMenu.framework/BedrockModMenu`
  - `Frameworks/HelloMod.framework/HelloMod`
  - `Frameworks/HelloMod.framework/mod.json`
  - `BedrockIOSMods/load-order.txt`
- User signed/installed test4 through SideStore and confirmed Minecraft opens normally.
- User then confirmed Hello MOD is active in the built-in Mod Menu after launch.
- This is a device-verified milestone for the bootstrap/framework loader and HelloMod lifecycle. Do not overstate it as proof of player/world/gameplay APIs or arbitrary third-party MOD execution.

## Existing earlier verification
A prior test IPA showed:
```
Active now
1
Inactive
Native MODs
Hello MOD (diagnostic)
org.bedrockios.hellomod
Version 0.2.0
Enable next launch
```
After a full exit and relaunch, HelloMod stayed enabled. Diagnostics showed:
```
load callback reached
enable callback reached
load callback reached
enable callback reached
```
This proves HelloMod load/enable callbacks ran; it does not establish why two callback pairs appeared.

## Architecture direction
- Native advanced MODs: pre-bundled Frameworks in the IPA; new native code requires rebuilding/re-signing/reinstalling. Do not dynamically load downloaded arbitrary Mach-O/Framework payloads.
- Normal post-install MOD packages: planned WASM modules executed by a pre-bundled interpreter/runtime with explicit allowlisted host imports/capabilities; resource-only packages are data. WASM execution is not yet implemented.
- No WASI arbitrary filesystem/network by default.
- iOS executable-code and App Review constraints must be considered; do not promise App Store approval or arbitrary downloaded native-code execution.

## Package format / installer work (PR #8, draft)
Repo: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Draft PR #7: https://github.com/370kanato/Bedrock-iOS-ModLauncher/pull/7 — architecture proposal, not merged.
- Draft PR #8: https://github.com/370kanato/Bedrock-iOS-ModLauncher/pull/8 — installable package v2 validation/store work, not merged.
- PR #8 head branch: `audit/installable-mod-packages-20261228`
- Latest known commit: `d95c9a83e2e37b97982d443da92b0d9663619b16`
- Latest known GitHub Actions run #74 succeeded at that commit: https://github.com/370kanato/Bedrock-iOS-ModLauncher/actions/runs/52254210732
- Implemented: strict v2 manifest inspection, safe ZIP preflight/extraction, package store/listing, and Mod Menu installed-package listing.
- Not yet implemented/device tested: in-game file-picker import and removal UI.
- WASM is inspected but not executed; no runtime selected/integrated.
- Native Framework packages remain a separate pre-bundled IPA/re-sign path.
- Do not merge PR #7/#8 until reviewed and appropriately validated.

## Current functional gaps
The current native API is minimal/draft:
- logging
- get_game_version (currently returns NULL)
- get_mod_data_directory
Not yet implemented: player/world/entity/tick/render/game-thread dispatch APIs.
Not yet proven: Fly, F3 overlay, entity culling, FPS optimization, Litematica-like schematic support, gameplay hooks, or arbitrary third-party MOD execution.

## Product requirements
- Built-in Mod Menu by default.
- Third-party MOD import, enable/disable, update, and removal with beginner-friendly UX.
- Broad SDK/API for MOD developers.
- Java-like F3 debug overlay.
- Entity culling and performance/FPS improvements.
- Litematica-like schematic import (.litematic), materials list, transform/rotate/mirror/move, ghost preview, world comparison, guided placement.
- Gameplay MODs (e.g. Fly) after safe and stable game APIs exist.

## Working rules
- Distinguish completed, pending, and unverified. Never claim device-tested functionality without evidence.
- Minimize unnecessary GitHub Actions runs; inspect code and run tests before expensive builds.
- Do not build a new IPA until code/CI/artifact checks are complete.
- Preserve original IPA and existing test2/test3/test4 files.
- User prefers direct progress on GitHub/code and concise Japanese updates.


## Collaboration / memory policy
- The user explicitly authorizes the assistant to write durable BeMod project notes and decisions to this repository as an external project memory.
- Keep this file factual and maintainable: record verified milestones, architecture decisions, repository/PR/CI pointers, known limitations, and next actions. Never write speculative progress as completed.
- The external memory repository is separate from the implementation repository. Implementation changes belong in `370kanato/Bedrock-iOS-ModLauncher`; durable project notes belong here.

## Session update (2026-12-28, later)
- User reconfirmed that the test4 installation opens Minecraft normally and that Hello MOD is active in the built-in Mod Menu.
- Treat this as confirmation of the device milestone above; do not imply that the WASM package runtime or player/world APIs are working.
- Immediate engineering priority: continue from the existing package v2 work by auditing the current PR #8 implementation and selecting the next smallest end-to-end feature that advances safe third-party package installation. Prefer completing the in-app package import/removal flow and its tests before selecting/integrating a WASM runtime. Do not trigger an IPA build until the source/CI checks and package-artifact review justify it.


## Next implementation branch and integration finding (2026-12-28)
- Created implementation branch `feature/bemod-package-import-20261228` from PR #8 head `d95c9a83e2e37b97982d443da92b0d9663619b16`.
- Code audit finding: `ModMenuOverlay.swift` only discovers and displays installed v2 packages; `ModMenuView.swift` has no `.bemod` file-import or remove controls.
- Important build constraint: the IPA ModMenu workflow manually compiles `InstallableModPackageInspector.swift` and `InstallableModPackageStore.swift`, but intentionally omits `InstallableModArchiveInstaller.swift` and `InstallableModPackageStoreArchiveSupport.swift` because the embedded framework build does not currently link ZIPFoundation. Therefore adding a SwiftUI file picker alone would not make package installation work.
- First task on the new branch: design and implement a reproducible iOS arm64 link/build path for ZIPFoundation + the archive installer in the embedded ModMenu framework, with CI checks. Only after that should the file importer and safe package removal UI be wired into the Mod Menu. Keep the import flow disabled or absent until the complete path builds and tests.


## Implementation work started (2026-12-28)
- On `feature/bemod-package-import-20261228`, updated `.github/workflows/build-hello-mod.yml` to compile the pinned ZIPFoundation source for iOS arm64, compile the v2 archive installer/store extension into BedrockModCore, and link ZIPFoundation + Apple Compression into the IPA-embeddable ModMenu framework.
- Added `feature/**` to the workflow push branch filter. The GitHub Actions run list showed no run for the workflow-file update commits, so this integration is UNVERIFIED and must not be treated as a passing build. Before proceeding to UI wiring or building an IPA, obtain an actual CI build result and fix any compiler/linker errors.
- Current branch head at time of note: `48caf465b44a75db5176d35a0304173b2b596447`.


## Mod Menu UI optimization (2026-12-28)
- On `feature/bemod-package-import-20261228`, commit `bc5e6908a34d78dc4e3a3bff0c55135c8588daec` updated `Sources/BedrockModMenu/ModMenuView.swift`.
- Added native MOD/package search by display name or ID using SwiftUI searchable.
- Reduced row density and metadata verbosity, added stable monospaced IDs/version presentation, explicit STORED status for packages, and compact summary counts.
- This is source-level UI work only; no iOS build or device validation has yet been performed for this commit.
- A fetch of workflow runs for this commit with event=push returned no associated run. CI status for this new UI commit is therefore not established.
- Next: verify workflow execution and compile/link behavior, then wire safe `.bemod` import/removal UI. Keep package runtime status explicit: packages are validated/stored but not executable yet.


## Package management UI implementation (2026-12-28)
- Feature branch `feature/bemod-package-import-20261228` now contains:
  - `0fbef97e41e15047cce6827f2355d9f867ba9b5f`: searchable Mod Menu now includes .bemod file importer and package removal confirmation UI. Archive work runs in detached tasks to avoid blocking the UI thread; package status explicitly says runtime execution is unavailable.
  - `201281ab2da45860cdf226899ad874e12571a1ee`: passes import/removal actions through the presentation adapter.
  - `2a7c98b2a6b6a8546e3f4eb00072e99367b93388`: connects file import/removal to `InstallableModPackageStore`, including security-scoped file access for the selected archive.
  - `4bd433353d46fe7ed3705a3bb5e455a57af43ee2`: validates package ID/version as safe single path components before removal.
  - `7b103dbd03faac6140fd79f0c8f85fbecc8fffd6`: adds a regression test for removal path traversal.
  - `ff91c6b19e6f95b510c318cefc479f5c6ccc4b83`: adds pull_request workflow trigger for PRs targeting audit branches.
- Draft PR #9: https://github.com/370kanato/Bedrock-iOS-ModLauncher/pull/9 (head feature branch, base audit/installable-mod-packages-20261228).
- The pull_request workflow run lookup returned no run at the time of this note. CI is NOT yet verified; inspect Actions status and fix any build/test issues before creating IPA.
- Package import/removal UI is source-implemented but not yet compiled on iOS or device-tested. WASM execution, external package activation, gameplay APIs, and runtime sandboxing remain unimplemented.
- Performance note: package archive install/removal work is moved off the SwiftUI task; initial package discovery in `ModMenuOverlay.openMenu` is still synchronous and should be moved off the main thread before treating menu-open performance as complete.


## Follow-up optimization (2026-12-28)
- Commits `a21b1cf19317df4e645163b9b811af053c0f7459`, `244b4cd6e58d8bff27d8f4293de550fe01f3aade`, and `1b21e62929ea8a43b5ab2f424d1ad33c984543f1` on `feature/bemod-package-import-20261228` add an `onLoadPackages` callback and move installed-package discovery into a detached utility-priority task. The Mod Menu now presents a loading indicator while the store is scanned, instead of scanning and validating all stored packages synchronously in `ModMenuOverlay.openMenu`.
- This is a source-level optimization only. No successful workflow run is associated with the latest head, and no new IPA has been built or device-tested.
- PR #9 remains open as a draft and unmerged: https://github.com/370kanato/Bedrock-iOS-ModLauncher/pull/9
- CI investigation: the base branch `audit/installable-mod-packages-20261228` workflow has `workflow_dispatch` and `push` triggers only; it does not contain the `pull_request` trigger added on the feature branch. GitHub reports no `pull_request` or `push` run for the latest source commit. The PR-trigger edit on the head branch alone therefore did not establish CI execution. This is a workflow configuration issue to resolve before any IPA build.


## Package-store consistency fix (2026-12-28, continued)
- Reviewed the latest PR #9 package-store code while CI Run #94 was still pending.
- Found a dependency-injection inconsistency: `InstallableModPackageStore` accepted a `FileManager` instance for discovery/removal, but its ZIP archive installation extension independently used `FileManager.default`. This could make tests/custom store instances operate on different filesystem contexts.
- Fixed on `feature/bemod-package-import-20261228`:
  - `2a65b325c22fa9722d84a73ef9ff95ce3917ea60`: made the store's injected `fileManager` module-visible for its extension.
  - `a9de10c96bb01b1c30b484623555679778ccc925`: archive install now uses the same injected `fileManager` instance for root creation, package directory creation, duplicate checks, moves, and cleanup.
- The change is source-reviewed but not yet CI-verified. No workflow run was returned for the latest commit under either `push` or `pull_request` event lookup. Existing Run #94 (commit `2716de184943a802842a2b9e4d3b363dd1b59c6f`) was pending when checked; its jobs endpoint returned no jobs yet.
- Next: check Actions status/trigger behavior for the new head, then run/re-run validation only after confirming the workflow is correctly configured. Review installer cleanup/atomicity and add focused tests before IPA packaging.


## Latest CI trigger after store fix (2026-12-28)
- GitHub Actions branch-run listing now shows a new `pull_request` run #95 (ID `52270426612`) for latest PR #9 head `a9de10c96bb01b1c30b484623555679778ccc925`.
- Run #95 was pending at the latest check; its jobs endpoint had not populated yet. The older Run #94 targets `2716de184943a802842a2b9e4d3b363dd1b59c6f` and is not sufficient to validate the subsequent FileManager consistency fix.
- Two push-triggered runs for the two rapid commits were cancelled by workflow concurrency; the PR-triggered Run #95 is the relevant validation run for the latest head.
- Next: poll Run #95, inspect full job/step result, and address any failures. Do not package an IPA until the latest-head CI passes.


## Installer FileManager injection fix and CI queue (2026-12-28, continued)
- Continued the code review rather than waiting idle for Actions.
- Found that `InstallableModArchiveInstaller.install` still hard-coded `FileManager.default`, even after the package-store extension was updated to use the store's injected manager. This left the installer staging/snapshot/extraction operations outside the same dependency-injection context.
- Fixed on `feature/bemod-package-import-20261228`:
  - `7319768ef4f1b9e0212291f1d2bf6dea3794ca8d`: added a source-compatible `fileManager: FileManager = .default` parameter to `InstallableModArchiveInstaller.install` and removed its internal hard-coded manager.
  - `48711d223417c1d9bcbfcebd2f86e90ace9eacf4`: passed the package store's injected manager through to the archive installer.
- This aligns archive snapshot, staging, extraction, cleanup, and final move operations with the same FileManager instance used by the store. Source change only; no test/build success is claimed yet.
- CI queue issue: the Actions listing shows older PR run #94 still queued for commit `2716de184943a802842a2b9e4d3b363dd1b59c6f`; runs #97/#98 were cancelled, and no successful run currently validates the new head `48711d223417c1d9bcbfcebd2f86e90ace9eacf4`. Do not mistake a cancelled or older run for validation.
- Next: inspect run #94/job state and workflow concurrency; add/adjust focused tests for the injected installer path if needed, then obtain a passing run for the latest head before building an IPA.


## Injected FileManager regression test (2026-12-28, continued)
- Added commit `f0b514e92873db9a5d4828376cd87348d7df8894` on `feature/bemod-package-import-20261228`.
- Updated the successful archive-install test to create the package archive and destination using a separately instantiated `FileManager()`, then pass that same instance into `InstallableModArchiveInstaller.install`. The test checks manifest identity and installed payload/manifest existence.
- This is a regression test for the FileManager injection path; it has not yet executed successfully in CI.
- PR #9 remains draft and unmerged. Its latest head is `f0b514e92873db9a5d4828376cd87348d7df8894`.
- Latest Actions listing: PR run #103 (ID `52271106417`) is queued for the new head; push run #102 (ID `52271101022`) is pending. Earlier runs #94/#101 were queued/cancelled on older SHAs and do not validate this test commit.
- Next: inspect #103/#102 job state and final logs; if the test or iOS arm64 link fails, fix the underlying issue before creating an IPA.


## Development environment hardening (2026-12-28, continued)
- Added `docs/DEVELOPMENT_ENVIRONMENT.md` to implementation branch `feature/bemod-package-import-20261228` (commit `3fa2e725aad4f4162deb5a6671cc304831e37ded`). It records the iPhone-only packaging lane, macOS/Xcode CI lane, baseline commands, artifact provenance/device validation gate, branch/change policy, and known reproducibility gaps.
- Updated project README at commit `ad737b80072f0048b49ec7b6dc7c05b2ecfac4eb`: accurately records that device logs showed HelloMod registration plus load/enable callbacks; disable/unload and general game APIs remain unverified. Added link to the environment guide.
- PR #9 was updated to include the environment contract and explicitly distinguish previous device-verified baseline from unvalidated new package import/removal code. PR remains draft and unmerged.
- Current PR #9 head: `ad737b80072f0048b49ec7b6dc7c05b2ecfac4eb`.
- New push Actions run ID `52272214277` targets commit `3fa2e725aad4f4162deb5a6671cc304831e37ded`; it was pending/queued and returned no jobs at last check. Thus the docs/README changes are not yet CI-validated. Previous runs #102/#103 were cancelled; do not count them as validation.
- Environment gaps explicitly identified: no committed SwiftPM lockfile yet; GitHub Actions dependencies use mutable major tags rather than full SHA pins; CI does not produce a final Minecraft IPA; no automated end-to-end iPhone lane. Next hardening work should address dependency resolution and action pinning carefully, then pass latest-head CI before any new IPA build.


## Environment hardening follow-up (2026-12-28, later)
- Committed `Package.resolved` on implementation branch `feature/bemod-package-import-20261228` at commit `8922823bd76f00c2f393cd4678aa95ed1118faee`, pinning ZIPFoundation 0.9.21 to revision `e7048f0569f0ba37df26f8357f560b9d25e9a284`. CI now runs `swift package resolve` and checks that it does not modify the committed lockfile.
- Pinned GitHub Actions:
  - `actions/checkout` -> `11d5960a326750d5838078e36cf38b85af677262` (v4 tag target checked via GitHub API).
  - `actions/upload-artifact` -> `ea165f8d65b6e75b540449e92b4886f43607fa02` (v4 tag target checked via GitHub API).
- Found and diagnosed the previous PR #9 CI failure (run ID `52272232364`): manual iOS BedrockModMenu compilation omitted source files `ModArchivePreflight.swift` and `ZIPCentralDirectoryPreflight.swift`, causing unresolved type errors from `InstallableModArchiveInstaller.swift`.
- Added both files to the manual framework compile list in commit `e741c8a151ff666a227f7c74f412e34b8c6bf069`. Updated the workflow on both feature and base branches.
- Reduced duplicate Actions runs by removing feature-branch push triggers; feature changes should be validated through PR events. Base audit branch pushes and manual dispatch remain enabled. Feature workflow commit `8e8438abd198109741759b63d8f4d0f851e65c1e`; base workflow commit `61c757e6d26f7dd577e58d63400cd5b4fe6a992c`.
- Updated environment guide at commit `7664adf98b8c4d3da75769af71bbad9c3fd1b6d4`.
- PR #9 latest head is `7664adf98b8c4d3da75769af71bbad9c3fd1b6d4`, still draft/unmerged. Latest base-branch workflow run ID `52282968536` was pending when checked. The previous failure is diagnosed and source fix is committed, but the fix has NOT yet passed CI. No IPA built/device tested from this head.
- Next: wait for base workflow run `52282968536`, then inspect a PR run against the latest head and fix remaining failures. Specifically verify SwiftPM accepts the committed lockfile and that manual framework build links ZIP preflight sources. Do not build an IPA before latest-head CI passes.


## Parallel build-integrity and test hardening (2026-12-28, continued)
- Added a CI step on both `feature/bemod-package-import-20261228` and `audit/installable-mod-packages-20261228` to run `unzip -t` on all three framework ZIPs, generate `SHA256SUMS.txt`, write `BUILD-PROVENANCE.json` with the source commit/workflow run ID/attempt and archive hashes, verify the checksums, and upload a short-lived provenance artifact. The provenance JSON newline encoding was reviewed and corrected before proceeding.
- Updated `docs/DEVELOPMENT_ENVIRONMENT.md` so the iPhone packaging lane requires matching run ID/commit and checksum verification before using the three framework artifacts.
- During regression-test review, found that the path-traversal test used double-escaped Swift interpolation, meaning the test did not actually interpolate the generated sibling directory name. Corrected the test to construct the actual unique outside directory and pass its real name in the `../` traversal attempt. Commit: `e5437e748390bdf8cc8bd9934f2af55f76438436`.
- These are source/workflow changes only. The previously observed PR #9 run was still building the older `7664adf` head when checked; it does not validate the new workflow integrity step or corrected test. The latest PR run attempt was cancelled while the workflow concurrency queue was active, and the base-branch push run was pending. Recheck Actions and obtain a green run for the final head before any IPA build.
- PR #9 remains draft and unmerged. No IPA has been built from the package-import branch; the existing test4 device milestone remains the only confirmed device validation.


## Latest parallel-work state (2026-12-28, 20:16 JST)
- PR #9 remains open/draft/unmerged; latest head is `656feb16af4c015f92340f0f281a1f2ae8ae2cbf` on `feature/bemod-package-import-20261228`. PR body was refreshed to distinguish the old in-progress run from the pending latest-head run.
- Latest-head PR Actions run ID `52283430418` is pending and has not created jobs yet. Older run `52282987696` is still in progress at `Run full Swift package tests`, targeting old head `7664adf98b8c4d3da75769af71bbad9c3fd1b6d4`; it cannot validate newer workflow/test changes. Do not build an IPA until a successful run validates the current head.
- Latest feature workflow includes archive ZIP tests, SHA-256 manifest, JSON build provenance (commit/run ID/attempt), and separate provenance artifact upload. The matching base audit workflow has also been updated. The guide now requires checksum/provenance verification before IPA packaging.
- Corrected path traversal test commit `e5437e748390bdf8cc8bd9934f2af55f76438436` is included in current head. This test now interpolates the actual generated sibling path rather than a literal backslash sequence.


## CI linker diagnosis and package-store regression work (2026-12-28, continued)
- Retrieved the completed failure log for Actions run `52282987696` (old PR head `7664adf98b8c`). `swift test` passed, the IPA packager Python syntax check passed, and the shared Bootstrap framework built and packaged successfully. The manual BedrockModMenu link then failed with `ld: framework 'Compression' not found`.
- Added an explicit iPhoneOS SDK system-framework search path (`-F "$SDK/System/Library/Frameworks"`) to the manual Swift compile/link invocations on both the feature branch and base audit branch. Feature commit: `91a26366317c9a26896d7f453b3a66abb43f919d`; base workflow commit: `f1aa80a00fe03f8febb61cb8fae507878d3dbaf4`. This is a targeted source/workflow fix but has not yet been confirmed by a successful CI rerun.
- Added deferred cleanup for `.incoming-<UUID>` package-store staging directories so a failure between archive extraction and final versioned move cannot leave hidden orphaned package data. Commit: `d42a1edff48f7dd49716ba0737b5b3a9dff0a685`.
- Added `testArchiveStoreInstallAndDuplicateCleanup` to exercise the public ZIP-backed package-store install path, package discovery, duplicate rejection, and absence of leftover `.incoming` directories. Commit: `b8647368437561ccaa58ff3d9fbc4d267c458392`.
- Latest PR #9 head at this note: `91a26366317c9a26896d7f453b3a66abb43f919d`. PR remains draft/unmerged. An older PR run for head `b86473684375` was in progress at `swift test`; the base workflow push run for `f1aa80a00fe0` was pending. Wait for a PR run that includes the linker-path fix and the new package-store test. No IPA from PR #9 has been built or device-tested.

## Test assertion correction after latest CI failure (2026-12-28, 20:22 JST)
- PR #9 CI run `52283825383` (testing the earlier package-store regression-test commit) failed during `swift test`. The log confirms the iOS ModMenu source compilation completed, but a test assertion attempted `InstalledModPackage.id`, a nonexistent member.
- Corrected `Tests/BedrockModCoreTests/InstallableModPackageStoreTests.swift` to assert `store.installedPackages().map { $0.manifest.id }` instead.
- Fix committed on `feature/bemod-package-import-20261228` as `2c6dbcd913cd77e71340c40e95209cab48d7e8b9`.
- The next PR workflow run for this exact head has not yet appeared in the latest Actions listing. Base audit workflow run `52283889945` remains in progress. The assertion correction is committed but not yet CI-verified; keep PR #9 draft/unmerged and do not build an IPA until a green run validates the latest head.

## Latest-head CI progress (2026-12-28, 20:2x JST)
- PR #9 latest head is `2c6dbcd913cd77e71340c40e95209cab48d7e8b9`; run #52284531157 is a pull_request run for that exact SHA (run #124).
- Full Swift package tests passed, the on-device IPA packager syntax validation passed, and the shared Bootstrap framework build and packaging passed.
- At the latest poll, the IPA-embeddable BedrockModMenu framework build was in progress; subsequent invariant checks, HelloMod build, archive/provenance verification, and artifact uploads were still pending.
- The PR remains open, draft, and unmerged. Do not build an IPA or claim device validation until all latest-head CI steps pass and artifact provenance/checksums are verified.


## ModMenu linker search-path correction (2026-12-28)
- Latest-head CI run `52284531157` passed Swift tests, packager syntax validation, and Bootstrap build/package, but failed at final ModMenu linking with `ld: framework 'Compression' not found`.
- The final ModMenu `swiftc` command had two `-F` paths, with the iPhoneOS SDK frameworks path preceding the build-products path. Reordered them so `-F "$PRODUCTS"` comes first and `-F "$SDK/System/Library/Frameworks"` is last, ensuring the SDK Compression framework remains in the final framework search path.
- Workflow fix committed on the feature branch as `d18628f66ae1f9a5d5922c60a8d538c9949699fc`. This is a reasoned, targeted correction, not yet CI-verified; wait for a green run on the new exact head.
- PR #9 remains open/draft/unmerged; no IPA from this branch has been built.


## Revalidation after ModMenu linker path fix (2026-12-28)
- New PR workflow run #125, ID `52285405936`, targets exact head `d18628f66ae1f9a5d5922c60a8d538c9949699fc`.
- At latest poll, Apple toolchain confirmation passed and full Swift package tests were in progress. ModMenu framework link and later provenance/artifact checks had not run yet.
- Keep PR #9 draft/unmerged and do not build an IPA until this exact head has a successful complete CI run and matching artifacts/provenance are verified.


## Second linker-path correction (2026-12-28)
- PR run #125 (`d18628f`) passed Swift tests, packager syntax, and Bootstrap build/package but still failed ModMenu final link with `ld: framework 'Compression' not found`.
- Reordering `-F` alone did not fix it. Workflow now explicitly checks for `$SDK/System/Library/Frameworks/Compression.framework`, passes the SDK framework directory directly to ld using `-Xlinker -F -Xlinker`, and passes the SDK root via `-Xlinker -syslibroot -Xlinker`.
- The workflow source was checked after editing to confirm valid separate shell lines. Latest exact head is `9bac7fae43dfe44a1a3603b3fa2e54fcc01ea03e`. This is not yet CI-verified.
- PR #9 remains draft/unmerged. No IPA from this branch has been built.

## Third linker-driver correction and CI queue handling (2026-12-28)
- CI concurrency was changed to isolate runs by PR number/ref and cancel superseded runs only within that same PR/ref. This avoids a shared workflow concurrency group causing stale runs from other refs to block the current PR.
- The previous direct-ld -F option was not enough to guarantee the Swift driver itself resolves the SDK framework. The final ModMenu swiftc invocation now also receives normal driver option -F "$COMPRESSION_FRAMEWORKS", while retaining explicit ld search-path and sysroot flags.
- Latest workflow commit: 2e0ac6f6e1f9e4157e1bd1685c8dd3da3fe4c4a3.
- Latest run #129 (ID 52288160214) was queued at last poll. Earlier run #126 on SHA 33ad700... passed Swift package tests and IPA packager syntax, and was building Bootstrap; it does not validate the current workflow revision.
- PR #9 remains draft/unmerged. Do not package an IPA until the latest exact head completes all CI steps, and verify framework artifacts, SHA-256 checksums, and BUILD-PROVENANCE commit/run IDs. Device-side .bemod import/removal remains unverified.

## ModMenu CI diagnostic instrumentation (2026-12-28, continued)
- Latest PR #9 workflow run #130 (ID `52288160214`) targets commit `2e0ac6f6e1f9e4157e1bd1685c8dd3da3fe4c4a3`. Swift package tests, packager syntax validation, Bootstrap build, and Bootstrap ZIP packaging passed. The ModMenu framework build step failed; all later invariant, HelloMod, provenance, and artifact steps were skipped.
- The downloaded job log did not expose a compiler/linker diagnostic or identify the exact failing shell command; it ended with process exit code 1 after the ModMenu build step's script. Therefore do not claim the Compression linker issue is fixed or assign a specific root cause yet.
- Added explicit framework-path preflight checks, a Bash ERR trap with failing line/exit status, verbose Swift driver output (`swiftc -v`), and stage markers around the final ModMenu compile/link in commit `ab79d87da3c250c18e0ebc36bf1b39af01f9e325`.
- New PR #9 run #131 (ID `52295181960`) targets this exact head and was queued at the latest poll: https://github.com/370kanato/Bedrock-iOS-ModLauncher/actions/runs/52295181960
- PR #9 remains open/draft/unmerged. No IPA has been built from PR #9. Next: inspect run #131's diagnostic output and fix the exact failing command; only proceed to IPA after all build, invariant, artifact, provenance, and checksum checks pass.


## Product correction and expanded requirements (2026-12-29, user-confirmed)

The user explicitly corrected the project direction: stop drifting between side tasks and implement the agreed product in a straight line. The following are product requirements, not optional ideas:

1. **A real public MOD API / SDK**: the current `BIModAPI.h` is only a draft host lifecycle ABI (logging and limited host metadata/data-directory access). It is not a usable Minecraft gameplay API. Build a documented, versioned SDK with capability discovery, permissions, threading contracts, compatibility gates, developer guide, sample projects and tests. Do not label the API complete until real supported capabilities are implemented and verified against the exact Minecraft build.
2. **External MOD loading**: distinguish file placement/import from execution. The current PR #9 source describes a Files Incoming-folder path (`Documents/BedrockIOSMods/Incoming/`) and package validation/storage. That is not proof that third-party gameplay MODs can execute. Finish and device-test the Files workflow, then implement a supported runtime for the package type; do not imply arbitrary downloaded native Frameworks can be loaded on normal iOS. Native Framework MODs still require IPA embedding and signing.
3. **HelloMod must become a meaningful sample**: current HelloMod is diagnostic-only (logs lifecycle and writes diagnostics.log). Extend it as the first real SDK sample when safe verified APIs exist, demonstrating useful user-visible behavior and the corresponding API. Until then, call it a lifecycle diagnostic sample, not a functional gameplay MOD.
4. **Real update functionality**: current release verification, compatibility, journal and rollback components are foundations/design/source components, not a complete end-user updater. Implement update-feed retrieval, trusted-key provisioning/rotation, safe download/staging, UI, changelog, compatibility/permission review, apply/restart, health check and rollback. Clearly separate MOD/package updates from host IPA updates; host IPA updates require signing/reinstallation and must not be described as silent self-update.
5. **Navigation / Settings**: Mod Menu should have a left-side navigation area with at least `Mods` and `Settings`. Settings should own practical configuration such as package folder/status, update behavior/channel, diagnostics/logs, and safety/permission controls. Keep the main MOD list focused and make the navigation usable on the target iPhone layout.
6. **Data pack support**: treat data packs as a first-class package type separate from executable MODs. Chosen BeMod archive extension: `.bedatapack`. Define a versioned manifest/schema and safe archive layout; support import via Files, validation, listing, enable/disable, dependency/conflict checks, update, removal, and rollback. Where feasible, accept compatible Minecraft Bedrock `.mcpack` / `.mcaddon` inputs through an explicit adapter/conversion path, but do not silently equate Java datapacks with Bedrock behavior/resource packs. Define supported semantics and runtime/application path before claiming execution. Keep data-only packs non-executable and sandboxed.

## Required implementation order / anti-drift rule

- First, reconcile the live code, PR and CI with this memo; maintain one canonical requirements checklist and mark each item as planned / source implemented / tests passed / CI passed / device verified.
- Finish the existing Files Incoming-folder workflow and prove it on device; this is import and storage only.
- Establish the actual package execution architecture and supported safe runtime (or a verified native game-adapter route) before claiming external gameplay MOD execution.
- Define and implement the SDK/API capability contract against a fingerprinted Minecraft build; make HelloMod the first meaningful sample of a genuinely supported capability.
- Implement the `.bedatapack` format and its safe management/application path as a separate data-only subsystem.
- Complete the update client and Settings/navigation UI, integrating only real working controls.
- Keep CI, IPA packaging, signing, installation and device behavior as separate evidence gates. Do not build an IPA merely to make visible progress; do not claim functionality based on source files, docs, passing unit tests or CI alone.
- Avoid adding speculative scaffolding that does not close an end-to-end requirement. Prioritize a small vertical slice that works on device, then expand.

## Audit snapshot for these requirements (2026-12-29)

- Live PR #9 head inspected: `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`; PR remains open/draft/unmerged.
- Actions run `52488929581` for that exact head completed successfully with all 17 workflow steps. This validates the CI build/tests/artifacts, not iPhone Files import, package runtime execution, public gameplay API, updater UX, Settings UI, or data packs.
- `include/BIModAPI.h` and `Sources/BedrockBootstrap/include/BIModAPI.h` explicitly describe a draft ABI. Available host calls are logging, currently-null game version, MOD data directory and host app version metadata. No player/world/entity/render/tick APIs are present.
- `Examples/HelloMod/HelloMod.c` is diagnostic-only: logs lifecycle and appends lifecycle events to its per-MOD diagnostics.log.
- `docs/UPDATE_ARCHITECTURE.md` describes a target design; PR body says feed retrieval, downloader orchestration, trusted-key provisioning/rotation, permission UI, WASM runtime, startup health checks and crash-safe data migration remain incomplete.
- `Sources/BedrockModMenu/ModMenuView.swift` remains a single Mods-oriented view with native MODs and stored package UI; no left-side Mods/Settings navigation was found in the inspected source.
- Implementation README describes Files Incoming-folder import as source implemented but not device verified. Do not call this complete until verified on the user's iPhone. Stored WASM/resource packages still do not execute.
- No data-pack format/runtime/management implementation was established by this audit.


## Automatic API / SDK evolution and compatibility updates (2026-12-29, user-confirmed)

The user additionally requires a mechanism that can automatically update API additions and related platform components over time, rather than requiring manual edits or rebuilding each MOD by hand.

Design requirements:
- Establish a versioned BeMod platform manifest describing host version, MOD API/ABI versions, SDK release, runtime version, supported capability IDs, Minecraft build fingerprints, minimum/maximum compatible versions, package schema versions, and cryptographic hashes/signatures.
- Provide an update service/client that periodically or on demand checks a trusted signed release feed, shows release notes and compatibility impact, downloads updates, verifies signatures/hashes, stages atomically, and rolls back on failed health checks.
- API additions must be capability-based and versioned. MODs declare required and optional capabilities plus version ranges. The loader resolves compatibility before enabling a MOD; unsupported capabilities must fail closed with a clear explanation rather than silently exposing unsafe functions.
- Keep SDK headers, generated API reference, templates, examples and compatibility metadata synchronized from a single canonical API schema where practical. New API releases should be discoverable and installable through the updater; developer-facing tooling should report deprecated/removed APIs and migration guidance.
- Distinguish update classes accurately:
  1. Data-only manifests, API metadata, documentation, templates and compatible interpreted runtime modules may be updated without rebuilding the host IPA if the installed host already supports them.
  2. A new native host API implementation, new native framework code, new entitlement or changed embedded framework requires a newly built and signed host IPA and SideStore/reinstall flow on normal iOS. Do not promise arbitrary silent native API updates.
  3. MOD packages and data packs have their own independent update channels and compatibility checks.
- Include update channels (stable/beta/developer), staged rollout, changelog, user-controlled auto-check/auto-download policy, metered/network safeguards, trusted-key rotation and revocation, rollback, and diagnostics.
- Do not let a downloaded API manifest grant capabilities by itself. Capabilities must be implemented and allowlisted by the installed host/runtime, with user-visible permissions where applicable.
- Add automated compatibility tests: old MOD against new host API, new MOD against older host, missing optional/required capabilities, schema migration, interrupted download, signature/hash failure, rollback, and migration/deprecation warnings.

Completion evidence must separately identify: API schema updated, SDK generated/released, update feed published, client downloaded/verified/applied it, compatibility tests passed, and device verified. A manifest or updater UI alone is not proof that native API functionality has been added.

## Files app package visibility and direct file management (2026-12-29, user-confirmed)

The user requires installed MOD package files to be directly visible in the iPhone Files app, with the ability to delete and organize those files there. This is a core platform foundation requirement, not merely a convenience.

Required behavior:
- Expose a stable, user-visible BeMod package directory through the iOS Files app (using the correct app document-sharing configuration and directory layout).
- Show installed MOD package files in Files, with clear package names and predictable locations; keep native host-embedded Framework MODs clearly distinguished because they are not ordinary removable package files.
- Allow the user to delete or organize package files directly in Files. BeMod must rescan/reconcile the package store when it next becomes active and accurately reflect externally deleted, moved, or changed packages.
- Handle external file changes safely: validate packages again, reject malformed/tampered files, detect missing dependencies/conflicts, clear stale activation state, and never leave a missing package marked active.
- Define whether the canonical store is directly exposed or whether a dedicated Files-visible import/export directory is reconciled into the private store. Choose and document one authoritative model; avoid duplicate copies and confusing state.
- Do not tell the user to use the in-app file picker as a substitute; the user has already said that flow did not work and specifically wants ordinary Files app operations.
- Evidence gates: source implementation, Info.plist/document-sharing configuration inspection, automated reconciliation tests (delete/move/replace/corrupt/duplicate), CI build, and actual iPhone Files app verification must be recorded separately. Do not claim this works on device until verified.

## Minecraft host-version update compatibility (2026-12-29, user-confirmed)

The user requires BeMod to support Minecraft Bedrock itself being updated to newer versions. This is distinct from updating BeMod's own API/ABI/SDK/runtime, MOD packages, or data packs.

Required behavior:
- Detect/report the installed Minecraft host version and, where available, its build fingerprint. Do not rely on a version string alone when a stronger build identity is available.
- Maintain a compatibility matrix mapping Minecraft build fingerprints/ranges to BeMod host/loader versions, API/ABI levels, runtime versions, and each MOD/data-pack package's declared compatibility.
- On Minecraft update, re-evaluate compatibility before loading or enabling any MOD. Unsupported or unknown host builds must fail closed: disable incompatible capabilities/MODs safely and explain why, rather than attempting unverified hooks.
- Provide a clear update flow for BeMod components that need to change because Minecraft changed: signed compatibility metadata/feed, release notes, staged downloads, integrity/signature checks, and rollback where the installed host supports it.
- Separate what can update as data/metadata or compatible interpreted runtime content from changes requiring native framework code. A native loader/API/adapter change embedded in the Minecraft host app requires rebuilding, signing, and reinstalling the IPA; do not promise silent native self-updates.
- After a Minecraft update, run compatibility/health checks and reconcile package state, preserving user data and offering recovery guidance if a MOD is no longer compatible.
- Test old MOD/new Minecraft, new MOD/old Minecraft, unknown Minecraft build, interrupted/invalid compatibility feed, failed migration, and rollback scenarios.

Evidence must separately record version detection, compatibility decision correctness, safe disable/fail-closed behavior, update application, rollback, and actual iPhone verification. A version label or compatibility table alone is not proof of runtime support.

## Canonical product plan and optimization baseline (2026-12-29, consolidated)

This section consolidates the product requirements into one implementation and evidence plan. It does not claim that the planned UI, runtime, optimizations, or integrations have already been implemented.

### Product objective

BeMod is intended to become a reliable, distributable iOS Minecraft Bedrock MOD platform for ordinary users and third-party MOD developers. The goal is broader than proving one diagnostic MOD: users should be able to manage compatible MODs and data packs, while developers should have a documented and versioned SDK/API with safe, verified capabilities.

### Required app shell and navigation

- The Mod Menu must have a persistent left-side navigation rail/sidebar with at least two first-class destinations: **Mods** and **Settings**.
- The right/main content area changes when the selected destination changes. The navigation must remain usable on the target iPhone screen; adapt width/collapse behavior for compact layouts without removing either destination.
- Mods is the management workspace: native MODs, external packages, search/filter, details, status, compatibility, dependencies/conflicts, permissions, install/update/enable/disable/remove and diagnostics.
- Settings is a real functional screen, not a placeholder. It must include:
  - General/UI preferences.
  - Package directory and Files visibility/status.
  - Update checks, auto-download policy, network safeguards, and Stable/Beta/Developer channel.
  - Minecraft host version/build fingerprint and BeMod/API/runtime compatibility.
  - Permission and safety controls.
  - Logs, diagnostics, exportable support information and recovery tools.
  - Cache/storage management and backup/restore where supported.
  - Installed host, loader, API/ABI, SDK metadata and runtime versions.
- Persist settings with versioned defaults/migration and make each visible control affect the relevant subsystem. Do not expose nonfunctional switches.
- Existing source audit at branch head 07191a51: ModMenuView.swift is still a single Mods-oriented screen; no left-side Mods/Settings navigation or functional Settings screen is implemented. This is a required UI task, not completed work.

### Full product subsystems

1. **Host and native loader**
   - Preserve the currently verified Minecraft launch and built-in Mod Menu behavior.
   - Keep native Framework MODs embedded in the signed IPA. Never represent arbitrary downloaded native Mach-O/Framework code as an ordinary external install.
   - Harden lifecycle, load ordering, error isolation, thread boundaries, logging, compatibility and rollback.
2. **External .bemod packages**
   - Versioned manifest, safe ZIP preflight/extraction, path/symlink/size checks, hashes/signatures, ID/version validation, dependencies/conflicts, host/API/runtime compatibility and permissions.
   - Package storage/validation/import is distinct from execution. Implement and integrate a supported WASM runtime before claiming external executable MOD support.
   - Desired next-launch activation state must remain distinct from runtime-active state. Never label a stored WASM package as running.
3. **Files app integration**
   - Expose a stable canonical package location through iOS Files using verified Info.plist/document-sharing settings and a documented directory model.
   - User must be able to add, delete, move and organize package files in the ordinary Files app. Reconcile external changes on app activation/rescan; revalidate files and clear stale activation for missing/corrupt/incompatible packages.
   - Decide and document one authoritative storage model (directly exposed canonical store or a Files-visible incoming/export directory reconciled with private storage); avoid duplicate/confusing copies.
   - Test external delete, move, replace, corrupt, duplicate and interrupted import. Picker UI alone does not satisfy this requirement.
4. **Runtime and security**
   - Select and integrate a maintained WASM runtime compatible with the iOS deployment target and build pipeline.
   - Restrict host imports to allowlisted, versioned capabilities; no unrestricted WASI filesystem/network by default.
   - Implement permission checks, resource/time limits, safe game-thread scheduling, lifecycle, failure isolation and compatibility rejection.
5. **Minecraft API and SDK**
   - Fingerprint supported Minecraft builds and implement a build-specific game adapter.
   - Define a canonical versioned capability schema, API/ABI negotiation, required/optional capability handling, permissions, thread contracts, errors and lifecycle.
   - Generate/synchronize headers, docs, templates, sample MODs and tests from canonical schema where practical.
   - Current BIModAPI.h is a draft lifecycle ABI only; it has no verified player/world/entity/tick/render/gameplay API. Do not advertise those capabilities before implementation and device verification.
   - Turn HelloMod from lifecycle diagnostic into the first useful user-visible SDK example once a safe capability exists.
6. **Data packs**
   - Keep .bedatapack separate from executable .bemod packages. Define schema, validation, storage, dependency/conflict, enable/disable, update, remove and rollback.
   - Define the Bedrock application path and supported semantics. Treat .mcpack/.mcaddon as explicit adapters only after compatibility is demonstrated; do not equate Java datapacks with Bedrock packs.
7. **Updates**
   - Build a real client around a trusted signed feed: key provisioning/rotation/revocation, release notes, compatibility/permission review, bounded download, hash/signature checks, staging, atomic apply, health check, rollback and diagnostics.
   - Support stable/beta/developer channels and user-controlled automatic checks/downloads with network safeguards.
   - Keep package, data pack, compatible interpreted runtime/metadata, SDK tooling and host IPA updates distinct. Native host/API/framework changes require a new signed IPA and reinstall; do not promise silent native self-update.
   - Minecraft itself can update independently: detect build fingerprint, re-evaluate every MOD/data pack, fail closed on unknown/unsupported builds, explain incompatibility, and recover safely.
8. **Developer/distribution experience**
   - Provide SDK documentation, sample projects, validation/lint/package tools, compatibility reports, migration/deprecation guidance and release process.
   - Make the workflow approachable for beginners and keep the package format/tooling reproducible.

### Optimization is a cross-cutting requirement

Optimization must be performed alongside feature work, not postponed until the end. Measure before/after where practical and avoid speculative micro-optimizations.

- **Startup and UI responsiveness:** avoid blocking the main/game thread; lazy-load nonessential views; move archive work, validation, discovery and expensive I/O off the UI thread; avoid repeated scans; keep navigation and list interactions responsive.
- **Runtime performance:** budget per-frame work; schedule game-thread operations safely; avoid unnecessary allocations, copies, polling and redundant callbacks; batch events; profile CPU and frame-time impact of MODs.
- **Memory:** bound caches and queues; release resources on disable/unload; detect retained objects/leaks; limit MOD memory and runtime resources; handle low-memory warnings.
- **Storage and I/O:** incremental/differential scans, metadata caching with invalidation, bounded archive processing, atomic writes, safe cleanup, and no duplicate package copies.
- **Reliability:** isolate MOD failures, recover interrupted installs/updates, prevent stale activation, protect user data, and provide actionable diagnostics.
- **Battery/network:** avoid frequent background polling, support manual checks and user-controlled intervals, use conditional/delta downloads where feasible, respect metered/low-power conditions.
- **Build/CI:** deterministic dependency resolution, pinned build actions, artifact provenance/checksums, focused tests, avoid unnecessary CI runs, and keep IPA packaging separate from source/CI validation.
- **UI quality:** compact iPhone layout, accessible controls, stable navigation, clear loading/empty/error states, and no expensive work during view rendering.

### Canonical status vocabulary

Every requirement must be tracked independently with one of these evidence states:
- **Planned** — agreed requirement/design, no implementation evidence.
- **Source implemented** — code exists, but execution/test is not established.
- **Tests passed** — relevant automated tests passed.
- **CI passed** — exact commit passed the relevant complete workflow.
- **Device verified** — exact behavior was confirmed on the user's iPhone.
- **Blocked / needs audit** — known issue, missing evidence, or unresolved design decision.

Do not promote a status because a nearby commit, old CI run, source comment, UI label, or unrelated device milestone exists.

### Reconciled snapshot at 2026-12-29 19:04 JST

- Implementation repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Memo repository: https://github.com/370kanato/Chatgpt-memo
- Active feature branch: feature/bemod-package-import-20261228
- PR #9: open, draft, unmerged; head 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc; base audit/installable-mod-packages-20261228.
- Actions run 52488929581 for that exact head: completed success. The build job's 17 substantive steps (toolchain, Swift tests, packager syntax, Bootstrap, ModMenu, invariants, HelloMod, provenance/checksums, artifacts and packaging inputs) succeeded. This is CI evidence only; it is not a new IPA build, signing, SideStore install, Files app test or runtime execution.
- Latest inspected ModMenuView.swift still contains a single Mods-oriented view and .fileImporter. It explicitly states WASM packages are stored/validated only and runtime execution is unavailable. No left navigation or Settings screen is present in that source.
- Latest inspected ModMenuOverlay.swift constructs the Mod Menu from the game window and package callbacks. Package discovery is dispatched off the UI task in the view; further profiling and thread-safety review are still required.
- Latest inspected InstallableModPackageStore.swift has a Packages root under Documents/BedrockIOSMods, plus Incoming and Imported folders. It scans/imports .bemod/.zip archives when installedPackages() runs and validates stored packages. Its comment assumes Files exposure when file sharing is enabled, but the project tree audit found no standalone tracked Info.plist; document-sharing configuration is likely generated/configured in project build settings and must be explicitly inspected. Actual iPhone Files visibility and direct user file operations remain unverified.
- Latest inspected BIModAPI.h remains explicitly draft ABI 1.1; logging, currently-null game-version callback, MOD data directory, host app version metadata and lifecycle registration only. No stable gameplay APIs.
- Update architecture remains partial: signed manifest verification, bounded artifact download, desired activation state, install/switch coordinator, rollback and recovery journal source components exist; feed retrieval, complete UI, WASM runtime, startup health checks and full end-to-end update flow remain incomplete.
- No established .bedatapack implementation was found in the audit.
- Device milestone remains: user previously installed a BeMod test IPA via SideStore, launched Minecraft, entered a world and confirmed the built-in Mod Menu showed Hello MOD active. This proves that particular embedded native diagnostic MOD/host path only; it does not prove external .bemod execution, Files app workflow or the new PR #9 package path on device.

### Implementation sequence and acceptance gates

A. **Reconcile/foundation**
- Keep this memo as the canonical requirements record and reconcile it against code/PR/CI before each substantial implementation slice.
- Inspect actual app build settings, entitlements, framework linking, deployment target, current source and test coverage.
- Freeze package/manifest/API boundaries only after tests and implementation evidence justify it.

B. **Complete Files workflow vertical slice**
- Choose the canonical storage model; configure and verify Files exposure; implement reliable rescan/reconciliation; add tests for external file mutations; verify with the user's iPhone Files app.
- Acceptance: add/delete/move/replace from Files and BeMod reflects correct validated state, including stale activation cleanup.

C. **Build the real left navigation and Settings**
- Implement persistent Mods/Settings sidebar and compact iPhone behavior.
- Wire real persisted settings to package storage, updates, diagnostics, permissions and compatibility.
- Acceptance: navigation works; settings survive relaunch and demonstrably change their subsystem behavior; accessibility and UI tests pass.

D. **Runtime**
- Choose/integrate WASM engine, define sandbox/host import policy and resource budgets; execute a minimal package end-to-end.
- Acceptance: valid sample runs, denied capability is blocked, invalid/incompatible package fails closed, runtime failure is isolated and recoverable; verify on device.

E. **API/SDK and useful sample**
- Implement the first real build-fingerprinted Minecraft capability, publish schema/headers/docs/sample/tests, then make HelloMod demonstrate it.
- Acceptance: compatibility negotiation and permission/thread rules tested, exact Minecraft build device-verified.

F. **Data packs**
- Implement .bedatapack as separate data-only subsystem and only verified Bedrock adapters.
- Acceptance: import, validation, application, enable/disable, update/remove/rollback and device behavior verified.

G. **Updater and Minecraft-version compatibility**
- Complete signed feed/client, settings, channels, rollback, host fingerprint compatibility checks and migration tests.
- Acceptance: signature/hash failures, unknown Minecraft build, interrupted update, migration failure and rollback all tested; device verified.

H. **Optimization and release hardening throughout**
- Profile launch, menu, package scans/import, runtime and representative MOD workloads; track CPU/frame time, memory, I/O, battery/network and failure recovery.
- Run focused unit/integration tests, exact-head CI, artifact/provenance/checksum checks, IPA assembly, signing, SideStore installation and device tests as separate gates.
- Do not call the foundation frozen or the product complete until the required gates have evidence.

### Immediate next actions

1. Audit project build settings and document-sharing configuration; determine the exact current Files visibility behavior rather than assuming it from the store comment.
2. Design the Mods/Settings navigation shell against the existing ModMenuView/Overlay and implement real settings persistence without breaking the current working Minecraft/HelloMod path.
3. In parallel, add focused tests and profile the package-store rescan/import path; avoid doing runtime/API scaffolding before the runtime decision and build-fingerprint contract are explicit.
4. Keep PR #9 draft/unmerged until review and the next end-to-end device slice justify integration. The passing CI run is not a reason by itself to merge or claim package runtime completion.

## Implementation progress: Settings navigation and Files reconciliation (2026-12-29)

User authorized implementation and explicitly prohibited any build until they personally authorize it. This work was committed only to a separate feature branch; no build, test command, IPA packaging, signing, installation, or PR creation was performed.

- Work branch: `feature/bemod-settings-files-optimization-20261229`
- Base: `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`
- Latest branch head: `378da2a0086b11c41f42fe297ee82175939a6830`
- Branch is 6 commits ahead of the base and 0 behind at this checkpoint.
- No new push-triggered workflow run was found for the latest commit. The existing build workflow only pushes on `audit/**`; this feature branch is outside that trigger. Do not open a PR targeting an `audit/**` branch without the user's explicit build permission because pull_request would trigger CI builds.

### Source changes committed

1. `Sources/BedrockModMenu/ModMenuView.swift`
   - Added persistent left-side navigation with Mods and Settings destinations.
   - Added a real Settings list with two persisted preferences using `@AppStorage`: advanced diagnostics visibility and package-removal confirmation.
   - Settings shows installed package, Incoming and Imported directory paths; update/runtime/API states are explicitly marked unavailable or not yet connected rather than presented as implemented.
   - Added manual package refresh.
   - Added package rescan on app scene becoming active, to detect changes made after switching to Files.
   - Prevented overlapping package-load operations and kept archive work off the UI thread via the existing detached utility task.
   - Preserved package import/remove and native MOD selection callbacks.
   - Kept UI components compatible with the declared iOS 15 minimum (did not use iOS 16-only LabeledContent).
2. `Sources/BedrockModCore/InstallableModPackageActivationStore.swift`
   - Added atomic, lock-protected `reconcileInstalledPackages`, which removes desired next-launch activation records not present in the freshly inspected installed-package set.
3. `Sources/BedrockModMenu/ModMenuOverlay.swift`
   - After package discovery, builds the set of valid installed ID/version references and reconciles desired activation. External Files deletion, move, corruption or version change therefore clears stale activation when the list is refreshed.
4. `Tests/BedrockModCoreTests/InstallableModPackageActivationStoreTests.swift`
   - Added tests for missing package cleanup and package-version change cleanup. Tests have been authored but not executed due the user's no-build instruction.

### Files visibility audit

- Inspected `tools/prepare_minecraft_ipa_dual.py`: the IPA packager already writes `UIFileSharingEnabled = true` and `LSSupportsOpeningDocumentsInPlace = true` into the main Minecraft app Info.plist and validates both keys in the output archive.
- The store's canonical package directory is `Documents/BedrockIOSMods/Packages`; the incoming drop folder is `Documents/BedrockIOSMods/Incoming`; successfully imported archives move to `Documents/BedrockIOSMods/Imported`.
- This is source/packager-level evidence only. Actual visibility and direct add/delete/move operations in Files on the user's installed iPhone remain unverified.
- Reconciliation is triggered when ModMenu package discovery runs (initial load, manual refresh, and app scene returning active). It is not a continuously running filesystem watcher.

### Evidence and remaining caveats

- No compilation or tests were run. Source changes are not yet build-validated.
- No new GitHub Actions build was triggered or started.
- No IPA was created, signed, installed or tested.
- Existing verified Minecraft + embedded HelloMod milestone is unchanged.
- PR #9 remains open/draft/unmerged and was not modified by this branch.
- The left navigation and Settings UI are source implemented, not yet test-passed or device-verified.
- Files reconciliation is source implemented and has two new test cases, but test results are pending user's build/test authorization.
- The Settings update section intentionally reports that the signed update feed is not connected; no fake update controls were added.
- The external WASM runtime, executable .bemod support, full Minecraft gameplay API, .bedatapack subsystem and complete updater remain unimplemented.


## Session update: Mods UI, Settings and transaction safety (2026-12-29)

This entry supersedes earlier progress snapshots for the implementation branch below. The assistant read this project memo before continuing work and wrote this update after the source/documentation changes.

### Current implementation branch checkpoint

- Repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Branch: feature/bemod-settings-files-optimization-20261229
- Latest head: 0696ec90e0b0b1a3b3e5dad3447ee35b6db88911
- Base: 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc
- Compare result: 20 commits ahead, 0 behind.
- No PR was created or modified.
- GitHub Actions lookup for latest head returned no push or pull_request workflow runs. No build/test workflow was started.
- User's explicit restriction remains: do not run tests, build, package/sign IPA, install, or trigger build workflows until the user explicitly authorizes it.

### Mods screen and Settings source changes

- Reworked native MOD and installable package rows into clearer card-like layouts with status icon/pill, readable name/version, optional ID, and more consistent spacing.
- Added a "Your MODs" summary header with Active / Inactive / Failed count tiles.
- Added persisted Settings controls:
  - Appearance: System / Light / Dark.
  - Compact MOD cards.
  - Show/hide MOD identifiers.
  - Show/hide advanced diagnostics.
  - Confirm before package removal.
  - Manual package-folder rescan.
- Added diagnostic separation for package scan failures vs other package operation errors.
- Settings still shows canonical Packages / Incoming / Imported paths and explicit unavailable states for updater, WASM runtime, and Minecraft Game API. No fake update/runtime toggles were introduced.
- All UI changes are source-only; compiler and iPhone layout/accessibility behavior have not been validated.

### Package transaction hardening

- Added InstallableModPackageUpdateCoordinator.removeAndDeactivate, which serializes desired activation cleanup and package deletion under the same process-wide transaction lock used by install/activate.
- Routed ModMenu package removal through this coordinator API.
- Added InstallableModPackageUpdateCoordinator.reconcileActivation to serialize package activation reconciliation with install/remove operations.
- Routed ModMenu package discovery reconciliation through the coordinator.
- Added a regression test source testRemoveAndDeactivateSerializesRemovalAndClearsDesiredActivation. It has not been executed.
- Existing reconciliation tests for missing package and version mismatch remain unexecuted due to the no-test instruction.

### Documentation reconciliation

- Added docs/ENGINEERING_STATUS.md with evidence-separated status for all eight workstreams:
  1. Foundation/native loader
  2. Package format/management
  3. Files app workflow
  4. WASM runtime/sandbox
  5. Minecraft API/SDK
  6. Data packs
  7. Updates/compatibility
  8. Developer experience/distribution/optimization
- Updated docs/MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md to correct the canonical storage location to Documents/BedrockIOSMods and document Packages/Incoming/Imported/State.
- Updated docs/DEVELOPER_GUIDE.md for the previously user-verified embedded HelloMod milestone and current .bemod storage/import behavior.
- Updated docs/MOD_MENU_DESIGN.md to remove stale claims that the built-in menu does not exist, while clearly limiting device evidence to the tested baseline build.
- Updated docs/FOUNDATION_FREEZE_CHECKLIST.md with this branch's source-only progress and no-build/no-test status.
- Files packager source inspection confirms UIFileSharingEnabled=true and LSSupportsOpeningDocumentsInPlace=true are set and validated on the main Minecraft app Info.plist. Actual Files app direct add/move/delete/replace remains device-unverified.

### Evidence and remaining work

- No tests or compiler checks have been run on this branch.
- No build, IPA packaging, signing, installation, or device validation was performed.
- No measured performance claims are made. Package scanning/import remains on detached utility/user-initiated tasks; profiling and incremental scan/cache work remain open.
- .bemod packages are inspected/stored and desired activation can be persisted, but WASM is not executed.
- .bedatapack is not implemented.
- Native ABI remains draft 1.1; game-version callback is unavailable and no stable gameplay APIs exist.
- Signed release-manifest verification, bounded artifact downloader, compatibility models, package transaction journal/recovery components exist, but complete feed client, update UI, startup health check, key lifecycle, and end-to-end update are incomplete.
- Actual Files app behavior, full UI layout/accessibility, new transaction test, and iOS 15 compiler compatibility still need validation after the user authorizes tests/build.

### Standing collaboration rule

At the start of each substantial BeMod work session, read this memo and reconcile it with the current implementation branch. After each work session, append factual source changes, commit/head, tests/build status, verified behavior, and remaining gaps to this memo. Never record an unrun test/build as passed or treat a source change as device-verified.


## Continued engineering update: serialized recovery and Settings maintenance (2026-12-29)

The assistant re-read this memo at the start of this continuation and reconciled it against the feature branch before editing.

### Latest implementation checkpoint

- Repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Branch: feature/bemod-settings-files-optimization-20261229
- Latest head at this checkpoint: 6575416d6cb94ba84a90727c13a1bca8178a5e65
- No PR was created or changed.
- No build, test, CI workflow, IPA package/sign, or device install was performed. The user's no-build/no-test authorization boundary remains active.

### Additional source changes

- Added coordinator-level \`recoverIfNeeded\` and routed ModMenu startup journal recovery through it, so recovery is serialized under the same process-wide transaction lock as package install/remove.
- Wrapped activation rollback in that same transaction lock.
- Updated the legacy journal recovery regression test to call the coordinator entry point rather than bypassing it.
- Hardened ModMenu package UI sequencing: import is disabled during package scans, package removal is disabled during scans, and successful/failed import or removal is followed by a fresh package scan so the UI reconciles against disk state.
- Expanded Settings with a reset-display-preferences action (confirmation required), app version/build metadata, and the State directory path. Existing settings remain persisted and connected to actual UI behavior.
- Updated docs/ENGINEERING_STATUS.md to reflect these changes.

### Static source review observations

- Coordinator lock order is transaction lock then package-store recursive filesystem lock, then activation/journal store locks. The package store releases its filesystem lock before entering the incoming-import coordinator path, avoiding the obvious filesystem-lock/transaction-lock inversion in that path.
- Activation configuration writes use atomic Data writes and restrictive file permissions.
- These are source-level observations only, not race-tested or compiler-validated findings.

### Outstanding validation

- The SwiftUI view has not been compiled; iOS 15 API compatibility, the alert/confirmation dialog interaction, accessibility, and actual iPhone layout remain unverified.
- The new coordinator recovery and UI sequencing changes have not been exercised by tests.
- Files app direct folder operations remain unverified on the installed iPhone.
- Profiling, incremental package scan/cache, full WASM runtime, gameplay API/SDK, data packs, complete signed updater and device compatibility checks remain open.
- Do not build/test/CI/IPA/sign/install until the user explicitly authorizes it.


## Continued engineering work: package path hardening and visible scan recovery (2026-12-29)

The memo was re-read at the start of this work session. The user asked to continue all remaining engineering work without a time limit. The standing restriction remains: do not run tests, compiler/build commands, CI, IPA packaging/signing, or installation until the user explicitly authorizes those validation actions.

### Implementation branch checkpoint

- Repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Branch: feature/bemod-settings-files-optimization-20261229
- Latest head: f9979c8306c8c3e6e198fb69325211c22c4b8195
- Changes remain isolated on the feature branch; no PR was created or modified.
- No build, test, CI workflow, IPA, signing, install, or device validation was performed.

### Additional source changes

- Hardened InstallableModPackageStore.prepareRoot to validate the shared parent and create/check managed directories one level at a time, rather than recursively creating the package root through a possible symlinked BedrockIOSMods parent.
- Changed direct InstallableModPackageStore.install(archiveAt:) to use the same prepareRoot safety path as discovery/removal. This closes a source-level inconsistency where direct install previously had its own recursive root creation.
- InstallableModArchiveInstaller now rejects a symlinked extraction destination parent.
- Added testDirectInstallRejectsSymlinkedSharedRoot to InstallableModPackageStoreTests. This test source is unexecuted and is not evidence of a passing test.
- ModMenu shows package scan failures in the Mods screen with error detail and a retry action. Scan failures are now kept separate from import/remove action errors.
- Updated docs/ENGINEERING_STATUS.md with the source-only status and validation boundary.

### Static review notes

- ZIP central-directory preflight already applies archive byte/entry limits, rejects encrypted/unsupported ZIP entries and ZIP64, verifies local/central header agreement, and checks overlapping local record ranges with a sort-based pass.
- MOD archive preflight already rejects symbolic links, traversal paths, exact/case-insensitive collisions, file/directory collisions, excessive entry/file/total sizes and suspicious compression ratios before extraction.
- Package inspector validates manifest schema, identity, payload path/type, WASM header and rejects native Mach-O/framework payloads in installable packages.
- These are code inspection observations only. No fuzzing, performance profiling, compiler validation or test execution was performed.

### Remaining work

- Continue auditing activation/journal storage parent paths and archive extraction/recovery edge cases.
- Review import atomicity and recovery when moving Incoming archives to Imported fails or the app terminates mid-operation.
- Continue UI layout/accessibility/iOS 15 source review and improve diagnostic/export paths.
- Define a real WASM runtime and host API contract before integrating an engine; no runtime is currently selected or implemented.
- Continue native ABI/lifecycle, Minecraft build fingerprint, Game Adapter, data-pack, updater, SDK and performance work with evidence-separated status.
- Do not treat any new source-only change or unexecuted regression test as validated.


## Continued source audit: state-path and Unicode archive hardening (2026-12-29)

- Implementation branch: `feature/bemod-settings-files-optimization-20261229`.
- Latest source commit before the documentation/memo update: `a31ff64c1e7c0ffd51607668d6a18e379bc5a72e`.
- Added parent-by-parent State directory validation to activation-state and update-journal writes. Both now reject a symlinked State directory before creating or writing their JSON files.
- Added regression test source for symlinked activation-state and journal parents; neither test has been executed.
- Archive path collision checks now canonicalize Unicode (NFC) and apply locale-stable case folding, with a regression test source for composed/decomposed equivalent filenames. Test is unexecuted.
- Audited Incoming import behavior: invalid/unsupported archives remain in Incoming; successful and duplicate archives move to Imported. Per-file failure reasons are not yet surfaced in the Mods UI and remain an open diagnostics/UX issue.
- Updated `docs/ENGINEERING_STATUS.md` with these findings.
- No build, tests, CI, IPA packaging, signing, installation, or device validation was run. Do not treat the added test sources as passing evidence.


## Continued read-path audit: state and journal ancestor validation (2026-12-29)

- Implementation branch now includes source commit `3698544aefd086c4cc68250cf63281a710f1e43f` plus the engineering-status documentation update.
- Activation configuration and update-journal reads validate their parent State directory and immediate ancestor when present, rejecting symlink-based redirection before reading JSON.
- Added unexecuted regression test sources for both activation and journal reads through a symlinked State directory. Previous write-side symlink-parent tests remain unexecuted as well.
- No compiler validation, tests, build, CI, IPA, signing, installation, or device verification was performed.


## Continued journal cleanup audit (2026-12-29)

- Latest source commit: `6fe23b2c6fc1c7d27be2ef2b87e7d6f4ea4bd31d`.
- Journal `clear()` now validates the parent State directory and its immediate ancestor before validating or deleting the journal file. This closes a separate cleanup path that could otherwise follow a symlinked parent.
- Added an unexecuted regression test that attempts journal cleanup through a symlinked State directory and verifies the external journal remains present.
- Engineering status documentation updated. No compiler validation, tests, build, CI, IPA, signing, installation, or device verification was run.


## Continued Incoming archive diagnostics (2026-12-29)

- Re-read this memo before continuing and reconciled it with the implementation branch.
- Implementation branch: `feature/bemod-settings-files-optimization-20261229`.
- Added `IncomingModArchiveIssue` and `InstallableModPackageScanResult`; `installedPackagesWithImportReport()` now returns installed packages together with per-file Incoming import failures. Existing `installedPackages()` remains available and delegates to the report API.
- Wired the report through `ModMenuOverlay` into `ModMenuView`. The Mods screen now displays each affected filename and its localized failure reason and explains that invalid files remain in Incoming for inspection/removal through Files.
- Covered invalid archive reporting and preservation in the existing package-store regression test source. The test has not been run.
- Fixed another silent path: if moving a duplicate archive into Imported fails, the failure is now included in the report instead of being discarded. Failure to prepare Imported and non-regular/symlink archive entries are also surfaced.
- Source commits in this continuation: `baa48e778885daa189b0af5c24767dd5138e553f`, `fe1de21b2b222bd6e559239ee66caefc08e79c23`, `bf555e95297ebbd6775b111c7fbfb3dc206bb758`, `ad12c23233ce586b379b782494c8264bb37c7a01`, `c3732443e8d07ec5968191795a153a816ed4f956`, `241a98c1d6c0dd29e1a0c6901a439fba4f75c84b`, and `4978edff4ceaaa874e6ead93d2cf48a370d964af`; engineering-status documentation commit: `f7562e5bd04428ddea762f6740440a00d0f01440`.
- No build, compiler check, test, CI workflow, IPA packaging/signing, installation, or device validation was performed. User's explicit no-build/no-test restriction remains in force.
- Next audit: inspect interrupted Incoming import and archive move semantics, then review SwiftUI asynchronous scan/import/remove state races. Keep tests/build gated on explicit user authorization.


## Continued package scan sequencing review (2026-12-29)

- Further static review found a UI sequencing edge case: when app activation requested a package rescan during an already-running scan, the request could be dropped by the in-flight guard.
- Added `packageReloadRequested` to `ModMenuView`. A rescan request received during a scan is queued and retried after the current scan finishes, unless a package operation is still active. This is source-only and has not been concurrency-tested or compiled.
- Engineering status documentation commit: `c88d914c7e47f413df0ef17fc0f98c6da2cba373`.
- Latest implementation source commit at this point: `73fbf1c9a180bf483979eb3c70b3dc9c9fcfe5ae`; docs update commit: `c88d914c7e47f413df0ef17fc0f98c6da2cba373`.
- No tests, compiler/build, CI, IPA packaging/signing, installation, or device validation were performed. The user's no-build/no-test restriction remains active.


## User-requested unattended pre-build preparation (2026-12-29)

- User asked to continue all project tasks through the point immediately before starting a build, and to keep the GitHub memo updated because they would be away for about an hour.
- Re-read this memo at the start of the continuation. Implementation branch remains `feature/bemod-settings-files-optimization-20261229`.
- New source work after the prior Incoming diagnostics update:
  - Added LocalizedError conformance to package store, archive installer, package inspector, archive preflight, and ZIP central-directory preflight errors so the Mods UI can show the existing descriptive error messages as localized diagnostics.
  - Bounded Incoming issue rendering to the first 20 entries and added an explanatory note when more exist.
  - Coalesced queued refresh requests with the post-import/post-removal refresh.
  - Fixed a literal escaped newline in `ModMenuView.swift` discovered by re-fetching source. Re-fetched all touched files and confirmed no literal backslash-n sequences remained in the reviewed set.
  - Added safe cleanup of abandoned private package install directories (`.bemod-staging-*` and `.incoming-*`) during package-store preparation. Cleanup runs under the package filesystem lock, only removes direct-child real directories with those reserved prefixes, and leaves unrelated hidden items and symlink/non-directory entries untouched.
  - Added a regression test source covering abandoned private staging cleanup. Also retained invalid Incoming archive diagnostics/preservation regression coverage. No tests were executed.
- Inspected the workflow source list and confirmed the manual iOS ModMenu compile command includes `ModArchivePreflight.swift`, `ZIPCentralDirectoryPreflight.swift`, `InstallableModArchiveInstaller.swift`, and `InstallableModPackageStoreArchiveSupport.swift`. This is not evidence of a successful compile.
- Implementation branch head at source audit point: `bd6b97ba6fbde7cbaa0645943252102ac161511e` (75 commits ahead, 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`). The two implementation documentation commits from this continuation are `ff62050beb62e8473a55c418d03b72a3000acd54` and `6236e03260c5826fe24959479442a7c006e613a7`.
- No build, test, compiler invocation, workflow run, CI, framework build, IPA packaging/signing, install, or device validation was performed. The user asked to stop before build and previous explicit restrictions on test/build execution remain in force.
- Next source-only tasks: audit update journal edge cases and package removal/activation consistency; inspect SwiftUI async state sequencing and Settings behavior; inspect API/SDK docs against actual implemented code; reconcile the freeze checklist without falsely marking gates complete. Stop at the build boundary and report exact blockers.


## Continued recovery and Settings source audit (2026-12-29)

- Reviewed activation store semantics: one enabled version per MOD ID is enforced; disabling removes the exact package reference; reconciliation removes desired activation entries not present in the freshly inspected package set.
- Reviewed update journal recovery: pending transactions restore the previous activation set; newly installed packages are removed only when the journal has recorded ownership; committed transactions with missing package files restore previous activation state. Journal corruption/path validation errors fail closed and are surfaced through the existing recovery-error path.
- Reviewed coordinator lock order and the Incoming import lock. The inspected operations acquire transaction lock before package filesystem lock and then activation/journal locks; Incoming import lock is acquired before coordinator entry, and no reverse Incoming-lock acquisition was found in the reviewed paths.
- Reviewed Settings wiring: appearance, compact card layout, identifier visibility, advanced diagnostics, removal confirmation, folder path display, manual rescan, reset, app/build metadata, and explicit not-yet-available updater/WASM/Game API status. No nonfunctional toggle was found in this section.
- Source-only; no runtime concurrency tests, compiler checks, tests, build, Actions, IPA packaging/signing, install, or device validation.
- Implementation documentation commits: `0d13e578f58467a0cafacda03ccb8074ffa3fb15`, `808eafea72378aed8306c8910dc1df491861f300`.


## Activation reconciliation race fix (2026-12-29)

- Static review found a race where ModMenu scanned packages, then separately acquired the coordinator transaction lock to reconcile activation. A concurrent install between those operations could be missing from the stale scan result and have its newly enabled reference removed.
- Added `InstallableModPackageStore.installedPackageReferencesWithoutIncomingImport()` and factored installed-package discovery into a shared unlocked helper.
- Added `InstallableModPackageUpdateCoordinator.reconcileActivation(packageStore:activationStore:)`, which holds the transaction lock and package filesystem lock while re-reading the canonical package store and reconciling activation. The no-Incoming-import behavior avoids re-entering the coordinator while its transaction lock is held.
- Updated `ModMenuOverlay` to use the fresh locked reconciliation overload. Existing set-based reconciliation API remains available.
- Added unexecuted test source simulating external Files-app removal while activation state is stale and verifying reconciliation does not consume a pending Incoming file.
- Improved abandoned staging cleanup: only direct-child reserved `.bemod-staging-*` / `.incoming-*` directories older than 24 hours are removed. Fresh directories are preserved to avoid interfering with an active direct installer operation. Regression test source now checks stale cleanup, unrelated hidden directory preservation, and fresh staging preservation.
- Latest source commit before documentation: `c50d6d617012d56ce5cf2e45d7b7a109847ce2e1`; implementation documentation commits: `fd19ae4914916f5de81ab4809e82838582aa5e55` and `6816c43279badab44779ede7c8ea59471c13becc`.
- No tests/compiler/build/CI/IPA/sign/install/device validation was performed. Stop at the pre-build boundary as requested.


## Final source-only pre-build handoff checkpoint (2026-12-29)

- Added stronger test source for the transaction-locked activation reconciliation path: retain activation for a package currently present, clear it after simulated external Files-app removal, and leave a pending Incoming archive untouched.
- Latest implementation branch head at this checkpoint: `6545c550a073ab8a95665cae8a918d9244a7c629` (90 commits ahead, 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`).
- Re-fetched the main touched source/test files and checked text-level brace balance, absence of literal escaped-newline sequences, and localized error witness placement. These checks are not a Swift parser/compiler run.
- Updated engineering status and foundation freeze checklist to make pre-build blockers explicit. Gate 0–7 remain open.
- Remaining major work before any claim of platform completion: compile/test the current branch after authorization; verify Files app folder visibility and import/remove behavior on the iPhone; validate the latest embedded ModMenu/Bootstrap framework path; implement the WASM runtime and safe host capability enforcement; establish stable Minecraft build adapters/game APIs; complete trusted update feed, startup health check and rollback integration; complete SDK/CLI/API contract and compatibility testing.
- User's current instruction is to stop at the point before starting a build. No test, compiler, workflow, CI, framework build, IPA packaging/signing, install, or device validation has been run.
- Implementation documentation commits from this checkpoint: `88472c273f5d51b5f2e2786b435d72449350215a` and `4bee7a84c28859aa2af7ca4dfb3ba9bd13a10824`.


## Latest branch and memo verification (2026-12-29)

- Implementation branch head after documentation updates: `4bee7a84c28859aa2af7ca4dfb3ba9bd13a10824`.
- Compare against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 92 commits ahead, 0 behind.
- Re-fetched this memo from `main` after the latest updates and confirmed the pre-build checkpoint is present.
- Build boundary not crossed. No test, compile, workflow, CI, IPA, signing, install, or device operation was started.


## Continued pre-build handoff audit (2026-12-29, 20:02 JST)

- Re-read the project memo and rechecked implementation branch `feature/bemod-settings-files-optimization-20261229` against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 92 commits ahead, 0 behind at the time of review.
- Re-fetched current ModMenuView, ModMenuOverlay, InstallableModPackageStore, InstallableModPackageUpdateCoordinator, InstallableModPackageUpdateJournalStore, ENGINEERING_STATUS, FOUNDATION_FREEZE_CHECKLIST, UPDATE_ARCHITECTURE, API_CAPABILITY_REGISTRY, and PLATFORM_FOUNDATION.
- Static review covered scan/import/remove async sequencing, foreground rescan, startup journal recovery, transaction and filesystem lock ordering, journal ownership/recovery behavior, and documentation claims versus implemented APIs.
- The current ModMenu foreground path resets its one-shot load guard before rescan; requests during an in-flight scan are queued; import/remove completion performs a fresh scan. This remains a static review, not a concurrency test.
- Coordinator call paths reviewed serialize install/activate, remove/deactivate, fresh activation reconciliation, and journal recovery under the shared transaction lock and package-store filesystem lock. Incoming import serialization is separate and acquired before coordinator entry in the reviewed flow.
- No new source defect was confirmed in this pass; no speculative source edit was made. Static inspection does not prove Swift compilation, actor isolation, race freedom, UI behavior, or device filesystem behavior.
- The platform foundation is not complete/frozen. Remaining blockers include current-branch compile/test evidence, target-iPhone Files workflow validation, WASM runtime and capability/permission enforcement, stable Minecraft Game Adapter APIs, trusted update-feed integration, startup health checks, and complete SDK/CLI/API compatibility contract.
- No compiler, tests, CI/workflow, framework build, IPA packaging/signing, installation, or device validation was performed. The user's stop-before-build/test instruction remains active.


## Continued source-only security corrections (2026-12-29)

- Continued beyond the previous static review and made two concrete source hardening changes on `feature/bemod-settings-files-optimization-20261229`:
  - Artifact downloader no longer recursively creates a caller-provided staging directory. It requires an existing non-symlink immediate parent, creates only the final directory level, and validates the result. This is a defense-in-depth improvement, not a full proof against ancestor symlinks or filesystem races.
  - Signed release-manifest verification now bounds payload input to 1 MiB before Base64 decoding and checks decoded size, and rejects Ed25519 signatures whose length is not exactly 64 bytes.
- Added regression test source for oversized signed manifest payloads and malformed signature length, including the expected diagnostic. Tests remain unexecuted.
- Updated ENGINEERING_STATUS, FOUNDATION_FREEZE_CHECKLIST, and UPDATE_ARCHITECTURE to record the changes and remaining validation gate.
- No compiler, tests, CI/workflow, build, IPA packaging/signing, installation, or device validation was performed.


## Artifact staging regression tests added (2026-12-29)

- Added `Tests/BedrockModCoreTests/BeModArtifactDownloaderTests.swift` covering symlinked immediate-parent and final staging-directory rejection.
- Re-fetched downloader, verifier, and both release-security test files after edits. Source-level presence checks confirmed the staging path checks, 1 MiB manifest payload cap, 64-byte Ed25519 signature check, and added test cases.
- Confirmed from `Package.swift` that `Tests/BedrockModCoreTests` is the declared Swift Package Manager test target path; no package build or test discovery was run.
- Updated engineering status, foundation checklist, and update architecture notes. All tests remain unexecuted; no compiler, CI, build, IPA, signing, install, or device validation was performed.


## Manual Framework source-list correction (2026-12-29)

- Inspected `Package.swift` and `.github/workflows/build-hello-mod.yml`. The Swift Package target includes all BedrockModCore sources, but the manual iOS Framework `swiftc` source list omitted `BeModReleaseManifestVerifier.swift` and `BeModArtifactDownloader.swift`.
- Added both files to the explicit BedrockModCore Framework compile source list so the release security primitives are not omitted from that Framework assembly path.
- Inspected workflow triggers: push/PR runs are limited to `audit/**`; current feature branch is outside that filter. No workflow dispatch or execution occurred.
- This edit remains uncompiled. No tests, CI, framework build, IPA packaging/signing, installation, or device validation was performed.


## Latest pre-build checkpoint (2026-12-29)

- Latest implementation branch head: `f74f1e2fe62a49281b71e52b1257c6562fdb80a8`.
- Branch comparison against `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 109 commits ahead, 0 behind.
- Final source re-fetch checks confirmed the downloader, manifest verifier, both related test files, and the three updated engineering documents are present at the branch tip. Raw brace counts are balanced and no literal escaped-newline sequences were found in the reviewed Swift source/test files. This is text-level inspection only, not Swift parsing or compilation.
- Manual Framework source list was re-fetched and confirmed to include both release manifest verifier and artifact downloader. The workflow was not dispatched or executed.
- Project memo was updated and re-fetched after the latest changes. Latest memo commit is `a6ab6db9c3af79f0cf0d64410f55c9713467dce2`.
- Build/test boundary remains unchanged: no compiler, test execution, CI/workflow, Framework build, IPA packaging/signing, installation, or device validation was performed.
- Remaining work that cannot be honestly marked complete without further implementation inputs or runtime evidence: trusted release key provisioning/rotation and feed endpoint; download-to-install/update UI integration; WASM runtime and enforced permissions/capabilities; stable Minecraft build adapter/Game APIs; startup health checks; SDK/CLI; real iPhone Files workflow validation; and all compile/test/device proof.


## Continued pre-build cancellation and workflow hardening (2026-12-29)

- Re-read this memo and continued on implementation branch `feature/bemod-settings-files-optimization-20261229`.
- Updated `BeModArtifactDownloader` so Swift task cancellation and `URLError.cancelled` propagate as `CancellationError` rather than being misreported as a generic transport failure. The existing deferred cleanup removes incomplete staging files. This source change is uncompiled and untested.
- Pinned the direct `actions/checkout` and `actions/upload-artifact` references in `.github/workflows/one-shot-ipa-validation.yml` to full commit SHAs, matching the regular workflow.
- Ran direct-reference format audits on both workflows: 6/6 references in `build-hello-mod.yml` and 3/3 in `one-shot-ipa-validation.yml` were classified as full commit SHAs. This format-only check does not verify upstream commit provenance or transitive dependencies.
- Updated `docs/ENGINEERING_STATUS.md`, `docs/UPDATE_ARCHITECTURE.md`, and `docs/FOUNDATION_FREEZE_CHECKLIST.md` with the exact changes and limitations.
- Implementation branch comparison against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 114 commits ahead, 0 behind at this checkpoint. New implementation commits in this continuation: `1b17d0859a70f71d8314d6eec3e3bde1b7f217ad` (downloader cancellation), `86fd3063c3c0e2ae80ab8e9b51adbeb4b942b95` (workflow action pins), `e954d9aaa877a84adff595423d346cc81ed7bfdd`, `119a302420e901830db76778a3606e3a62062baa`, and `ccd314b4ac2c0e466423c654e869e8b417747a49` (engineering documentation).
- No compiler, tests, CI/workflow execution, framework build, IPA packaging/signing, install, or device validation was performed. The user's no-build/no-test restriction remains active. Foundation gates 0–7 remain open.


## Signed release-envelope allocation hardening (2026-12-29)

- Continued the pre-build security audit and found that the manifest payload was bounded before Base64 decoding, but the signature Base64 field was not independently bounded. Added a pre-decode maximum length for the 64-byte Ed25519 signature representation.
- Added regression test source for rejecting a very large signature field before decoding. The test has not been executed.
- Updated ENGINEERING_STATUS, UPDATE_ARCHITECTURE, and FOUNDATION_FREEZE_CHECKLIST to record the fix and its validation status.
- Implementation commits: `c182414ae5ce5ac1359cbb4e323ce5527681111b` (signature input bound), `1234a57c3b87f856e63de6553b1e9cf58f91e94c` (regression test), `b48ce8be5aa1849d0b1c0ae34d7b2d1a4c32fd85`, `51961eb6f6ac3dcab280c58ab634fca6e406ef56`, and `e9939bea414d40e4caf2befb4b00486039a43d36` (documentation).
- No compiler, tests, CI/workflow, framework build, IPA packaging/signing, install, or device validation was performed. Gate 0–7 remain open.


## Release verifier negative-test precision (2026-12-29)

- Tightened the malformed Ed25519 signature regression test to assert the exact `invalidSignature` error.
- Corrected the unknown-signing-key test fixture to provide a valid-length 64-byte signature so the verifier reaches the unknown-key check rather than stopping at the earlier signature-length guard.
- Updated engineering status, update architecture, and foundation checklist. Test source remains unexecuted; no compiler/build/CI/device validation.
- Implementation test commit: `041fa0e5d678b82d19a466449bf3d683af0bdd78`.


## Runtime foundations and developer tooling continuation (2026-12-29)

- Re-read this project memo and continued on `feature/bemod-settings-files-optimization-20261229`. The implementation branch is now 160 commits ahead and 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`.
- Added `BeModReleaseFeedClient`: HTTPS-only endpoint checks, no embedded credentials/fragments, 2 MiB streaming response cap, same-origin/same-port HTTPS final-response enforcement, cancellation propagation, and signed-envelope verification. Added source tests for endpoint and redirect policy. This is transport only; no production endpoint, trusted key ring, update UI, or download-to-install workflow.
- Added `ModPermissionID` and persistent deny-by-default `ModPermissionStore`. Native manifests can declare known `requestedPermissions`; installable v2 package permission IDs are allowlisted and unknown IDs rejected. Permission grants are stored separately with atomic writes, size cap, and symlink checks.
- Wired missing-grant rejection into native activation/load-plan planning and installable package install/activation. Files Incoming and file-picker import paths pass the persistent permission store. Added test source for grant/revoke, deny-by-default, symlink rejection, manifest validation, load-plan denial, and package-install denial. No tests were executed. This remains a coarse gate, not a sandbox: there is no consent/revocation UI or per-WASM-host-import enforcement, and native in-process Framework code is not sandboxed.
- Added a first `bemod-package inspect|validate <archive>` executable target. It uses the package store validation pipeline in a private temporary directory and prints a JSON report, without executing or activating packages. It has not been built or run.
- Researched WASM engine choices and added `docs/WASM_RUNTIME_DECISION.md`. Wasm3 lists iOS support but is in minimal-maintenance mode; WAMR's current supported-platform list does not include iOS; WasmKit requires Swift tools 6.3 and iOS 18 while this project remains Swift tools 5.9/iOS 15. No engine was added because the third-party MOD runtime is a security boundary and no candidate currently meets the project's compatibility/maintenance gates without a deliberate toolchain/platform decision.
- No fabricated Minecraft Game API was added. Existing IPA/Mach-O inspection can expose arm64 LC_UUID, but no exact target executable fingerprint, verified symbols/threading, or reversible iOS game adapter proof has been established.
- No persistent runtime crash health monitor/automatic post-crash quarantine is implemented. Existing update journal recovery covers interrupted package transactions; Bootstrap's synchronous startup load path rolls back callback failures, but it does not yet detect a process crash after a MOD has loaded.
- Files document-sharing flags and Incoming-folder import code remain implemented, but actual Files app visibility and add/move/delete/import behavior on the installed iPhone remain unverified.
- Updated Package.swift, manual Framework source list, Settings status text, developer guide, API capability registry, runtime/update architecture, engineering status, and foundation checklist.
- Static source re-fetch review found balanced raw brace counts across the newly touched Swift files and corrected a test closure that had used `try!` for an expected throw, plus a Set-vs-Array assertion and a diagnostic interpolation. These are text-level checks only, not Swift parsing or compilation.
- No compiler, test execution, CI/workflow, Framework build, IPA packaging/signing, install, or device validation was performed. The user's no-build/no-test boundary remains active. Foundation gates 0–7 remain open.


## Final source re-fetch checkpoint for runtime/tooling work (2026-12-29)

- Re-fetched the new feed client, permission store, permission-gated runtime planner/package coordinator, CLI source, Package.swift, Settings view, WASM decision record, and engineering status from the working branch.
- Corrected the permission load-plan regression test so the expected thrown error is asserted rather than trapped by `try!`; corrected a Set-vs-Array test assertion; corrected permission diagnostic interpolation; aligned API capability registry permission IDs with the implementation.
- Re-fetched and verified the project memo checkpoint after this work. Latest memo commit before this note: `b47c1f631b376a9d7400ffefd2503b9ca7011221`.
- Branch comparison remains 160 commits ahead, 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`.
- This remains source/documentation-only. No Swift parser/compiler, tests, CI, workflow, build, IPA, signing, installation, or device validation was run. Do not call the branch build-ready or the requested seven areas complete.


## Permission-store atomicity follow-up (2026-12-29)

- On implementation branch `feature/bemod-settings-files-optimization-20261229`, added `ModPermissionStore.setGrantedPermissions(_:for:)` so a future consent/revocation UI can replace the complete grant set with one validation + atomic file write rather than multiple independent writes.
- Added source tests for grant-set replacement, clear/revoke-all, and validation failure preserving the previous set.
- Implementation commits: `8c1299dae5cc1ac487225d668f83ca63178cf07a` (store API), `0010c3fab2ebe531a9c8ba90f721a2d042e86bca` (tests), `c163686b7dbb6237ee69a27479b72f3d076d8053` (engineering status).
- This does not complete permission consent UI, package preview/consent wiring, per-host-call enforcement, or native MOD sandboxing. The new test source remains unexecuted.
- No compiler, tests, CI/workflow, build, IPA, signing, install, or device validation was run. The user's no-build/no-test boundary remains active.

## File-picker permission consent and Settings revocation UI (2026-12-29)

- Continued source-only work on implementation branch feature/bemod-settings-files-optimization-20261229.
- Added ModPermissionStore.allGrantedPermissions() to return a fully validated snapshot for Settings and source test coverage. Corrected the new test to use the suite's makeStore fixture and clean up its temporary directory.
- Connected file-picker import to a validated archive preview. The preview displays each manifest permission ID and its declared reason, and import requires the explicit “Allow and import” confirmation; cancel leaves the archive untouched.
- Consent is applied with one atomic setGrantedPermissions call. The import callback checks that consent does not include undeclared permission IDs and that every requested permission is already granted or explicitly consented. If installation fails, it restores the previous grant set; a failed restoration is surfaced as a separate error instead of being silently ignored.
- Added a Settings grant inventory and per-grant revoke action. The revoke callback first removes enabled package selections for that MOD ID, then revokes the grant. This is a next-launch selection change, not interruption of already-running code.
- Updated Incoming-folder issue copy: automatic Incoming import still cannot display an interactive consent dialog. Missing-grant archives remain in Incoming; users can select them through the Import picker to review/approve permissions. A dedicated Incoming queue is still required.
- Corrected ModMenuPresentation's onLoadPackages closure type to return the tuple already consumed by ModMenuView.
- Implementation commits in this continuation: a9328195debe55db9884a4151f22c5aef60f19e6 (all-grants snapshot), 55803503a721fa7dfa6613944210a065b7e862fe (initial snapshot test source), 95dcdcd7df803199879cc384dcfd4e03d018e0cd (test fixture correction), c103644a2d107e1b71410b79647535e143fb67fe (consent/revocation UI), dbafb3bbbd1421d7dfc1fcd02ff444efff145c3c (presentation callback wiring), 03f1d10e6a5c8707f82e87f9598877618c9ace49 (package-load callback signature correction), b3e43ff4788731666b6c06cfee4ae25f4a54e5ed (overlay consent/revoke wiring), 832028296b4ffa1684dc6e6f2800c65404d16307 (Incoming guidance), f4582f77812f80eddd85c90f8aaecb05b9234ce1 (grant rollback and consent scope hardening), 95132f2f837a434b5310c9621b22050b5b15634f (engineering status), and 20c1c323787b1d95a1e6c769567096dc303a87ae (freeze checklist).
- Static source re-fetch inspection found balanced raw brace counts in the reviewed Swift files and confirmed the callback signatures are connected across View, Presentation, and Overlay. This is not Swift parsing or compilation. No compiler, tests, CI/workflow, Framework build, IPA, signing, installation, or device validation was performed.
- Important limits remain: no WASM runtime, no per-host-import permission enforcement, no sandbox for embedded native in-process MODs, no interactive Incoming consent queue, and no live revocation of running code. All foundation freeze gates remain open. The user's instruction to stop before build/test remains active.

## Permission consent sheet and serialized grant transactions (2026-12-29)

- Continued source-only work on implementation branch feature/bemod-settings-files-optimization-20261229. Latest implementation head at this checkpoint: 85a0c896427c40e932e607e0d228a23103c36fcb; compare against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc is 189 commits ahead, 0 behind.
- Replaced the compact permission confirmation dialog with a scrollable review sheet showing MOD name, ID, version, every requested permission ID, and each manifest-declared reason. The sheet warns that the reason is unverified and advises approving only trusted MODs.
- Added ModPermissionStore.grantConsentedPermissions. It validates that the user-consented set is a subset of the manifest request, checks all requested permissions are either previously granted or explicitly consented, applies the grant set atomically, and returns the prior grant set for rollback. Permission-store writes now share a process-wide lock across instances.
- Added InstallableModPackageUpdateCoordinator.installAndActivateWithConsent to serialize preview, consent, package install, activation, and grant rollback under the existing package transaction lock. It detects a changed package identity/version between preview and install and attempts to restore activation and remove the unexpected install.
- Added revokePermissionAndDeactivate so revocation disables selected activation and removes the permission grant within the same serialized package transaction. Settings calls this combined operation.
- Added source tests for grant snapshot loading, atomic consent success, unrequested/missing permission rejection without mutation, consent-based install, revocation deactivation, and restoration of previous grants after a duplicate-install failure.
- The earlier source-only Settings permission inventory/revoke UI and Import-picker consent wiring remain. Incoming-folder automatic import still cannot present a consent sheet; missing-grant archives stay in Incoming and must be selected with Import. No per-host-call sandbox, WASM execution runtime, or native in-process MOD isolation has been implemented.
- Latest implementation commits in this follow-up: 179dc394119cd814997ed9e4c6eb715e40fbe52d (review sheet UI), 95d23858984376af98d5861d06a80c0e0ea2f002 (consent error reporting), c043cde228df566e8c755f781613570c3323d8a9 (serialized deactivate helper), fafb2c8181ac43d17027bed6abafbee335898053 (overlay revoke integration), 5ae6e1b6fd90ca85d86852bd2fcdb0c64dc823d2 (deactivate test), d59b8a4c642bc8b55dabe59cefdb6137f956ac6c (atomic consent store API), c783d7c34f56625810a51b5eec968d2274a54443 (consent store tests), 512378be3b3558129a10cf3545be2ab70a16c5fd (transaction coordinator), 514e40cc4257fbdefb3e292d548e0cac36658115 (overlay coordinator wiring), e0dc288d8f617464d3601551956b118f2c4ae43d (coordinator integration tests), 7ae37f97ca00d294fe453472b368e5847c0eb27d (failed-install grant rollback test), 0f360ac3befa3aa7d8196e839d4fb90380bc633a (consent API docs), a953f709172a10514cc2f567725c7308037bcc3b (engineering status), and 85a0c896427c40e932e607e0d228a23103c36fcb (freeze checklist).
- Static re-fetch checks found balanced raw brace counts in reviewed Swift files and confirmed callback signatures across ModMenuView, ModMenuPresentation, and ModMenuOverlay. This is not Swift parsing or build evidence. No compiler, test execution, CI/workflow, Framework build, IPA, signing, installation, or device validation was performed. Do not describe the project as buildable yet.
- User's explicit boundary remains: do not build, test, run CI, package/sign IPA, install, or device-validate until the user explicitly authorizes it.

## Native MOD startup interruption recovery guard (2026-12-29)

- Continued source-only work on feature/bemod-settings-files-optimization-20261229. Implementation branch head at this checkpoint: 02316bac35e2ee70524ebe6a0ced59469542a674; compare against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc is 198 commits ahead, 0 behind.
- Added a bounded startup-pending marker in Sources/BedrockBootstrap/Bootstrap.c immediately before the synchronous native MOD batch load. It records the dependency-first MOD IDs and is written via a private temporary file + atomic rename under Documents/BedrockIOSMods. Directory/file type and symlink checks plus a size cap are applied.
- If a later launch finds a pending marker, Bootstrap persists bootstrap-startup-recovery.txt and skips all native MODs in safe mode. The pending marker is removed only after recovery state is persisted. A normal return from the startup MOD batch clears the pending marker.
- Wired the recovery marker into ModMenu. The Mods screen displays a warning and offers an explicit action that clears the selected native MOD list first, then removes the recovery marker. The user can subsequently re-enable MODs one at a time.
- This is only a synchronous startup-load crash-loop guard. It cannot identify the culprit and therefore skips all native MODs. It does not detect crashes after the startup batch returns, later runtime callback crashes, or failures in other app components. A force-quit during the marked startup window may also be treated as incomplete startup.
- Source review re-fetched Bootstrap.c, ModMenuView, ModMenuPresentation, and ModMenuOverlay; raw brace counts are balanced. The C marker helper and Swift recovery wiring have not been compiled or exercised. No compiler, tests, CI/workflow, Framework build, IPA, signing, installation, or device validation was performed.
- Implementation commits in this follow-up: aae4252033f63859f6280a565540f67a2b2cda1f (startup marker and safe mode), 3648b796d89c8e139799269cffd6c73e8aaa5b3c (ModMenu recovery UI), 6abeb1ee54f9615f09a7f1e539f4a8b9e7552592 (presentation wiring), 1ce430266a29928f4b9581d7a3a5a2d1f47bbf5d (overlay recovery marker wiring), e8806fc895a8a154d0ae1fb1b145f97b3fc828c6 (C array parameter consistency), b93e9082ec18b22751b41803343d706dc421c8fa (engineering status), and 02316bac35e2ee70524ebe6a0ced59469542a674 (foundation checklist).
- Permission consent/revocation work also continues in the implementation branch: scrollable review sheet, atomic consent transaction, failed-install grant rollback, Settings grant inventory, and serialized revoke/deactivation. Its source tests are still unexecuted.
- The user's no-build/no-test boundary remains active. Do not call the branch buildable until authorized compilation and validation establish it.

## Startup recovery follow-up and permission-store rollback hardening (2026-12-29)

- Implementation branch latest head: c9d89c7acc155188bd3e40519eabb27181052b0d; compare against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc is 203 commits ahead, 0 behind.
- Hardened ModPermissionStore.saveUnlocked: if writing the new grant data or setting file permissions fails, it attempts to restore the previous grant file bytes/permissions or remove a newly created file. If restoration fails, it reports unsafeStorePath. This source path is not test-executed.
- Added a ModMenuActivationController test that replaceSelection([]) persists an empty selection and empty activation-order file, covering the source behavior used by startup recovery resolution.
- Tightened the C startup marker size comparison and made the pending-marker ID array parameter match its actual mutable caller array type.
- Latest source/docs commits in this follow-up: f6a3bfdf269f0655ecdd694567f057e5a51cddad (permission store rollback), c99148ad199b8d7e6391b57376a399e48538c9e5 (C marker size comparison), a112b5762a8e6b8a42e7b4d22ea2e1878e28aba0 (empty selection test), 3f30b08d192001fea95c12ef70fbe28d0cad13f5 (engineering status), and c9d89c7acc155188bd3e40519eabb27181052b0d (freeze checklist).
- Static re-fetch checks were performed on the touched permission store, coordinator, Bootstrap C source, ModMenu view/overlay/presentation, and related tests. Raw brace balance and visible callback wiring were checked. This is not a C or Swift compiler result.
- Startup recovery only detects interruption during the synchronous startup MOD batch. It skips all native MODs on the next launch and cannot identify a culprit; the user must clear all selections, then re-enable one at a time. It does not catch runtime crashes after the startup batch returns. No C/Swift compilation, tests, CI/workflow, Framework build, IPA, signing, installation, or device validation was performed.
- Permission UI now has archive preview, scrollable consent review, atomic consent/install/rollback, Settings grant inventory, and serialized revoke/deactivation. Incoming-folder auto-import still leaves missing-grant archives pending; use the Import picker for consent. There is still no WASM runtime, per-host-call enforcement, or native in-process sandbox.
- User's explicit no-build/no-test boundary remains active. Do not say the project is buildable until authorized compilation and validation actually establish it.

## Freeze checklist reconciliation after startup guard (2026-12-29)

- Implementation branch head: d0eb6bc9dcdb6fbb3e3e69f29460de9569bc711b; 204 commits ahead, 0 behind base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc.
- Reconciled the older freeze-checklist summary so it no longer implies that permission consent UI is still missing or that startup interruption recovery has not begun. The remaining unchecked work is per-host-call WASM permission enforcement/runtime sandbox and post-startup runtime crash monitoring/quarantine.
- Latest implementation commit: d0eb6bc9dcdb6fbb3e3e69f29460de9569bc711b.
- This is still source/documentation-only. No compiler, tests, CI/workflow, Framework build, IPA, signing, install, or device validation was run. The branch must not be called buildable until compilation and validation are explicitly authorized and actually pass.


## Comprehensive unfinished-work audit (2026-12-29, 21:13 JST)

- Re-read the implementation branch's FOUNDATION_FREEZE_CHECKLIST.md, ENGINEERING_STATUS.md, WASM_RUNTIME_DECISION.md, MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md, API_CAPABILITY_REGISTRY.md, Package.swift, current native ABI header, Bootstrap C source, package inspector, runtime load-plan builder, CLI, and developer guide.
- Current implementation branch compares as 204 commits ahead and 0 behind base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc. This is only a commit count; it does not imply buildability or completeness.
- Permission consent/revocation and synchronous startup interruption safe-mode guard have source integrations described in prior entries. Incoming auto-import still cannot show interactive consent; post-startup runtime crash monitoring/quarantine is absent.
- WASM remains inert/static-only: no runtime selected/integrated, parser/instantiator, bounded execution policy, no-WASI host environment, host import table, or per-call permission enforcement. The runtime decision document explicitly rejects choosing an engine without iOS arm64 interpreter support, no-JIT guarantee, budgets, license/provenance/security review.
- Minecraft game API remains absent: ABI get_game_version is NULL; no executable fingerprint, verified build adapter, symbol proof, game-thread scheduler, or real player/world/entity/render API. Do not invent offsets or claim API availability.
- Updater remains partial: verifier, bounded HTTPS feed transport, downloader/hash, and transaction journal exist; trust root provisioning/rotation/revocation, production endpoint/channel configuration, UI/scheduling, full feed-to-install wiring, and health validation remain.
- SDK/CLI remains partial: inspect/validate only. Template/init, deterministic package builder, mock host, contract tests, stable API version negotiation, and full developer toolchain remain. .bedatapack remains unimplemented.
- Updated implementation docs/ENGINEERING_STATUS.md with this comprehensive evidence-separated audit in commit 9f9d2b3574c35a68d5d11290669af613360fd296. No source runtime/API implementation was falsely claimed.
- No compiler, tests, CI/workflow, Framework build, IPA, signing, installation, or device validation was run. The user's explicit boundary against build/test remains active. User has now requested all unfinished work be completed; continue source implementation, but do not cross the existing build/test boundary unless explicitly authorized.


## Documentation consistency follow-up (2026-12-29, 21:13 JST)

- Corrected stale developer-facing documentation that still claimed the permission consent/revocation UI was absent. The current source has review/consent UI, Settings grant inventory/revocation, serialized transactions; Incoming auto-import limitation and absence of WASM per-call enforcement are now stated explicitly.
- Updated docs/DEVELOPER_GUIDE.md (commit 130e791777813194783ae9ba20e08f98002f3552) and docs/MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md (commit 08b2236fd5efc3c89b4c05d6348c3829e79f3b01). Re-fetched architecture doc and confirmed updated wording; the guide re-fetch was also performed, but the first simple substring probe did not match its exact phrasing, so treat the guide confirmation as pending a more exact check.
- Latest compare at this checkpoint: 207 commits ahead, 0 behind base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc. Three commits after the previous 204-ahead audit are documentation-only. No tests/build/CI/IPA/sign/install/device validation occurred.


## WASM policy and data-package foundation checkpoint (2026-12-29, 21:13 JST)

User explicitly asked to advance all six tracks to pre-build freeze: WASM engine/limits; Host API/permission checks; Minecraft build identity/Game Adapter; updater/recovery; SDK/CLI/data packages; full source consistency. Existing no-build/no-test/no-CI/no-IPA boundary remains in force.

Actual GitHub changes on implementation branch `feature/bemod-settings-files-optimization-20261229`:
- Added `Sources/BedrockModCore/BeModWasmHostImportPolicy.swift` (commit `12759ea57f53b0379451808d8743c30040efd4e9`, follow-up no-force-try cleanup `7fce579952cfe49d93e5b91eacf67f043b06ad08`). Defines bounded policy values (64 MiB default linear memory, 1 MiB stack, 10M fuel/invocation, 1s wall-clock, 64 KiB host payload, max 16 instances), import allowlist, and per-call checks for allowlisted import, manifest capability, manifest permission, persisted current grant, and payload bound. This is policy scaffolding only; no WASM engine or dispatch bridge is integrated, and numeric limits are not enforced by an engine yet.
- Added `Tests/BedrockModCoreTests/BeModWasmHostImportPolicyTests.swift` (commit `e2382ebd724c2cb8d41c3d41f4df1002797d1b79`). Source tests cover invalid bounds, duplicate/unknown imports, permission grant/revoke between calls, and payload cap. Not run.
- Added `schemas/bedatapack-v1.schema.json` (commit `b8ccf8017dbc8d271035a204bb612fa504c87d6e`) and `docs/BEDATAPACK_FORMAT.md` (commit `b86113ac96ae749d1888c1a5af9c82e9a1df097a`). This is a BeMod-defined data-only format draft, explicitly not Java datapacks or native Bedrock mcpack/mcaddon. No importer/installer/game resource adapter exists yet.
- Updated `docs/WASM_RUNTIME_DECISION.md` (commit `8f05dd018b92a00700b7b13cdd4b6a2a86351d5f`) and `docs/ENGINEERING_STATUS.md` (commits `05b4ec79a438428d5c788c144547cb652cd1054d`, cleanup `7f9634c0b3ca44f16d593c4eb6fc48c9fda9f8e6`) to distinguish policy foundation from actual engine/sandbox.
- Re-fetched all six touched source/test/schema/docs files from GitHub and confirmed they exist and contain expected content. Current branch compare is 215 ahead, 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`. Ahead count is not a buildability metric.
- No compilation, test execution, CI/workflow, build, IPA, signing, install, or device validation was performed.

Remaining required work: select and vendor a maintained iOS arm64 no-JIT WASM interpreter; implement actual module validation/instantiation/fuel/interrupt/memory/stack limits and host import dispatch through this policy; add engine-specific tests/fuzzing. Minecraft identity/Game Adapter remains absent pending exact binary fingerprint and verified symbols/threading. Updater still needs trust root lifecycle, configured endpoint/channel, UI/schedule, full feed-download-install-health integration. SDK/CLI still needs project init/template, reproducible package build, mock host, API contract tests and version negotiation. `.bedatapack` needs archive inspector, checksum verification, staged store, asset adapter and tests. Source-wide consistency audit and pre-build checklist remain.


## WASM host-policy authorization audit fix (2026-12-29, continued)

- Re-reviewed the new per-call host import authorization path and found that imports without a required permission returned early. That skipped MOD-ID validation and bypassed the common permission-store read/error path.
- Fixed `BeModWasmHostImportPolicy.authorizeCall` so every registered import, including permission-free logging-style imports, passes through `ModPermissionStore.authorize` with an empty permission list when appropriate. Invalid MOD identities and unavailable/corrupt permission stores now fail closed; missing required grants remain explicit permission denials.
- Added a source regression test for invalid MOD identity on a permission-free import.
- Commits: `206755ba1232aa6a3ad00ee9a3fbac88a5fbfb0c` (policy) and `2f88752973d05f82aabcf70527d1ae0eaefb0bc1` (test).
- Re-fetched and inspected the edited source/test after writing. Test is NOT executed; no compiler, CI, build, IPA, signing, install, or device validation was performed. This remains authorization scaffolding only; no WASM engine or runtime enforcement is integrated.

 
## BeMod continuation checkpoint (2026-12-29, resumed)

- Re-read the implementation branch's project memo, engineering status, foundation freeze checklist, WASM runtime decision, .bedatapack schema/docs, Package.swift, package inspector/store/archive preflight, CLI, and WASM host policy before editing.
- Branch: `feature/bemod-settings-files-optimization-20261229`. Starting compare was 218 commits ahead, 0 behind base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`. This is history count only, not readiness.
- Added `Sources/BedrockModCore/BeModDataPackageInspector.swift` and `Tests/BedrockModCoreTests/BeModDataPackageInspectorTests.swift`. The inspector validates extracted .bedatapack directory manifests, file-set equality, path safety/collisions, SHA-256, size limits, symlink/type restrictions, and common executable payload signatures. Tests are source-only and have not been run.
- Hardened manifest validation for empty minecraftVersions, file/directory prefix collisions, directory ancestry matching, ELF/PE/shebang rejection.
- Important boundary: this is NOT ZIP archive import/extraction, package store integration, activation, asset adapter, or in-game Minecraft support.
- Researched Wasmi 2.0.6 as the preferred WASM integration-spike candidate. Documented fuel, stack/recursion, memory/resource limits, explicit Linker imports/no WASI, iOS Rust target Tier 2 status, staticlib bridge requirements, and that the current 2.x major is not covered by the older audit entries. Not pinned or integrated; .bemod WASM still cannot execute.
- Updated `docs/WASM_RUNTIME_DECISION.md`, `docs/BEDATAPACK_FORMAT.md`, and `docs/ENGINEERING_STATUS.md`.
- No compilation, tests, Cargo build, CI/Actions, IPA, signing, install, or device validation was run. User's explicit pre-build/pre-test boundary remains active.

 
## .bedatapack archive inspection and CLI checkpoint (2026-12-29, resumed)

- Added `Sources/BedrockModCore/BeModDataPackageArchiveInspector.swift`: bounded raw ZIP central-directory validation, ZIP entry metadata/path/symlink/compression/size preflight, private staging extraction, strict extracted-directory validation, then move only after checksum and manifest validation succeed. This is inspect/extract only, not install/activation.
- Parameterized `ModArchivePreflight.validate` with default-preserving limits so .bedatapack can use 8,192 archive entries, 16 MiB per file, and 256 MiB total while existing .bemod callers retain their original defaults.
- Updated `bemod-package inspect <archive.bedatapack>` to validate/extract and emit a JSON report with package identity, content kind, file count, SHA-256 verification, and `appliedToMinecraft=false`.
- Added source tests for valid .bedatapack ZIP extraction and file/directory prefix collision. Together with prior tests: valid extracted package, checksum mismatch, unlisted file, traversal, prefix collision, ZIP extraction. None have been executed.
- Hardened destination handling against a symlink destination.
- Updated `docs/BEDATAPACK_FORMAT.md` and `docs/ENGINEERING_STATUS.md`.
- Still missing: managed store install/remove/rollback, Files Incoming import and UI, activation, resource type allowlists, verified Minecraft Bedrock resource adapter, and device validation. .bedatapack is inspectable, not yet an in-game feature.
- No compiler, tests, Cargo build, CI/Actions, IPA, signing, install, or device validation was run.

 
## .bedatapack managed store checkpoint (2026-12-29, resumed)

- Added `Sources/BedrockModCore/BeModDataPackageStore.swift` with default app-owned path `Documents/BedrockIOSMods/DataPackages/<id>/<version>`, validated archive install, list/discovery with revalidation, exact-version remove, duplicate-version rejection without replacing existing data, process-wide filesystem serialization, safe one-level directory creation, same-filesystem staging, and cleanup of stale private staging directories.
- Added source tests for install/list/remove and duplicate-install preservation. Tests are not run.
- Updated `docs/BEDATAPACK_FORMAT.md`, `docs/MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md`, `docs/DEVELOPER_GUIDE.md`, and `docs/ENGINEERING_STATUS.md` to distinguish source implementation from missing UI/runtime/device evidence.
- .bedatapack status: inspect/extract/CLI and core store source exist; no Mod Menu/Files picker integration, Incoming auto-import, activation/deactivation, rollback UI, resource-type allowlist, Minecraft Bedrock resource adapter, or in-game application.
- No Swift compilation, tests, CI/Actions, IPA, signing, install, or device validation was performed. The pre-build/pre-test restriction remains active.

 
## Embedded framework source-list fix (2026-12-29, resumed)

- Static review of `.github/workflows/build-hello-mod.yml` found that the manually enumerated iOS BedrockModCore compilation sources omitted the newly added WASM host import policy and .bedatapack inspector/archive inspector/store. SwiftPM Package.swift target discovery does not fix this separate manual `swiftc` source list.
- Added these four sources to the workflow's Core compilation list: `BeModWasmHostImportPolicy.swift`, `BeModDataPackageInspector.swift`, `BeModDataPackageArchiveInspector.swift`, and `BeModDataPackageStore.swift`.
- This corrects source inclusion only. The workflow was not triggered and no compile/test/CI/framework/IPA/sign/install/device validation was performed.


## .bedatapack Mod Menu integration checkpoint (2026-12-29, resumed)

- Wired BeModDataPackageStore into ModMenuOverlay and ModMenuPresentation. The existing Files document picker now accepts .bedatapack alongside .bemod/.zip; .bedatapack selection bypasses executable permission consent because the format is data-only, but still runs archive preflight, extraction, manifest checks, and SHA-256 verification before storing.
- The Mods list merges .bedatapack entries with .bemod entries but shows DATA ONLY / Not applied to Minecraft, with no next-launch enable toggle. Remove routes to the data package store. Settings displays Documents/BedrockIOSMods/DataPackages.
- Extended InstallableModMenuEntry with isDataPackage and a prefixed identity to prevent same-ID/version collisions between data-only packages and executable MOD packages. Import updates preserve the other package type/version.
- Added Tests/BedrockModMenuTests/InstallableModMenuEntryTests.swift. Test source is not executed.
- Incoming-folder auto-import for .bedatapack is still absent; import is via the picker. No resource adapter, activation, or Minecraft application exists.
- Updated docs/DEVELOPER_GUIDE.md, docs/MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md, docs/BEDATAPACK_FORMAT.md, and docs/ENGINEERING_STATUS.md.
- No compiler, tests, CI/Actions, framework build, IPA, signing, install, or device validation occurred.


## Pre-build source reconciliation after data package UI wiring (2026-12-29)

- Implementation branch: feature/bemod-settings-files-optimization-20261229. Latest engineering status commit: e2f932be8ec224acd7ae8bda1b096bda5c457cdb.
- GitHub compare against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc reports 266 commits ahead, 0 behind, 55 changed files. This is not a readiness score.
- .bedatapack now has source for strict manifest/file-set/SHA checks, bounded ZIP preflight and extraction, CLI inspection, a local validated install/list/remove store, and Mod Menu Files-picker import/list/remove with a DATA ONLY status. It is not activated or applied to Minecraft. Incoming auto-import, resource-type allowlist, verified Bedrock resource adapter, and device proof remain missing.
- Manual framework workflow source list now includes the WASM policy and .bedatapack core files; this has not been compiled.
- Remaining major blockers: no WASM engine integration (Wasmi 2.0.6 is only the preferred integration-spike candidate); no exact Minecraft binary fingerprint/verified Game Adapter/game APIs; updater trust root and full update health workflow incomplete; SDK init/package builder/mock host/contract tests incomplete; runtime callback crash quarantine incomplete. All source tests remain unexecuted.
- No Swift/Rust compiler, tests, CI/Actions, framework/IPA build, signing, install, or device validation was performed. User's pre-build/pre-test boundary remains active.


## Archive limits and freeze checklist reconciliation (2026-12-29)

- Added source regression coverage for parameterized ModArchivePreflight entry-count, per-file-size, total-size, and valid custom-limit cases. Existing .bemod defaults remain the default parameters. Tests are not run.
- Updated docs/FOUNDATION_FREEZE_CHECKLIST.md: Wasmi 2.0.6 is described only as a preferred integration-spike candidate, and .bedatapack source/store/Mod Menu import work is recorded as source implementation, not a freeze-gate pass.
- No compilation, tests, CI, framework build, IPA, signing, install, or device validation was performed.


## Latest pre-build source-only compare (2026-12-29)

- Implementation branch feature/bemod-settings-files-optimization-20261229 compares 271 commits ahead, 0 behind, 54 changed files against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc. This is not a readiness score.
- Latest engineering status commit: 6f0811e51488fe4693e32bd45b86e5a7302219c3.
- .bedatapack now has source-level inspection/extraction, store install/list/remove, CLI inspection, Mod Menu Files-picker import/list/remove, and docs/checklist. Tests exist but remain unexecuted; no in-game adapter or activation exists.
- WASM runtime remains the critical unresolved blocker: Wasmi 2.0.6 is only a preferred candidate, not integrated or iOS-built. Minecraft build fingerprint/Game Adapter and updater trust-root/health integration are also incomplete.
- No compiler, tests, CI/Actions, framework/IPA build, signing, installation, or device validation occurred. Keep the explicit pre-build/pre-test boundary until user authorizes it.

## Wasmi 2.0.6 tagged-source audit (2026-12-29, continued)

- Reconciled implementation branch `feature/bemod-settings-files-optimization-20261229` against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 272 commits ahead, 0 behind, 54 changed files. Current branch head before this source-audit documentation update was `6f0811e51488fe4693e32bd45b86e5a7302219c3`. Commit counts are history metrics, not readiness evidence.
- Inspected Wasmi upstream tag `v2.0.6` Cargo manifest, Config, Module import iterator, parser limits and related docs. Confirmed Rust 1.86 / Edition 2024; broad default feature set including memory64 and auto-dispatch; Wasm Config defaults that enable several proposals; fuel via Config/Store; separate value-stack and recursion limits; Store resource limiter; pre-instantiation typed imports; and EnforcedLimits::strict().
- Key architecture correction: per-memory Wasmi limits do not create a process-wide aggregate memory cap. Host-side aggregate budgets are required. Guest fuel does not bound arbitrary host callbacks, and synchronous Wasmi execution cannot be force-killed by a Swift wall-clock timer. The 1-second wall-clock policy is diagnostic/soft only; host callbacks must be bounded, and cancellation is only safely guaranteed between calls unless a proven interrupt mechanism is added.
- Added the findings and stricter integration gates to implementation docs:
  - `docs/WASM_RUNTIME_DECISION.md` commit `8fed773fb1d5ae5059fa6f528f3afb2cf28264ce`
  - `docs/ENGINEERING_STATUS.md` commit `038b6c9bee6960a895106646721778e758d3f090`
- No Wasmi dependency, Cargo project/lockfile, Rust bridge, Package.swift linkage, compiler, tests, CI/Actions, IPA, signing, installation or device validation was performed. The .bemod WASM path remains inert and the Swift host-policy type remains authorization scaffolding only.
- Explicit user boundary remains: do not build, test, compile, run CI/workflows, package/sign IPA, install or perform device validation until the user explicitly authorizes it.

## Wasmi audit checklist reconciliation (2026-12-29)

- Added the source-audit gates to `docs/FOUNDATION_FREEZE_CHECKLIST.md` at implementation commit `79a02317a19c3b60c293b3ca1810056250ce2176`. Source research is checked; Rust bridge, host callback enforcement, tests, and authorized validation remain unchecked.
- Current implementation branch comparison after the documentation-only audit commits: 275 commits ahead, 0 behind, 54 changed files against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`. The latest documentation commit is `79a02317a19c3b60c293b3ca1810056250ce2176`. Counts remain history metrics only.
- Re-fetched the updated Wasmi decision, engineering status, foundation checklist, and this project memo after writes. The WASM runtime is still not integrated and no build/test/CI/device operation was performed.

## .bedatapack Incoming-folder integration (2026-12-29, continued)

- Added source-level automatic import for .bedatapack archives placed in Documents/BedrockIOSMods/Incoming. Valid packages are installed through the existing archive preflight/manifest/hash verifier and moved to Imported; duplicates are moved to Imported without replacing the installed package; invalid archives remain in Incoming and are surfaced through the existing Mod Menu incoming-issue UI.
- Reused the same shared Incoming scan lock as .bemod imports. Corrected lock ordering so the data-package filesystem lock is released before waiting on the shared scan lock, avoiding lock inversion with the MOD package scanner/coordinator.
- Added source tests for successful import, invalid archive retention, and duplicate package preservation. These tests are not executed.
- Source commits on implementation branch feature/bemod-settings-files-optimization-20261229: shared lock exposure 8a877253e15355814ae41957b99517bdb0c4b0cb; data package Incoming import c514f6fb0c3f53efba9ac38d9c7fd173bea87865; Mod Menu issue aggregation 3c3bbe66deb825abfb9b9297522ec8e8573d3bf9; lock-order correction f7cb580329541f1c0279ad03599b28971686d8a5; shared lock reference correction e60cdcaa652cd88fc9977f9d2c4bf73081dfe6f4; source test cases 6f9d2b31fc73613d7fe0359f1b68fa36e15c8e0a; checklist e5c3fef07ef1a9e10be08c8f1b7bc36d1bdd5a56; engineering status 329fcee4287816bf75b97583f43fa581dad9c4db; latest engineering status update 3eb10bc4bc4ca436f622260c0b888868c03d83de.
- Latest branch comparison before the last status-only documentation update: 283 commits ahead, 0 behind, 54 changed files against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc. History metric only.
- Remaining data-package blockers: resource-type allowlist/semantic validation, actual activation, verified Minecraft Bedrock resource adapter, and Files/iPhone behavior validation.
- No compiler, tests, CI/Actions, Framework/IPA build, signing, installation, or device validation was performed. User's explicit no-build/no-test boundary remains active.

## Latest source-only branch reconciliation (2026-12-29)

- After the Incoming integration and status documentation commits, implementation branch feature/bemod-settings-files-optimization-20261229 compares 284 commits ahead, 0 behind, 54 changed paths against base 07191a51d2990f1bf4d2bced51b66f6fa4cf61bc. Latest implementation branch head at reconciliation: 3eb10bc4bc4ca436f622260c0b888868c03d83de. These are Git history metrics, not build or quality evidence.
- Re-fetched the changed data store, MOD store, Mod Menu overlay, source tests, freeze checklist, and project memo after writes. The Incoming integration is present in the branch; tests remain unexecuted.

## Conditional build authorization and .bedatapack validation follow-up (2026-12-29)

- User has explicitly authorized build/test/CI/IPA work only after all identified problems have been resolved. This is conditional authorization; it does not permit premature builds while known source/architecture blockers remain. Once the condition is genuinely met, build validation is permitted without asking for a second blanket approval.
- Continued implementation on `370kanato/Bedrock-iOS-ModLauncher`, branch `feature/bemod-settings-files-optimization-20261229`.
- Added content-kind-specific `.bedatapack` allowlisting in `BeModDataPackageInspector.swift`: `localization` accepts only `Resources/texts/*.lang`; `configuration` accepts only `Resources/config/*.json`; `resource`/`mixed` accept a fixed set of resource directories/extensions (textures PNG/TGA, sounds OGG, texts LANG, and JSON resource/config directories).
- Added basic payload structure checks: JSON object syntax, UTF-8 localization key/value lines and NUL rejection, PNG IHDR/signature/nonzero dimensions, TGA header fields, and Ogg page signature. These are bounded format checks, not full image/audio decoding or game-specific semantic validation.
- Added source regression cases for non-localization file under localization kind, unknown resource directory in mixed kind, malformed localization lines, and malformed configuration JSON. Tests have NOT been executed.
- Corrected the test fixture to support parameterized content kinds/paths and changed its valid localization payload to `example.key=hello`.
- Reconciled `docs/BEDATAPACK_FORMAT.md`, `docs/ENGINEERING_STATUS.md`, and `docs/FOUNDATION_FREEZE_CHECKLIST.md` with the implemented Incoming auto-import and the new allowlist/payload checks. Explicitly retained the no-Minecraft-activation/no-adapter limitation.
- Implementation commits include: allowlist `e008c8f2929a14b582bc5764f86ed5741c9a8482`; allowlist tests `32d0c4fb5f791702061903d589ef169dee2056bd`; payload checks `b1abfb6a07be2fc51a1ace5a68a3c3368e3128a3`; PNG dimensions `61be9e1e2fce65220e129ab44393d0788a1c4d55`; test cases `fd16004a7840f44975f719090ccac4a5fe39dc91`; fixture correction `324a458b871742aa6287aeb479ea5ea82c29f92e`; NUL check `7ea307144d56adbf1d6b6fcd4f422ef216e10548`; String-slice correction `e642c91687ed8fdc9c9917aa9225298a51dadd06`; format docs `01b50ee4d28d24cf9dc21bc06b13cc74c2d69f20`; engineering status `5846f602514c994f0c61f4f3536e10cd03c8fa50`; freeze checklist `5565833ffdb2deccd6568cc66bbe262bbafb9859`.
- Latest implementation branch head at this reconciliation: `5565833ffdb2deccd6568cc66bbe262bbafb9859`; compare against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 298 commits ahead, 0 behind, 54 changed files. Commit count is history only, not readiness.
- Remaining critical blockers: no WASM engine/runtime/host dispatch; no exact Minecraft binary fingerprint or verified Game Adapter/game APIs; updater trust-root provisioning and full update-health loop; SDK project initialization/package builder/mock host/contract tests; native runtime callback crash quarantine; `.bedatapack` activation and verified Bedrock resource adapter; full semantic/media validation; all compile/test/CI/device verification.
- No compiler, Swift tests, Cargo build, GitHub Actions workflow, Framework/IPA packaging/signing, install, or device validation was run.
## Package/runtime hardening and authoring CLI follow-up (2026-12-29)

- User's conditional build authorization remains: build/test/CI/IPA work is permitted only after all identified problems are resolved. Known blockers remain, so no build/test/CI/IPA action has been taken.
- Hardened release transport: default feed and artifact clients now use an ephemeral URLSession with a redirect delegate that rejects cross-origin, port-changing, and HTTPS-downgrade redirects before following; existing final-origin checks remain. Artifact URLs with credentials/fragments are rejected. Injected sessions are documented as custom transports requiring equivalent redirect policy. Source commits: `f24a9b8c03a95d454ac532dbede6a6bd5cb7f939`, `958ada7b96eec759dae6dd19563d23e911a61b26`, regression test `df54771ccc0e2a495ce2dd04e9e008d0cc38a096`, CryptoKit test guard `45ce155263512621abc0cf670924c0daa222de19`; docs `fb268ad603fb78b010ec737c433f251bb8f135fd`.
- Hardened installable `.bemod` package tree: WASM packages may contain only `mod.json` plus the single declared WASM module and its parent directories; resource packages may contain only `mod.json` plus files under `Resources/`. Reject unlisted root entries, extra modules, symlinks, common script extensions, Mach-O/ELF/PE/shebang/WASM sidecars. Added source regression tests. Commits: `707c5341b5b7cba13f5f29f82dcde7818911a7ec`, test `20119b4592694aef2586dba9873816fefd3ae818`, exhaustive error-description fix `ee1d5eb7584e344d81f508c4ea1ac81397987a03`, docs `3a7d69a540753c45504c318193979a4dca05d5f3`, `9027ce6427542cff126378eea18cc2df1c2bc048`, checklist `8bebc370011e9ff4172483a24c1e8992b0c47695`.
- Found and fixed a known compile blocker by source review: `InstallableModPackageError.description` had omitted `.unknownPermission`; the new `.unexpectedPackageEntry` case was also added to the switch. No compiler was run.
- Hardened native activation-order file writes against symlink parents; creation is now one level at a time after validating the ancestor. Added a symlink regression test. Commits `d1de85e1a31142aa281324216e6ab83d10f94484`, cleanup `3af0be02ea68b4c6cd697df0064734a87aaceda2`, test `37fbaec8298b25a80d5f023613a366bba7e1be09`.
- Hardened permission lifecycle: permission-bearing `.bemod` files dropped into Incoming are no longer auto-installed/activated even if old grants exist; they stay in Incoming until the user selects them through the picker and reviews the current permission request. Removing the final installed version of a MOD ID now clears its stored grants; grants are retained while another version of that MOD ID remains installed. Commits `ef4602392eab34dd766f1cce8120d30b640d6b26`, test `7342684e80528419aefe16c3c50c41c4f7bc8222`, grant cleanup `0de1721d7fb55bf52f03eccb73f0867d6161b14e`, UI wiring `f79c8693033dc604a131a9c45ca4592e5aad5b7f`, test `c5f062dfecf9137d047ef27caf6c7276ca8be606`; docs `9adc9311fe86de8da9d55864051a84ea52e1e588`, checklist `0987a3a392c88d823028d9aaa10a9e5d2bce2f80`.
- Added `BeModPackageBuilder` and CLI `bemod-package pack <package-directory> <output.bemod>`. It validates the source directory, rejects output inside the source or a symlink output parent, creates a staging ZIP, reopens it through the normal ZIP preflight/package inspector, applies restrictive permissions, then moves it to the final output without overwriting an existing artifact. Added builder tests and manually included the new Core source in the iOS framework workflow. Commits: builder `378d44221df9d8faba9413350ec6d621dd51ee16`; safe move `1e2a7005f4d7bc396e17fbaedc2f8254b98d0a57`; tests `a4491579094bbd2640f4f628b1a734821390572c`; CLI `01f2842661305a21a8b220c7c97b72dce863f7cb`; workflow source list `3a3caa6a6fe320e6d5bb9ed071dd5e56ddb03ffa`; staging permissions `6d5583b1f0f059fdb29350a1ec1d9d7436514cad`; output parent guard `0a906576210ac9b846ec7addd1b1db5858fe1aae`; test `29404e771060729ca0cf29a315c995383fea319f`; docs `81ca2277efbb62cd1b1b2a773690594b46c7d3b4`, `212e0d209ceb024c79c3e75af7670f27c609e569`, status `54abffaf78210a33bee36ca235f30d1a2c10f092`.
- Hardened reinspection of installed `.bemod` directories with 2,048-entry, 256 MiB per-file, and 512 MiB total payload limits. Enumeration now streams through `FileManager.DirectoryEnumerator` with error propagation rather than materializing unbounded directory arrays. Added source test for too many entries. Commits `a1fac60ea677996992ae5406c219a375bb5350ca`, test `815ef70fc1f82b6d5e4f340c3449551fb9b42da9`, streaming enumeration `f981a21f46f2a54351a41c2c78192232f3df04ec`, docs `41ee774ade42248825b87ef9e6e4ef400a4df390`, checklist `1802103eb59aa277808ec1751e2bf6a09fd72bdc`.
- `.bedatapack` work from the previous update remains in place: Incoming auto-import, content-kind path/extension allowlist, basic JSON/lang/PNG/TGA/Ogg payload checks, regression source, and docs reconciliation. It remains data-only and is not applied to Minecraft.
- Static GitHub Actions pin classification for `build-hello-mod.yml` found all 6 direct `uses:` references are full commit SHAs; this does not verify commits/transitive dependencies and is not CI evidence.
- Latest implementation branch head at this reconciliation: `a423bed9ac49c1ccf0084325af894e62153aa1ea`; compare against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 343 commits ahead, 0 behind, 56 changed paths. History metrics only.
- Remaining blockers: no Wasmi/WASM engine, no parser/validator/instantiator/execution/host dispatch, no verified Minecraft binary fingerprint or Game Adapter/API, no trust-root provisioning/rotation/revocation or full updater health loop, no SDK project init/mock host/contract tests, no native callback crash attribution/quarantine, no `.bedatapack` activation/resource adapter, no full semantic/media validation, and no compiler/test/CI/device verification.
- No Swift compiler, Swift tests, Cargo build, CLI execution, GitHub Actions workflow, Framework/IPA build, signing, installation, or device validation has been performed.
## Persisted-state symlink hardening follow-up (2026-12-29)

- Further audit found dangling-symlink bypasses in persisted state stores: `fileExists` returns false for a symlink whose target is missing, allowing the store to treat the path as absent without checking the link itself.
- Hardened `ModActivationStore`: no recursive directory creation; verifies the existing ancestor and state directory, creates one level only, and uses `destinationOfSymbolicLink` before file existence checks. Added tests for a symlinked parent and a dangling config-file symlink.
- Hardened `InstallableModPackageActivationStore` and `InstallableModPackageUpdateJournalStore`: reject dangling symlinks at state files, parents, and ancestors before existence checks; journal clear also rejects a dangling link.
- Hardened `ModPermissionStore`: rejects dangling symlinks at the store file and parent on load, and at the file/parent/ancestor before save. Added source regression tests for dangling file and parent symlinks.
- Relevant source/test commits: `ModActivationStore` `30d85e411e6ff932671c22155d0465550130c95b`, tests `e050257a75273a4e00831b69ee20dcdee0a3345c`; package activation store `f4609ffd81a9d74cab9f124a1d2639e98cb4f97b`, tests `1389538f81af9d326429e4fad44b8201402b6844`; journal store `6dda68a64e880be5cf7492bed398787a2a022e23`, tests `552ef59c98a7527563fec1ca1011860137a50b00`; permission store `3da6549524b3bf0da251696daa99107720816f95`, tests `9794999dbff0052f59d7cd5f68fe41303eb6b786`.
- The activation-order file/parent symlink protections from the previous work block remain; an additional dangling-link test was added to cover the `fileExists == false` edge.
- Latest implementation branch head at this reconciliation: `fcabb7847fd87607772c7a31e399c6324fec20c1`; compare against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 360 commits ahead, 0 behind, 58 changed paths. History metrics only.
- No Swift compiler, tests, Cargo build, CLI execution, GitHub Actions, Framework/IPA build, signing, installation, or device validation was performed. Conditional build authorization remains inactive because WASM runtime, Minecraft Game Adapter, updater trust root/health loop, SDK mock host/contract tests, native callback crash quarantine, and `.bedatapack` activation remain unresolved.
## Incoming consent and remaining state-path audit (2026-12-29)

- Permission-bearing Incoming `.bemod` packages now remain pending for explicit Mod Menu picker review. After the user imports the package and the same MOD ID/version is installed, the next scan moves the original Incoming archive to Imported instead of repeatedly showing the review-required issue. This avoids both silent reuse of old grants and a stale Incoming duplicate. Commits `9fb34d6e874ee99ff38b5bc7db5943ae9324cba6`, regression test `f8f900f33240bbd17cf2fff3fece7e9ac70e1187`.
- Further hardened `ModPermissionStore.loadUnlocked`: it now validates the ancestor directory as well as the immediate parent, rejecting a symlinked ancestor before it can read a valid grant file outside the expected state root. Added regression test with a real grant file behind an ancestor symlink. Commits `0258b92c4f2e034bb46008d3d0b73cd6ed615e52`, test `c9572589783dd5a7e10deb8a0b848bfadb56e5bd`.
- Tightened `.bedatapack` `localization` and `configuration` path policy to require direct child files (`Resources/texts/<file>.lang` and `Resources/config/<file>.json`), not arbitrary nested paths. Added nested localization rejection test. Commits `2b002807a7d908f6005fa3525d14b24f6d6f1895`, test `bb4447437be77e435269cb0a17d043faf4576d06`.
- Updated engineering status and foundation checklist for state path hardening and latest validation scope. Tests remain source-only.
- Latest implementation branch head at this reconciliation: `f657a9ca865f4b6f26eb61c9ce991aa62e85ac00`; compare against base `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`: 369 commits ahead, 0 behind, 58 changed paths. Commit count is not readiness evidence.
- No compiler, tests, Cargo build, CLI execution, GitHub Actions, Framework/IPA build, signing, installation, or device validation has been performed. Major blockers remain the Wasmi runtime/host dispatch, verified Minecraft build fingerprint/Game Adapter, updater trust root and health loop, SDK mock host/contract tests, native callback crash attribution/quarantine, `.bedatapack` activation/resource adapter, and full game-specific/media semantic validation.

## Continued package builder and documentation audit (2026-12-30)

- Reconciled `docs/DEVELOPER_GUIDE.md` with the implemented `.bedatapack` Incoming auto-import behavior and the `DataPackages` storage path. The guide no longer incorrectly says data Incoming auto-import is absent.
- Further static security review found that `FileManager.fileExists(atPath:)` follows symbolic links and can return false for a dangling symlink at the requested `.bemod` output path. `BeModPackageBuilder` now inspects the output URL's `.isSymbolicLinkKey` before treating the destination as absent and rejects a symlink target with `unsafeOutputTarget`.
- Added source regression test `testRejectsDanglingSymlinkAtOutputPath`; it verifies the dangling link is rejected and its missing target is not created. Test source is not executed.
- Re-fetched and checked the builder source, regression test source, developer guide, and foundation checklist after the edits.
- Implementation commits: developer guide reconciliation `799903b3e6aa638d7460655458331091de57c94c`; builder dangling-symlink rejection `ea063c159f3286c57e89f7e6dc91d5e72fd527f7`; regression test `e446a08c94a2a89ff82db1a2d7e96f5b61fda6e8`; checklist `9463f13e141e3bf9e23cd6386648cc110340d939`.
- No compiler, tests, Cargo build, CLI execution, GitHub Actions, Framework/IPA build, signing, installation, or device validation was run. Conditional build authorization remains inactive because the WASM engine/host dispatch and verified Minecraft adapter remain unresolved, along with updater trust lifecycle/health checks, SDK mock-host contract, native callback crash quarantine, data-package activation, and complete compatibility/device evidence.
- Latest implementation branch head: `9463f13e141e3bf9e23cd6386648cc110340d939`. This is a source/documentation commit only, not a validation result.


## .bedatapack directory-validation bug fix (2026-12-30)

- Continued source-only work on `370kanato/Bedrock-iOS-ModLauncher`, branch `feature/bemod-settings-files-optimization-20261229`.
- Static audit found a real validation defect in `BeModDataPackageInspector`: required-directory calculation called `dropLast()` to remove the filename, then used a range that excluded the final directory component. This rejected valid packages such as `Resources/texts/en_US.lang` and nested resource paths because the actual parent directory was absent from the computed required set.
- Fixed the calculation to include all directory prefixes below the package root. Added `testInspectsValidNestedResourceDirectory` using `Resources/models/entity.json`; the existing valid localization test covers the direct-child case.
- Implementation commits: validator `57a02ca3058305dc74a1b21ff0a06bb534419631`; regression test `1d45d63519c8aab82d04de52409949bd81f13ffa`; checklist `9e1554304b222ac5ddf81b5b649590726ea25f15`; engineering status `33ba8c0324ed80d523e5295c2b6b81e8b6a759c3`.
- Tests are not executed. No compiler, CLI, CI, Cargo build, Framework/IPA build, signing, installation, or device validation was run. This is source-only work and does not resolve WASM runtime, verified Minecraft adapter, updater trust lifecycle, SDK/mock-host contract, native callback crash quarantine, or data-package activation.


## Parallel six-workstream pass (2026-12-30)

User asked to advance workstreams 1–6 in parallel. Continued source-only work on implementation branch `feature/bemod-settings-files-optimization-20261229`.

1. WASM: added `BeModWasmHostCallBudget` to `Sources/BedrockModCore/BeModWasmHostImportPolicy.swift`. It is thread-safe and bounds per-invocation callback count, aggregate payload bytes, and host work units, with overflow/exhaustion rejection and non-mutating failed charges. Added source tests for aggregate exhaustion, invalid limits, and overflow in `Tests/BedrockModCoreTests/BeModWasmHostImportPolicyTests.swift`. Not wired into a real runtime/dispatcher; Wasmi staticlib, Cargo.lock, C ABI, typed import checks, guest memory safety, real fuel/memory/stack enforcement, and iOS linking remain open.
2. Game Adapter: no verified target Minecraft binary fingerprint, symbols, API map, or game-thread hook evidence found. Do not fabricate hooks/offsets; implementation remains blocked pending actual binary evidence and reversible integration proof.
3. Data activation: `.bedatapack` remains stored data-only. No enable toggle or fake adapter added; Minecraft activation requires verified resource registration and rollback semantics.
4. Updater: removed public arbitrary URLSession injection from `BeModReleaseFeedClient`; its public initializer now always builds an ephemeral URLSession with the same-origin HTTPS redirect delegate. Production trust-root provisioning/rotation/revocation, durable sequence state, endpoint/channel, artifact transport policy, install integration, and post-update health remain open.
5. SDK: `bemod-package inspect|validate` now rejects symlink (including dangling symlink) and non-regular input paths before reading. CLI not built/run. Init templates, sample ABI module, API negotiation, mock host, contract/migration/release tooling remain open.
6. Crash quarantine: existing marker only covers synchronous native startup and skips all native MODs on recovery; it does not catch later callbacks or process-fatal native crashes. Per-MOD attributable callback quarantine remains open.

Implementation commits: CLI input hardening `433b0a18fb33124d76108dedaf8f85e7f7eee7e6`; updater redirect-session hardening `65d1766103b57105ca5168ab449393451e28deb6`; host budget `cb2f60541b72873c58d6ddb53cc0310b4d2045f9`; host budget tests `f1c84e7d09786a634a26bd14126b39e6f69f6d7c` and `521d660b07118f7979d79d5c4bbb4161fa14a625`; engineering status `2e6f7ba2dbfe47d78bb8e4e4cd1546cf9628cf40`; checklist `cab02a07f058e592149605490d559e1ab5701564`.

All changes are source-only. No compiler, tests, CLI, Cargo build, CI, Framework/IPA build, signing, installation, or device validation was run. Conditional build authorization remains inactive because substantial blockers remain.


## Continued independent risk review (2026-12-30)

- Re-fetched the current implementation branch sources for the WASM host budget, its test source, release-feed client, release-feed tests, CLI, .bedatapack inspector/store, and engineering status.
- Confirmed the host budget is explicitly only a primitive: no runtime dispatcher currently consumes it. Its counters are locked, overflow-checked, and failed charges leave state unchanged. The tests are source-only and were not run.
- Confirmed the release-feed tests currently exercise endpoint/origin predicates and envelope-size constant, but do not exercise the URLSession redirect delegate with a live or custom URLProtocol transport. No public `BeModReleaseFeedClient(session:)` callsite was found in the inspected source/test context; the initializer change therefore has no observed in-repository caller to migrate, but this is not a full compiler check.
- Independently reviewed CLI input checks: symlink detection occurs before regular-file validation, including the dangling-link case; no CLI execution was performed. The CLI still does not provide project scaffolding, mock host, contract tests, or a runnable WASM authoring workflow.
- Re-reviewed .bedatapack payload validation: JSON/lang checks and PNG/TGA/Ogg header checks are format sanity checks only, not complete decoding or Minecraft semantic validation. Data packages remain data-only and must not be represented as applied to Minecraft.
- No safe Game Adapter offsets/hooks can be added without a real target Minecraft binary fingerprint and API/thread evidence. No per-MOD runtime quarantine can be truthfully added until an attributable host-controlled callback boundary exists; process-fatal native crashes cannot be caught reliably in-process.
- This pass did not run compiler, unit tests, CLI, Cargo, CI, build, signing, installation, or device validation. Conditional build authorization remains inactive because the foundational runtime, game adapter, activation, update trust/health, SDK contract, and quarantine gates remain open.


## Six-workstream implementation contract checkpoint (2026-12-30)

- Created `docs/FOUNDATION_IMPLEMENTATION_CONTRACT.md` on the BeMod implementation branch. It defines the Wasmi staticlib/C ABI and host dispatch order; per-MOD state, failure taxonomy and quarantine; SDK/CLI authoring contract; signed update trust, transaction and rollback invariants; .bedatapack data-only validation versus a separate Minecraft resource adapter; and exact binary/API/thread/reversibility evidence for Game Adapter support.
- Linked the contract from `docs/MOD_PACKAGE_AND_RUNTIME_ARCHITECTURE.md`, `docs/FOUNDATION_FREEZE_CHECKLIST.md`, and `docs/ENGINEERING_STATUS.md`.
- This pass completed concrete design and release-gate documentation only. It did not implement or validate the Wasmi engine, Game Adapter, .bedatapack application, complete updater, SDK mock host, or attributable callback quarantine. No compiler, test, CLI, Cargo, CI, build, signing, install, or device validation was run. Conditional build authorization remains inactive while implementation blockers remain.


## 2026-12-30 parallel implementation checkpoint

Implementation branch: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`
Latest source checkpoint: `b8123975d692d4520aaefa7f36b0f7b725839e37` (bounded release key/signature fields and pinned-root persistence checks).

### Implemented source additions (not yet built or tested)
- `Runtime/BeModWasmRuntime`: Wasmi 2.0.6 exact dependency, Rust 1.86 toolchain pin, staticlib/rlib source, C header, opaque-handle C ABI, strict Wasmi parser/compiler limits, eager deterministic translation, no WASI, no imports, no start functions, no memory64/SIMD/bulk-memory/reference-types/multi-memory/tail-call, 16 MiB module cap, 64 MiB aggregate module-byte reservation, 256 MiB per-instance memory cap, 512 MiB aggregate reserved-memory cap, per-call fuel, stack/recursion/table/instance limits, between-call cancellation, source tests. ABI v1 only calls no-argument/no-result exports; no typed host import dispatcher or guest buffer protocol.
- `BeModRuntimeIsolationStore`: persistent identity keyed by MOD ID/version/SHA-256/runtime ABI; desired/observed states; rolling 10-minute failure window; resource-limit and host-integrity immediate quarantine; 3 attributable Wasm traps/lifecycle timeouts quarantine; explicit clear does not enable; file bounds/permissions and source tests. Not wired into a live runtime callback boundary.
- SDK: `SDK/Templates/wasm-v1`, v2 `mod.json`, no-import C lifecycle starter, safe staging build script, simulation-only Mock Host. Resources bundled in `BeModPackageCLI`; `bemod-package init <project-directory>` implemented in CLI source. Build/pack/inspect/mock-host commands have not been run.
- Updater: `BeModReleaseTrustStore` supports dual-signed key rotation (old key + new key proof-of-possession), revocation by another active key, per-channel sequence persistence, feed client overload. `BeModArtifactDownloader` no longer accepts arbitrary public URLSession injection. Trust state remains file-backed, not Keychain anchored or rollback-resistant; production roots and endpoint/channel provisioning remain open.
- Post-update health: `BeModUpdateHealthStore` persists required host check results, relaunch-to-rollback-required transition, and rollback completion status; source tests added. Not yet connected to updater journal/installer/startup and does not itself restore the previous package.
- .bedatapack: stronger Bedrock resource JSON family envelope validation and negative test sources. Still DATA ONLY; no Minecraft resource adapter or apply receipt.
- Game Adapter evidence: IPA inspector exposes exact main executable SHA-256; `bedrock-ipa-inspect` report includes hash and existing Mach-O UUID/build metadata. Fail-closed exact fingerprint type/gate and tests added. No exact target Minecraft IPA supplied; no symbol/layout/thread/lifetime evidence or adapter.

### Mandatory validation / build boundary
- No Swift build, Rust/Cargo command, tests, CLI, Mock Host, CI, IPA packaging, signing, install, or device validation was run in this checkpoint.
- Cargo.lock, transitive license inventory, Rust compile/link, XCFramework, Package.swift/Xcode linking, Swift bridge/typed host imports, live quarantine integration, trust-store secure anchoring, update health rollback integration, .bedatapack application, and target Minecraft binary/Game Adapter evidence remain open.
- The user's conditional build authorization remains inactive until all known blockers are resolved and source review is complete. Do not run build/tests/Cargo/CLI/CI/IPA/sign/install/device validation prematurely.


## 2026-12-30 latest parallel integration checkpoint

Implementation repo: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`
Latest source commit at this checkpoint: `b78bafd599416474c920b384a0252e8a96b334bc`

### New source implementation
- Rust Wasmi ABI v1 now admits exactly one built-in diagnostic import: `bemod.log(ptr,len)->i32`. It validates non-negative pointer/length, reads only from exported guest memory after bounds checking, caps each record at 4 KiB, per-instance calls at 128, aggregate input at 64 KiB, and the retained queue at 32 records/16 KiB. Unknown imports remain rejected. C ABI now exposes log polling and a distinct missing-export status.
- Added Rust source tests for a successful log import and out-of-bounds guest memory; no Rust tests were run.
- Added `BeModWasmRuntimeBridge.swift`: Swift bridge protocol, conditional native C ABI implementation under `BEMOD_WASM_RUNTIME_LINKED`, session lifecycle, ABI identity check, explicit start/stop, log draining, and destroy/call serialization. This is not linked to the app: XCFramework is not built, no Cargo.lock, and no app build setting enables the native bridge condition.
- Added `BeModRuntimeIsolationStore.invoke` and wired every Swift session callback through exact identity + desired/running/quarantine gate. It records attributed WASM traps/timeouts and transient host errors. Source tests added for repeated traps, quarantine preventing subsequent callbacks, and identity gating. Not executed.
- Added `BeModUpdateHealthCoordinator` with candidate activation, all required health checks, rollback on failure, and pre-host-startup recovery. Connected it to `InstallableModPackageUpdateCoordinator.installAndActivateWithHealth`, which restores previous activation and removes only candidate packages newly owned by that transaction. Regression test source added. Not executed. Concrete app/host updater and startup callsite still not wired.
- Added `BeModDataPackageApplicationCoordinator`, trusted build-specific adapter protocol, exact fingerprint gate, durable application receipts (validated/compatible/staged/applied/active/failed), and rollback handling. Fake-adapter tests added. No concrete Minecraft resource adapter exists; keep .bedatapack DATA ONLY.
- Prior Library feasibility report for Minecraft 1.26.71 identifies IPA archive hash `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`, bundle ID `com.mojang.minecraftpe`, arm64, and main executable Mach-O UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`. It is static analysis only; original IPA bytes and extracted executable SHA-256 are not in Library. Added `docs/MINECRAFT_1_26_71_BINARY_EVIDENCE.md`; do not confuse IPA archive hash with executable hash and do not invent offsets/symbols/layout/thread/lifetime evidence.

### Remaining gates
- Cargo.lock and transitive license inventory; Rust compilation and iOS XCFramework; actual Package.swift/app target linking and `BEMOD_WASM_RUNTIME_LINKED` build setting.
- Permission-bearing Host API imports, typed ABI contract, guest input/output buffers, live Swift host dispatcher, and real app integration.
- App-linked runtime invocation and UI recovery with restart/device proof.
- Concrete host updater + startup recovery callsites; secure Keychain anchoring/anti-rollback; configured release feed/channel.
- Concrete Minecraft resource adapter for .bedatapack.
- Exact target IPA bytes or freshly supplied binary, executable and __TEXT hashes, symbols/instruction proof, object layout/lifetime/thread contract and reversible Game Adapter tests.
- Full source/static review still required.

### Validation boundary
No Swift/Rust compiler, Cargo, tests, CLI, Mock Host, CI, XCFramework, IPA packaging, signing, install, or device validation was run. All added tests are source only. The user's conditional build permission remains inactive until implementation blockers and source review are complete.


## 2026-12-30 ABI v2 / signed MOD update integration checkpoint

Implementation branch: `feature/bemod-settings-files-optimization-20261229`
Latest source commit: `599a2df2ae51ddcd0cc26d7f85810df961dee65d`

### Additional source changes
- Rust runtime ABI bumped to v2. `bemod_instance_create` accepts a 64-bit host API mask; only known bits are accepted. The `bemod.log` import is admitted only when logging bit is set. Unknown imports remain rejected. C header, Rust tests and Swift native bridge signatures were updated.
- Added Swift host API version registry: exact `bemod.logging@1.0.0` supported; unknown/mismatched required APIs fail closed; optional unknown APIs are ignored. API requirement list maps to the Rust host API mask. SDK template `mod.json` declares the exact logging API.
- Swift runtime session now rejects MOD identities not in enabled ready/starting state before compiling; marks running after creation; all callbacks route through per-MOD isolation; supports explicit start/stop and bounded log polling.
- Package.swift conditionally adds `Runtime/BeModWasmRuntime/dist/BeModWasmRuntime.xcframework` as a binary target when present, links it to BedrockModCore on iOS, and enables `BEMOD_WASM_RUNTIME_LINKED` only for iOS. This is not active until the XCFramework is generated; Cargo.lock is still absent.
- Added `BeModReleaseUpdateCoordinator.updateMOD`: trust-store-backed signed feed, bounded artifact download, host/API/Minecraft compatibility checks, archive identity/version checks, duplicate/permission preflight, deferred anti-replay sequence commit after artifact validation, then health-gated install/activation and rollback.
- Trust store now supports `verifyRelease(commitSequence:false)` and an internal monotonic `commitAcceptedRelease`, so a failed download/package validation does not burn the release sequence. The release coordinator commits only after artifact and package metadata checks.
- Added `BeModGameAdapterEvidence` completeness metadata gate requiring exact executable fingerprint, text-segment/symbol/layout hashes, thread/lifetime evidence IDs, positive/negative compatibility and reversible transaction test IDs. It checks completeness/identity only; referenced artifacts still require release review.
- .bedatapack application receipt stores adapter evidence and validates status/token/failure consistency. Coordinator checks manifest Minecraft version matches candidate build. Still no concrete game-specific resource adapter.

### Still blocked / do not guess
- Cargo.lock, dependency/license inventory, Rust/Swift compilation, XCFramework creation, actual app launch/runtime integration.
- Full permission-bearing Host APIs, guest buffers, actual Swift host dispatcher, and device quarantine proof.
- Concrete host/app updater + startup recovery callsite, secure Keychain anti-rollback anchoring, update UI.
- Concrete .bedatapack adapter and actual Minecraft resource activation.
- Original target Minecraft IPA bytes are absent from Library. The prior analysis PDF exists and reports archive SHA-256 `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`, bundle ID `com.mojang.minecraftpe`, version `1.26.71`, arm64 and executable Mach-O UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`; it does not give extracted executable SHA-256. Do not substitute IPA archive hash for executable hash or fabricate offsets/layout/thread evidence.

### Validation boundary
No compiler, Cargo, tests, CLI, Mock Host, CI, XCFramework, IPA, signing, installation or device validation was run. Conditional build authorization remains inactive until remaining implementation blockers and source review are complete.


## 2026-12-30 runtime ownership and binary evidence tooling checkpoint

Latest implementation branch: `feature/bemod-settings-files-optimization-20261229`
Latest source head: `4dc9beecc22bb2be11fa8a8c791a914b26053026`

### Additional changes since ABI v2 checkpoint
- Added `BeModWasmModRuntimeManager`, one active session per MOD ID, explicit start/stop, log drain, destroyed-session pruning, and persistent ordinary stop transitions. Session teardown marks enabled MODs ready, disabled MODs discovered; quarantine/failed states remain intact.
- Package rejection now disables the exact MOD identity; after quarantine/failure the session cancels/destroys its Rust handle. The runtime manager requires `BeModHostStartupRecoveryGate` before any instance creation.
- Added `BeModHostStartupRecoveryGate`: passes the full pending update record to a component-aware restore closure, stays closed on restore failure, and allows retry. Source tests verify the recovery callback runs before Rust bridge instance creation. Actual injected host startup still needs to instantiate the manager/gate with the real restore callback.
- Added source tests for manager lifecycle, per-MOD quarantine, stop/re-enable transitions, package rejection, startup gate ordering, and recovery failure. None were run.
- Extended read-only Mach-O inspection to extract the common arm64 main-executable export set from LC_SYMTAB and dyld export trie (bounded at 100,000 names). `bedrock-ipa-inspect` JSON now includes export count and names alongside exact executable SHA-256 and UUIDs. Export names are evidence only; they do not prove hook safety, layouts, lifetime or thread rules.
- `IPAArchiveInspection` now captures main executable exports. Exact binary evidence tooling is improved, but the original IPA is still absent.

### Remaining release gates
- No original Minecraft 1.26.71 IPA bytes in Library. The prior PDF report gives IPA archive SHA-256 `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`, bundle `com.mojang.minecraftpe`, version `1.26.71`, arm64, UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`, and reports 3,689 exported symbols. IPA archive hash is not executable hash. User must provide the exact IPA to independently reproduce executable hash and binary-derived evidence.
- Swift native bridge and Package.swift conditional link exist, but Cargo.lock, dependency/license inventory, generated XCFramework, actual app runtime wiring, and iOS compile/link proof remain.
- Permission-bearing Host APIs, guest buffers, app startup callsite for recovery gate, concrete .bedatapack adapter, Game Adapter hook/layout/thread/lifetime/reversibility proof remain.
- Host IPA/app update install/sign backend and secure Keychain anti-rollback anchor remain.
- No Swift/Rust compiler, Cargo, tests, CLI, Mock Host, CI, XCFramework, IPA packaging, signing, installation or device validation was run. Conditional build authorization remains inactive.


## 2026-12-30 final parallel pass checkpoint

Implementation repo: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`
Current source head: `be2d47c33257658298cf97e1a47ff82a4d3508a3`

### Latest additions
- Added mandatory `BeModHostStartupRecoveryGate` and required it in `BeModWasmModRuntimeManager`. Before the first MOD instance is created, the gate passes any pending update record to a component-aware restore callback. If restoration fails, the gate stays closed. Tests were added for gate ordering and retry behavior; not run.
- Added `BeModWasmModRuntimeManager` to own one active session per MOD ID, explicit start/stop, bounded log drain, and pruning after quarantine. Session teardown persists ready/discovered transitions. Package rejection disables that identity; quarantine/failed states are never reset by ordinary teardown.
- Runtime ABI v2 is now linked conditionally through SwiftPM: Package.swift detects the generated `Runtime/BeModWasmRuntime/dist/BeModWasmRuntime.xcframework`, adds the binary target for iOS, and enables `BEMOD_WASM_RUNTIME_LINKED`. Added `include/module.modulemap`. The XCFramework itself is not generated yet.
- Main executable export inspection added: `MachOFrameworkInspector.inspectExecutableExports` reads LC_SYMTAB and dyld export trie for all arm64 slices, returns common exported symbol names, caps evidence symbols at 100,000, and exposes count/names in `bedrock-ipa-inspect` JSON. It does not infer addresses, layouts or safe hooks.
- Update health now has a startup barrier; signed MOD update path includes feed verification, bounded download, compatibility/package/permission preflight, deferred sequence commit, and health-gated activation/rollback.
- .bedatapack application remains behind a trusted adapter evidence gate and receipt orchestration; no concrete Minecraft resource adapter exists.

### Unresolved blockers
- Cargo.lock and transitive license inventory; build Rust for arm64 iOS/simulator; generate and link XCFramework; compile/link the Swift bridge and verify app target integration.
- Full permission-bearing Host API imports and guest buffers; actual injected host startup must instantiate the runtime manager with a real component-aware restore callback.
- Secure Keychain anti-rollback anchoring and actual app/IPA updater/sign/install backend.
- Concrete .bedatapack resource pack adapter and actual Minecraft resource activation.
- Exact original Minecraft 1.26.71 IPA bytes. Library has the static analysis PDF only. It reports archive hash `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`, bundle ID `com.mojang.minecraftpe`, version `1.26.71`, arm64, Mach-O UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`, and 3,689 exported symbols; it does not supply the original IPA bytes or extracted executable SHA-256. IPA archive hash is not executable hash. Exact IPA upload is required to complete binary evidence and any Game Adapter.
- No Swift/Rust compiler, Cargo, tests, CLI, Mock Host, CI, XCFramework, IPA packaging, signing, installation or device validation has been run. All new tests are source only. Conditional build permission remains inactive until all blockers are resolved and source review is complete.


## 2026-12-30 follow-up: a-Shell IPA workflow and runtime import correction

Implementation repo: `370kanato/Bedrock-iOS-ModLauncher`
Branch: `feature/bemod-settings-files-optimization-20261229`
Latest source commit at this checkpoint: `c4f0c7a0190fef1aaf79125c2a7af6341e1b4d0b`

- Source audit found a contradictory Rust guard: the runtime rejected every module import before reaching its intended `bemod.log` allowlist. Removed the unconditional rejection; only the explicitly negotiated `bemod.log` import now passes the name/namespace/API-mask gate, and the linker remains responsible for exact signature validation. Commit: `d9ee284b526e57d3aeb1857f7341e682f6242268`. This is source-only and not compiled/tested.
- Added `Tools/inspect_minecraft_ipa.py`, a Python 3 read-only inspector intended for a-Shell. It streams the IPA archive SHA-256 in 1 MiB chunks, reads the app Info.plist and main executable from the ZIP, selects the arm64 Mach-O slice, and reports executable/slice hashes, UUID, __TEXT hash, load commands, and exported symbols. It does not prove private function semantics, layouts, thread safety, object lifetime, or reversible hooks.
- Added `docs/A_SHELL_IPA_INSPECTION.md` with commands to run the inspector on-device and share only `minecraft-evidence.json`, not the large IPA.
- Updated `docs/ENGINEERING_STATUS.md`: Wasmi source exists but only logging import is implemented; permission-bearing Host API and guest buffers, XCFramework, app runtime integration, Cargo.lock/license inventory and concrete game adapter remain incomplete.
- No cargo, compiler, tests, build, XCFramework, signing, packaging, install or device validation was run. Conditional build authorization is still inactive.
- The a-Shell report has not yet been produced; user must run the documented command and share only its JSON output. Concrete Minecraft Resource Adapter and game API implementation must wait for exact target binary evidence.


## 2026-12-30 a-Shell IPA inspection follow-up

- User confirmed the original target IPA is present in a-Shell Documents, so an upload to ChatGPT is unnecessary:
  `Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa` (674 MB).
- ZIP directory inspection (metadata only; no extraction) found:
  - `Payload/minecraftpe.app/minecraftpe`, uncompressed size 312,005,344 bytes.
  - `Payload/minecraftpe.app/Info.plist`, present.
- First inspector attempts produced an empty `minecraft-evidence.json`. The initial error was a missing path because the guessed filename was wrong. Later compound/redirection attempts returned no useful status/error file; do not assume the process completed or infer an OOM without evidence.
- Updated `Tools/inspect_minecraft_ipa.py` to stream the executable member into a temporary file in 1 MiB chunks and inspect it through a read-only mmap rather than `archive.read()` loading the full 312 MB executable into Python memory. Also adjusted mapped-buffer handling and export-trie NUL parsing. Commits made on `feature/bemod-settings-files-optimization-20261229`: `adffd87cc575e36d538171344352d636652c8b7f`, `a230aa4c7babca8b726c4c3b615704e662798dae`.
- GitHub fetch confirms the branch source contains the mmap and export-trie changes. However, a-Shell curl reported downloading only 8,871 bytes, which appears inconsistent with the current fetched source length; possible stale/raw URL cache or a different file revision. Must verify downloaded script on-device before retrying. Use a cache-busting query parameter with the latest commit SHA and check file size or grep for `mmap`.
- Last retry still produced an empty JSON; the attempted `minecraft-inspection-error.txt` was not present, and the follow-up JSON parse failed at byte 0. Root cause is not yet established. Next step: refresh the script with a cache-busting URL, verify its contents, then run the Python command alone without shell redirection/compound chaining so any exception is visible directly. Only after successful completion inspect the JSON.
- User explicitly asked that project notes be kept updated continuously. Continue updating this GitHub memo after meaningful work.
- No Cargo, compiler, tests, build, XCFramework, signing, packaging, installation or device validation has been run. Conditional build authorization remains inactive until all known blockers are genuinely resolved.


## 2026-12-30 IPA inspector bug fix

- User refreshed the inspector from immutable commit `a230aa4c7babca8b726c4c3b615704e662798dae`; a-Shell confirmed `import mmap` and the mmap call are present.
- Running the refreshed script exposed a deterministic Python unpacking error: `too many values to unpack (expected 7)`.
- Root cause found by source inspection: the 64-bit Mach-O header format `<IiiIIIII` contains 8 fields (including the reserved field), but `parse_macho()` assigned the result to only 7 variables.
- Fixed by receiving the eighth field as `_reserved`. Source-only commit: `56de359db7c11b38e0b633fa30dbd50f22fe03e4` on `feature/bemod-settings-files-optimization-20261229`.
- This correction has not yet been executed on-device. Next step: download the script from commit `56de359db7c11b38e0b633fa30dbd50f22fe03e4` and rerun the same IPA inspection command. Do not interpret the IPA until a valid report is produced.
- No build, tests, signing, packaging, install, or device validation of the BeMod app was performed; build authorization remains gated on resolving all project blockers.


## 2026-12-30 IPA inspection succeeded

- User reran the inspector after the Mach-O header unpacking fix and supplied the end of a successful JSON report. The report contains a large exported-symbol list (including WebRTC logging template symbols) and Mach-O load-command records; the inspector reached normal report output rather than the previous unpacking exception.
- The visible excerpt does not include the report's leading metadata (IPA SHA-256, bundle identifier/version, executable and arm64-slice hashes, UUID, or __TEXT hash). Do not treat any values from the older feasibility PDF as verified for this current IPA. Request/extract the compact metadata section from the generated JSON before comparing target binaries.
- The export list is evidence of exported symbol names only. It does not establish private function semantics, signatures, object layouts, safe hook points, or a usable game API. Continue fail-closed: no game hooks or adapter activation from symbol-name matches alone.
- Inspector source fix is commit `56de359db7c11b38e0b633fa30dbd50f22fe03e4`; user has now demonstrated successful execution on the IPA. This is validation of the read-only inspection script only, not a BeMod app build or device validation.


## 2026-12-30 exact target IPA fingerprint confirmed

- User reran the read-only a-Shell inspector successfully. The previous empty JSON was caused by the earlier failed run leaving a zero-byte output file; the successful rerun produced a valid ~590 KiB JSON report. json.load succeeded.
- Verified report metadata:
  - IPA SHA-256: 9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654
  - IPA member: Payload/minecraftpe.app/minecraftpe
  - Bundle ID: com.mojang.minecraftpe
  - Bundle version/build: 1.26.71 / 1.26.71.01
  - Main executable size: 312,005,344 bytes; executable SHA-256: a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2
  - arm64 slice size/hash equal the executable size/hash above.
- The IPA archive SHA-256 exactly matches the prior feasibility report's target archive hash. This confirms the inspected IPA is the same archive identified by that report; the extracted executable hash is now independently measured from the user's local IPA.
- Inspector limitations remain explicit: exported names do not prove semantics or callable signatures; no private-symbol recovery, object layout, thread/lifetime, or rollback-safety proof; fingerprint match alone must never enable hooks.
- Next evidence step: inspect the compact mach_o metadata (UUID, __TEXT hash, load-command summary, exported symbol count) and compare it to the prior report. Avoid printing the full ~590 KiB symbol list. Then classify exports and investigate only candidate API surfaces with evidence; do not infer callable APIs from names alone.
- This was read-only binary inspection, not a BeMod build, test, CI run, package/sign/install, or device validation. Conditional build authorization remains inactive while engineering blockers remain.


## 2026-12-30 Mach-O identity and export-count cross-check

- User supplied the compact Mach-O summary from the successful local IPA report.
- Verified: arm64 cputype `0x100000c`, cpusubtype 0, MH_EXECUTE filetype 2, flags `0xa18085`.
- Mach-O UUID: `2420A368-8C38-342D-BB29-73DDDF3B0D73`.
- __TEXT segment SHA-256: `6e39ea75cd706de32b6ef0975a4303e7c989db4238ad16885e7fa0c2ab081e33`.
- Exported symbol count: 3,689.
- These UUID and export-count values agree with the prior feasibility report. The IPA hash also agrees (recorded in the immediately preceding checkpoint). The __TEXT hash is now independently recorded from the user's local inspection.
- Load-command inventory includes segment commands (`0x19`), symbol table (`0x2`), dylib loads (`0xc`), UUID (`0x1b`), build/version commands and other standard Mach-O metadata. The current inspector output reports command IDs/sizes, not the full dependency names or segment details.
- Next: classify the 3,689 exported names by likely game-domain terms and inspect a small, bounded candidate list. Treat all names as hypotheses only; no callable signature, object layout, thread/lifetime, or safe hook is established. Do not enable hooks from fingerprints or names.
- Still no BeMod app build/test/CI, XCFramework generation, IPA packaging/signing/install or device validation. Conditional build authorization remains inactive until blockers are resolved.


## 2026-12-30 — Minecraft 1.26.71 exported-symbol candidate review

- User successfully regenerated `minecraft-evidence.json` from `Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa`; JSON parses correctly (about 590 KB). The earlier zero-byte file was a failed/empty redirected output and was replaced by a successful run.
- Verified metadata remains: bundle `com.mojang.minecraftpe`, version `1.26.71`, build `1.26.71.01`; executable SHA-256 `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`; Mach-O UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`; __TEXT SHA-256 `6e39ea75cd706de32b6ef0975a4303e7c989db4238ad16885e7fa0c2ab081e33`; 3,689 exported symbols.
- User ran keyword filtering for Player, LocalPlayer, Actor, Entity, Level, World, Dimension, Block, Item, GameMode, ClientInstance, Render, Renderer, Camera, Mob, Inventory. `Player` matches only `PlayerMessaging`; `Actor` matches shown are V8 `FactoryBase` internals; `Entity` matches are Renoir/Cohtml identity-matrix symbols; `Level` matches are Abseil/WebRTC/Cohtml; `Block` matches are V8/WebM/FM​​OD/WebRTC; `Item` matches are Cohtml/Csl/FM​​OD/V8; `Render`/`Renderer` matches are Cohtml/Renoir UI rendering. No matches for `LocalPlayer`, `World`, `Dimension`, `GameMode`, `ClientInstance`, `Camera`, `Mob`, or `Inventory`.
- Interpretation: current exported-name evidence does not identify callable Minecraft gameplay APIs. Keyword hits are mostly unrelated embedded engine/UI/media-library symbols and must not be treated as game API proof. Export names alone cannot establish semantics, signatures, object layouts, thread affinity, lifetime, or rollback safety. Keep game-hook activation fail-closed; no hook may be enabled from the IPA fingerprint or keyword matches alone.
- Next investigation: improve evidence beyond exported-name substring matching (e.g. inspect load-command dylib dependencies and segment/section metadata; evaluate whether any legitimate public/official integration surface exists). Any binary-derived candidate remains untrusted until semantics, ABI, lifetime, and thread constraints are independently established. No build/test/IPA packaging/device validation was run as part of this inspection.


## 2026-12-30 — IPA inspector expanded for dependency and section evidence

- Updated `Tools/inspect_minecraft_ipa.py` on `feature/bemod-settings-files-optimization-20261229` (commit `db897eee91aef1a88dcbb6d85bacc2a1a48e004e`).
- Added bounded parsing for `LC_LOAD_DYLIB`, weak/re-export/upward/lazy dylib commands, `LC_RPATH`, and `LC_BUILD_VERSION`.
- Added `LC_SEGMENT_64` metadata and each `section_64` name/address/size/file offset/alignment/relocation count/flags. The parser validates section count against command size before iterating.
- The report now includes `dylib_dependencies`, `rpaths`, `build_version`, and `segments` while retaining existing fingerprint and exported-symbol fields. This is source-only work; no script execution, build, test, package, signing, install, or device validation was performed by the assistant.
- User should fetch the updated script and rerun it against the same IPA to produce an expanded JSON report. The next review will classify linked libraries (system vs bundled/third-party) and inspect section names/layout for potentially relevant evidence. These metadata still do not establish callable game APIs, ABI contracts, object lifetimes, or safe hook points.


## 2026-12-30 — Expanded Minecraft IPA evidence generated on device

- User fetched the updated `Tools/inspect_minecraft_ipa.py` and successfully ran it against `Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa` in a-Shell.
- Output `minecraft-evidence-expanded.json` was created at 605 KB (reported by `ls -lh`). This confirms the expanded inspector completed sufficiently to produce a non-empty output file; JSON parsing and metadata contents have not yet been shown, so do not claim validation of its contents.
- Next required evidence: validate JSON and extract compact summaries of `dylib_dependencies`, `rpaths`, `build_version`, and segment/section names/sizes. Continue source-only; no BeMod build/test/package/sign/install/device validation.


## 2026-12-30 — Expanded Minecraft IPA evidence validated

- User parsed `minecraft-evidence-expanded.json` successfully (`JSON OK`) after running the expanded read-only inspector against the same local 1.26.71 IPA.
- Confirmed identity: bundle `com.mojang.minecraftpe`, version/build `1.26.71` / `1.26.71.01`, UUID `2420A368-8C38-342D-BB29-73DDDF3B0D73`.
- Dylib dependency inventory includes bundled `@rpath` frameworks `PlayFabMultiplayerFramework_iOS`, `HttpClient`, `xsapi-c`, `Xal`, and `MinecraftSwift`; system dependencies include AudioToolbox, AVFoundation, CoreFoundation, CoreServices, OpenGLES, Photos, Security, StoreKit, GameController, UserNotifications, CoreHaptics, Metal, Foundation, MetalKit, WebKit, CoreGraphics, CoreTelephony, SystemConfiguration, QuartzCore, UIKit, CoreText, ImageIO, AppTrackingTransparency, and system libraries. `LC_RPATH` is `@executable_path/Frameworks`.
- `LC_BUILD_VERSION` reports platform value 2, minimum OS raw value 917504 (iOS 14.0 encoding), SDK raw value 1704192, and one build tool record. Keep raw values in evidence; do not infer more than the fields establish.
- Segment/section inventory confirms a large `__TEXT,__text` section (263,917,648 bytes), Objective-C metadata sections (`__objc_classlist`, `__objc_methlist`, `__objc_methname`, `__objc_classname`, `__objc_ivar`, etc.), and data/const/linkedit segments. This supports a next read-only investigation of Objective-C metadata and strings/references, but does not itself reveal a supported game API.
- The earlier exported-name keyword scan remains inconclusive for gameplay: matches were largely PlayerMessaging, V8, Renoir/Cohtml, WebRTC, WebM, and FMOD symbols; no clear LocalPlayer/World/Dimension/GameMode/ClientInstance/Camera/Mob/Inventory exports. No callable gameplay API, signature, layout, thread affinity, object lifetime, or rollback-safe hook has been proven.
- Engineering decision: keep all game-hook activation fail-closed. Do not use IPA fingerprint, linked framework names, Objective-C section presence, or keyword matches as authorization to call or hook game internals.
- Next source/evidence-only investigation: inspect bounded Objective-C class/protocol/selector metadata and relevant string cross-references, and assess official Minecraft/Bedrock integration surfaces where available. Continue without building/testing the BeMod app or packaging/signing/installing an IPA while blockers remain.
- This inspection validates the a-Shell evidence report only; it is not a BeMod app build or device validation.


## 2026-12-30 — Objective-C metadata inspection added to IPA tool

- Updated `Tools/inspect_minecraft_ipa.py` on `feature/bemod-settings-files-optimization-20261229` with bounded extraction of NUL-terminated strings from `__objc_classname`, `__objc_methname`, and `__objc_methtype` sections. The JSON now includes `mach_o.objc_metadata` entries with section name, string count, and extracted strings.
- Extraction validates section file bounds, caps each section at 20,000 strings, and caps individual string length at 512 bytes. The small section is copied to `bytes` before using `.find`, because the parser receives a memoryview for the arm64 slice.
- Source commits: `ddd04a4a46d65fe863a6b6c95e6d094ef747f946` (initial metadata extraction), `fbb93764e47497afad30f86198474750eac32eba` (memoryview compatibility correction). Latest script blob: `a7d83981dc65b7a82f4ecf24dd9ea1778dc1154d`.
- This is source-only and has not yet been run on the user's IPA. It does not resolve pointer-based Objective-C class/protocol metadata, class-to-method references, or prove callable gameplay APIs. Next: user runs the revised read-only inspector and shares compact `objc_metadata` summaries for classification. No BeMod app build/test/CI or IPA packaging/signing/install was performed.


## 2026-12-30 — Objective-C metadata extracted from exact Minecraft 1.26.71 IPA

- User ran the revised read-only inspector successfully and validated `minecraft-evidence-objc.json` (`JSON OK`; bundle `com.mojang.minecraftpe`, version `1.26.71`). The output included 3,922 `__objc_methname` strings and 246 `__objc_classname` strings.
- Minecraft/host-app-looking class names include `minecraftpeViewControllerImpl`, `minecraftpeAppDelegate`, `minecraftpeAppDelegateBase`, `minecraftpeViewController`, `minecraftpeViewControllerBase`, `ApplicationInit_Apple`, `BedrockExtensions`, `DocumentManager_iOS`, `GameControllerHandler_apple`, and `KeyboardAndMouseHandler_apple`. Other names clearly include UIKit delegates and SDK classes (e.g. Braze `ABK*`, StoreManager, LicenseVerifier), so names must be classified by ownership before use.
- Potentially relevant selectors/ivar names include `getMinecraftGame`, `_minecraftGame`, `mCreateGame`, `queueToGameThread:`, `setLevel:`, `gameControllerHandler`, and `resourcePath`; these are investigation leads only. Objective-C method-name strings are global and are not by themselves proof of receiver class, signature, accessibility, or safe invocation. The output shown did not include a full method-type/class-reference mapping.
- Next: inspect complete `__objc_methtype` strings and use pointer/reference metadata to associate candidate selectors with their declaring classes and ivar types. Specifically determine whether `getMinecraftGame` / `queueToGameThread:` belong to app-owned bridge classes and what exact signatures/ownership/thread semantics apply. Do not invoke these APIs or enable hooks based on names alone.
- No BeMod app build/test/CI, Cargo/XCFramework, IPA packaging/signing/install, or device validation was performed. GitHub engineering status and freeze checklist are updated separately.


## 2026-12-30 — Full Objective-C class-name and method-type output reviewed

- User supplied the complete extracted `__objc_classname` list (246 strings) and `__objc_methtype` list (15 strings) from the exact Minecraft 1.26.71 IPA.
- App/Bedrock-looking names include `minecraftpeViewControllerImpl`, `minecraftpeAppDelegate`, `minecraftpeAppDelegateBase`, `minecraftpeViewController`, `minecraftpeViewControllerBase`, `BedrockExtensions`, `ApplicationInit_Apple`, `DocumentManager_iOS`, `GameControllerHandler_apple`, and `KeyboardAndMouseHandler_apple`. The same list includes UIKit protocols/classes and third-party Braze/ABK SDK symbols; do not assume all names are Minecraft-owned.
- The method-type section contains 15 generic encodings, including `v16@0:8`, `v24@0:8@16`, `v32@0:8@16@24`, `B16@0:8`, and block/pointer forms. They are not mapped to selectors/classes in the current report.
- Candidate selectors/ivars previously found (`getMinecraftGame`, `_minecraftGame`, `mCreateGame`, `queueToGameThread:`, `setLevel:`) remain unverified investigation leads. No class ownership, exact signature association, object lifetime, thread contract, or safe rollback semantics have been proven.
- Next: implement a bounded Objective-C metadata cross-reference parser for class/protocol/method/ivar records, with explicit handling of arm64 chained fixups and relative method lists; never treat unresolved encoded pointers as raw file offsets. Keep game hooks fail-closed.
- No BeMod build/test/CI, Cargo/XCFramework, IPA packaging/signing/install, or device validation was performed.


## 2026-12-30 — Objective-C section-map inspector extended

- After reviewing the complete class-name/method-type output, updated `Tools/inspect_minecraft_ipa.py` on `feature/bemod-settings-files-optimization-20261229` (commit `2062f39fa92fa738ca8fc05a75224ed772af51d6`, blob `8af6a149dbe840dba123d4a543ddfbfd7d6a5d1c`).
- New JSON fields: `mach_o.objc_sections` (all Objective-C section descriptors with VM address/size/file offset/alignment/relocation count/flags) and `mach_o.dyld_chained_fixups` (payload file offset/size when `LC_DYLD_CHAINED_FIXUPS` is present, with bounds validation).
- This deliberately does not decode chained pointers or assume raw pointer values are file offsets. It is preparatory evidence for selecting a correct arm64 pointer-resolution strategy; no selector-to-class association or callable API is established.
- Next user-side step: fetch the updated script and rerun the read-only inspection on the existing IPA, then share compact output for `objc_sections` and `dyld_chained_fixups`. No BeMod build/test/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation was run.


## 2026-12-30 — Target IPA Objective-C section map received; chained-fixups parser advanced

- User ran the section-map inspector successfully. Key section sizes: `__objc_classlist` 1,392 bytes; `__objc_const` 61,680; `__objc_methlist` 40,380; `__objc_selrefs` 23,568; `__objc_ivar` 2,460. Other relevant sections include `__objc_catlist`, `__objc_protolist`, `__objc_classrefs`, `__objc_superrefs`, and `__objc_data`.
- `LC_DYLD_CHAINED_FIXUPS` payload exists at file offset 304,889,856, size 699,328 bytes. This confirms chained fixup metadata must be understood before safely interpreting pointer-bearing Objective-C structures.
- Updated `Tools/inspect_minecraft_ipa.py` to parse bounded fixups header and starts-in-image/starts-in-segment metadata (version, offsets/formats, per-segment pointer format, page size, segment offset, page count/start entries). Commit `6272908bc11001169c96d4c310a52362f5d5fb5a`, blob `e9fe32c9e423b8b1449eec751742c0ac25fe24d7`.
- Important limit: the new parser does not decode individual pointer chains or claim Objective-C method ownership. Next step is to capture the actual pointer-format metadata from a-Shell, then implement only the format(s) actually present with strict bounds and explicit unsupported cases.
- No BeMod build/test/CI, Cargo/XCFramework, IPA packaging/signing/install, or device validation was performed.

## Raw chained-pointer decoding added (2026-12-30)

- User supplied the target IPA fixups metadata: version 0; imports_count 5,484; segment records 2 and 3 present; both use pointer format 2 with 16 KiB pages (481 and 107 pages respectively). This identifies `DYLD_CHAINED_PTR_64` as the first format to support; it does not by itself identify Objective-C object pointers or callable game APIs.
- Updated `Tools/inspect_minecraft_ipa.py` to walk format-2 pointer chains using the `next` field (4-byte stride), handle page multi-start overflow entries, distinguish bind/rebase raw fields, cap traversal and samples, and report unsupported formats or bounds/cycle errors. It deliberately does not resolve runtime addresses or infer callable APIs.
- Source commit: `0a2df1f6481ab6ec03426281950643abf02e7595`. This is a source-only change; it has not yet been run against the IPA. User should fetch this exact commit and share compact decode counts/status/errors and a few samples.
- No BeMod build, tests, CI, Cargo compile, XCFramework, IPA packaging/signing, installation, or device validation was performed. All freeze gates remain open.

## 2026-12-30 — chained pointers decoded; Objective-C slot evidence next

- User ran `inspect_minecraft_ipa.py` at commit `0a2df1f6481ab6ec03426281950643abf02e7595` against `Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa`.
- Exact result: `raw_pointer_words_decoded`, 779,585 pointer words, 43,014 binds, 736,571 rebases, no unsupported segments, no errors. Interpretation remains raw fields only; no callable API is established.
- Added Objective-C aligned pointer-slot evidence collection to `Tools/inspect_minecraft_ipa.py`, source commit `20a7ed08df7579f8fe0c878d777558d21f71f167` (blob `e873179d89bd64a763aa16ce492d44f6c62c652d`). It collects bounded raw pointer words by Objective-C section, not resolved addresses or API claims.
- Next user-side step is to run the new inspector and share per-section counts plus selected samples. No builds/tests/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation were performed; freeze gates remain open.

## 2026-12-30 — Objective-C pointer evidence and class metadata extractor

- User supplied results from the `20a7ed08...` inspector: 779,585 chain words (43,014 binds, 736,571 rebases), zero errors; ObjC slot counts: classlist 174, catlist 10, protolist 24, objc_const 4,546, selrefs 2,946, classrefs 279, superrefs 143, objc_data 1,392.
- Added bounded classlist → class_t → class_ro_t name extraction in `Tools/inspect_minecraft_ipa.py`. Observed classlist rebase targets numerically align with the `__DATA,__objc_data` VM address range, so targets are treated as absolute VM addresses and mapped through file-backed segment ranges. Initial draft's extra image-base addition was corrected before user validation.
- Source commit `5343451e8abe19867f257d728c09a32874e46916` (blob `1d76d2a95b32fc6d8fd284607b7333e2b110111c`) has not yet been run against the IPA. Need inspect resulting class names/errors before proceeding to method-list parsing.
- No builds/tests/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation were performed.


## 2026-12-30 Objective-C class metadata and method-list progress
- User successfully ran the inspector at commit `5343451e8abe19867f257d728c09a32874e46916` on the exact Minecraft 1.26.71 IPA.
- Result: Objective-C classlist entries 174, class records 174, named classes 174, errors 0. Confirmed names include `minecraftpeViewControllerImpl`, `minecraftpeAppDelegate`, `GameControllerHandler_apple`, `KeyboardAndMouseHandler_apple`, and other app/framework classes.
- The prior chained-fixup result remains 779,585 pointers (43,014 binds; 736,571 rebases), zero errors. Objective-C pointer-slot counts are section slot counts, not API proof.
- Added bounded Objective-C method-list extraction for small relative and large pointer forms, selector/type-encoding strings, and implementation-address metadata. Commits: `ba0678667f46c198e0a982ae17fe9b2c844b66f1`, followed by correction `b96376619892384a6fd030c4c7feff8a92c6b1f4` for indirectable selector pointer handling.
- Method-list parser has not yet been run against the IPA; user output is pending. Do not infer safe hooks or callable APIs from static metadata alone.
- Build/test/CI/sign/install freeze remains active until all identified blockers are resolved.


## 2026-12-30 Objective-C selector decoding diagnosis
- User ran inspector commit `b96376619892384a6fd030c4c7feff8a92c6b1f4`: 174/174 class names still extracted with zero class metadata errors, but the method selector strings were visibly garbled. Treat all those selector strings as invalid; do not infer method semantics or APIs from them.
- Added small-relative method-pointer diagnostics to `Tools/inspect_minecraft_ipa.py`: signed relative offset, field address, computed target, indirect flag, indirect-slot file offset and raw word, decoded slot pointer, and resolved address. Source-only commit: `dcf83503bfa76d2bd36e4bd138ea6720f91446bb`.
- Next step: user runs this exact revision on the same IPA and shares compact diagnostic output for the first several entries of `minecraftpeViewController`, `GameControllerHandler_apple`, or `DocumentManager_iOS`. Fix pointer interpretation only after reviewing raw evidence.
- No build, test, CI, Cargo compile, XCFramework, IPA packaging/signing, installation, or device validation occurred. Conditional build freeze remains in force.


## 2026-12-30 — selector indirection diagnosis and correction
- User ran inspector commit `dcf83503bfa76d2bd36e4bd138ea6720f91446bb` on the exact Minecraft 1.26.71 IPA and supplied diagnostics for `DocumentManager_iOS`, `GameControllerHandler_apple`, and `minecraftpeViewController`.
- Sample selector relative targets (for example `0x11212bf38`, `0x112127188`, and `0x1121271b0`) fall within the previously mapped `__DATA,__objc_selrefs` VM range. The parser treated these pointer slots as direct NUL-terminated strings, explaining the garbled output. Do not treat prior selector strings as valid.
- Updated `Tools/inspect_minecraft_ipa.py` to detect relative selector targets inside `__objc_selrefs` and dereference the chained pointer slot before reading the string. Source commit: `28676a419731ebd09aa8440e560fb5a491568b6f`.
- Updated project records: `docs/ENGINEERING_STATUS.md` commit `754c9d2e6aad2227564e6b77badec4dfb3947e7a`; `docs/FOUNDATION_FREEZE_CHECKLIST.md` commit `ec115b42dacdcaf7d640037e98cd4f6ace0f4afa`.
- Next user action: run the exact `28676a4` inspector against the same IPA and share readable selectors plus diagnostics/errors. This correction is source-only and unvalidated. No builds/tests/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation. Build freeze remains active.


## 2026-12-30 — User validated Objective-C selector decoding correction

- User ran inspector commit `28676a419731ebd09aa8440e560fb5a491568b6f` on the exact Minecraft 1.26.71 IPA; JSON output: `minecraft-evidence-objc-fixed.json`.
- Three classes decoded successfully with no reported errors: `DocumentManager_iOS`, `GameControllerHandler_apple`, and `minecraftpeViewController`.
- Readable selector examples: `loadFromContents:ofType:error:`, `data`, `setData:`; `onConnectController:`, `onDisconnectController:`, `setupController:`, `processButton:withState:`, `processStick:x:y:`; `viewDidLoad`, `pickSkinImage:`, and image-picker delegate methods.
- The section-aware `__objc_selrefs` dereference correction is now supported by user-run evidence for these samples. Type encodings look plausible but do not prove full ABI, semantics, object lifetime, thread affinity, or safe calls.
- Next: compact summary across all 174 class records; classify app/Bedrock classes versus UIKit/third-party SDK classes; then inspect protocol/ivar cross-references with bounded pointer validation. Do not activate game hooks based on metadata names.
- Build/test/CI/Cargo/XCFramework/IPA packaging/signing/install/device freeze remains active until all identified blockers are resolved.


## 2026-12-30 — Parallel build-readiness audit

- Active project branch after the latest source-only audit: `feature/bemod-settings-files-optimization-20261229`, HEAD `8a128db61c513290ae17bf9943153f7b89b28c3f`.
- Corrected Minecraft 1.26.71 factory-window interpretation: `0x10001e410` is a distinct callable/result/cleanup routine; `0x10001e468` invokes the runtime `mCreateGame` target; it does not directly store to `_minecraftGame`. The `startApp` virtual call at byte offset `+0xf8` remains unidentified. `getMinecraftGame` is borrowed; `shutdownApp` clears game/platform pointers before destruction; main-thread queue semantics remain unproven.
- Fixed the ARM64 partial decoder's 14 SP-base LDP/STP misdecodes and added LDAXR/STLXR decoding. Regression tests were added but not run.
- Fixed WASM normal-disable stop-hook rejection; aligned fixed stack/payload/instance ceilings, added manager instance enforcement, rejected unsupported wall-clock deadlines, and restricted session construction behind the manager. Tests were added but not run.
- Fixed iOS manual build workflow Core source list, conditional Rust static-library linking, Bash 3.2 argument-array handling, and static-library link order. Workflow not run.
- Corrected WASM project template metadata and updater/permission UI documentation. `.bemod` permission consent/revocation UI exists, but Rust still only exposes logging; no permission-bearing dispatcher exists.
- Remaining blockers: missing Cargo.lock/XCFramework; WASM runtime not app-integrated; no game APIs or safe +0xf8 target; no concrete .bedatapack resource adapter; updater roots/Keychain anti-rollback/startup health recovery not integrated; no current-branch validation.
- Full session record: [SESSION_2026-12-30_BUILD_READINESS_PARALLEL_AUDIT.md](SESSION_2026-12-30_BUILD_READINESS_PARALLEL_AUDIT.md).
- Build/test/CI/Cargo/XCFramework/IPA/sign/install/device freeze remains active.


## 2026-12-30 — Factory-window and helper-analysis expansion

- Re-opened the Library's `minecraft-factory-window.json` and follow-up static-analysis PDF. Confirmed `0x10001e410` is a distinct `LC_FUNCTION_STARTS` function, range `[0x10001e410, 0x10001e628)`.
- `0x10001e468` is `blr x11`, invoking a runtime target loaded from the erased `mCreateGame` callable target's internal +0x10 slot. It is not a fixed VA, Objective-C method, or game-object vtable call. Logical type is `std::move_only_function<std::unique_ptr<IMinecraftGame> ()>`; concrete target and hidden-result ABI remain unresolved.
- Correct distinction: factory callable invocation is inside the separate function at `0x10001e410`; `startApp` ends before that and separately calls the game's vtable byte offset `+0xf8` at `0x10001e3fc`.
- Added `Tools/disassemble_macho_functions.py` to emit bounded full-function windows for selected VAs using `LC_FUNCTION_STARTS`, raw ARM64 words, and direct-BL target summaries. Commit `fc048cde40228d24411307fe5e5146620ce10966`.
- Updated `Tools/run_ipa_one_shot_report.py` to fetch the analyzer from that immutable commit and automatically inspect factory/cleanup helpers, queue constructor/destructor helpers, `enqueueForMainThread:`, `getMainThreadQueue`, and shutdown helper. Commit `47141a4bc846818d219ab6bdbf8af0d6626352dc`.
- Updated engineering status with the refined evidence and source audit: commit `69eb34045067dc4e692ce7155f8559ffcea01890` (feature branch).
- The new deep helper pass has not yet been run against the IPA. No build/test/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation occurred; freeze remains active.


## 2026-12-30 — Bootstrap source audit findings

- Current Bootstrap schedules its constructor follow-up using Apple's GCD `dispatch_get_main_queue()`. This is not Minecraft's `mMainQueue` member and does not prove the game's consumer thread or tick/render ordering.
- Bootstrap registry mutation and MOD lifecycle callbacks are main-thread-only at the host layer. This does not establish that Minecraft game objects are safe to access on that thread.
- Current draft MOD ABI exposes host logging, host bundle-version metadata and MOD storage. `get_game_version` is NULL; no exact Minecraft executable fingerprint gate is wired into Bootstrap activation, and no game API/event/render/input hook is exposed.
- ModMenu's UIKit overlay is installed from the main dispatch queue and is a host UI integration, not a gameplay API.
- The source has retained CFBundle records, reverse-order callback cleanup and transactional load rollback, but these remain source-level observations until the frozen build/test/device gate is reopened.
- Engineering status source audit and factory-window refinement: [69eb34045067dc4e692ce7155f8559ffcea01890](https://github.com/370kanato/Bedrock-iOS-ModLauncher/commit/69eb34045067dc4e692ce7155f8559ffcea01890).


## 2026-12-30 — Parallel BeMod completion work continued

- Active development branch: feature/bemod-foundation-integration-20261230. Latest BeMod source-audit checkpoint commit: 945ac394bab5eda07288e51cd28bee42358b0c34.
- Queue evidence refinement: mMainQueue is identified in the supplied Deep Analysis 10 report as MPMCQueue<std::function<void()>>, object offset 184, reported size 616. Constructor 0x10002082c; destructor 0x100020754; queue operation candidate 0x100022418. The operation uses exclusive atomic sequences, retries, allocation and helper 0x100022be4. It is strong evidence of a concurrent queue, but enqueue/dequeue identity, exact node/callable layout and consumer thread remain unproven.
- Added Tools/trace_minecraft_indirect_branches.py. It inventories BLR/BR sites across __TEXT,__text, associates function windows from LC_FUNCTION_STARTS, and best-effort traces ADRP/ADD/MOV/LDR target-register provenance without Capstone. Candidate slot VAs are not treated as proven targets.
- Integrated that scanner into Tools/run_ipa_one_shot_report.py, pinned analyzer dependencies to immutable commit d381bb1d463ba74cde3491704279bbdb028bf4f4. The one-shot output cap is 5,000 indirect branch sites with 24 preceding and 8 following instructions per site; the scanner uses packed 32-bit instruction storage to reduce memory use on a-Shell.
- Exact a-Shell command from Documents:
  python3 Tools/run_ipa_one_shot_report.py "Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa"
  Output folder: BeMod_IPA_OneShot_Report. This is the remaining external evidence input needed to classify new indirect branch callsites and candidate target registers. No iPhone local files were accessed or changed by ChatGPT.
- Source hardening: BeModGameEventDispatcher registration flags are set before adapter-owned setters, ensuring rollback attempts nil-handler cleanup after a setter partially installs then throws. Added regression test source for partial Tick and Render registration failures.
- WASM lifecycle hardening: BeModWasmRuntimeSession.stop now holds a recursive lifecycle lock across snapshot clearing, bemod_on_stop, and handle destruction, preventing a concurrent invocation from entering the former gap. Added a regression test source for concurrent stop/invoke exclusion.
- Performance: event-only MODs no longer trigger game snapshot JSON encoding, entity-array trimming, or process-memory sampling. Added a regression test source for this fast path.
- Added cross-workstream audit to docs/BEMOD_FOUNDATION_COMPLETION_PLAN.md: queue/thread boundary, indirect callers, hook teardown/lifetime, F3/Culling/API capability status, WASM/SDK/Store/Mod Menu readiness, and performance measurement requirements.
- CLI command audit: current BeModPackageCLI supports init/build/test/doctor/pack/inspect/validate. Its test command is a Python Mock Host self-test, not Minecraft integration. doctor checks clang and python3 and prints a wasm32-target reminder. There are no sign/publish/docs subcommands in this CLI source. Store signature verification and catalogue distribution are separate tooling.
- No build, compile, tests, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation was performed. All newly added tests remain unexecuted. Build/test freeze remains active.
- Next critical step: run the updated one-shot IPA static analysis on the user's exact IPA, then use its indirect_branches output and the already known MPMC queue helper windows to classify producer/consumer/callback execution paths. Do not implement a concrete Minecraft adapter or enable hooks until thread, ABI, object lifetime and reversible teardown are proven.


## 2026-12-30 — Indirect-branch scanner decoder correction

- User supplied the exact failure from the first updated one-shot IPA run: Tools/trace_minecraft_indirect_branches.py called the shared decode() function, which raised KeyError: 3 at the unsigned-immediate load/store opcode mapping in disassemble_minecraft_lifecycle.py. The scanner stopped while formatting context instructions; the IPA itself was not shown to be malformed.
- Fixed the shared ARM64 partial decoder: opc=3 now emits PRFM, opc=2 emits the correct sign-extending LDRSB/LDRSH/LDRSW form, and unknown/reserved forms safely remain .word. This removes the failing dictionary lookup.
- Updated the one-shot runner to refresh dependencies from immutable decoder-fix commit fc7f9919ce7d57253c90a907326a730e99bbfacc, so the next run on a-Shell receives the corrected disassembler.
- BeMod source branch commit for decoder fix: fc7f9919ce7d57253c90a907326a730e99bbfacc. Runner pin update commit: 6d46c8d3b18c279b258a9b31f994810bc5405952. Completion-plan documentation update: eae6985359ed546a3f2f71992b5c7b8d45b8ecba.
- No tests or analysis rerun were performed here; build/test freeze remains active. User should rerun the existing command from Documents: python3 run_ipa_one_shot_report.py "Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa". Then inspect runs.indirect_branches. A successful scan only inventories indirect branch sites and candidate register provenance; it does not prove ABI, thread, queue-consumer identity, lifetime, or hook safety.


## 2026-12-30 — Follow-up: local one-shot runner remained stale

- User reran the root-level a-Shell command after the shared decoder fix, but received the exact same KeyError from the old decoder expression at line 174.
- Verified via GitHub fetch that both immutable decoder-fix commit fc7f9919ce7d57253c90a907326a730e99bbfacc and the active branch contain the corrected decoder. Therefore the repository source is fixed; the local a-Shell run did not refresh to it.
- Likely cause: the already-downloaded root-level `run_ipa_one_shot_report.py` was not replaced after its branch copy was updated, so it still pins analyzer downloads to the older d381bb1d463ba74cde3491704279bbdb028bf4f4 commit. Download the current branch runner into Documents root before rerunning. The current branch runner pins dependency refresh to fc7f9919ce7d57253c90a907326a730e99bbfacc.
- If needed, inspect `analyzer_dependencies["disassemble_minecraft_lifecycle.py"].sha256` in report.json to verify which source was actually downloaded. No IPA changes or tests/builds were performed; build/test freeze remains active.
- Completion-plan follow-up commit: c6d50d96a232d5f248c480f5332d917ecb6bc23c.


## 2026-12-30 — Targeted IPA indirect-call windows completed

- User refreshed the stale local dependency decoder from the active BeMod branch (15,263 bytes). The targeted disassembler then completed successfully and emitted seven function windows from the exact Minecraft 1.26.71 IPA.
- `startApp` at `0x10001e374–0x10001e410` calls a game-object vtable entry at byte offset `+0xf8` (`0x10001e3fc`). Its semantic identity and thread/ABI contract remain unknown.
- Separate function `0x10001e410–0x10001e628` invokes the runtime `mCreateGame`-associated erased callable at `0x10001e468`; concrete target and hidden-result ABI remain unresolved. It also contains virtual calls at `0x10001e48c`, `0x10001e4a4`, `0x10001e4e8`, `0x10001e548`, `0x10001e598`, and `0x10001e5d4`. Several are consistent with refcount-zero release/destruction paths; `0x10001e548` loads vtable byte offset `+0x100` but remains semantically unidentified.
- Cleanup window `0x10001e780–0x10001e8b4`: refcount-triggered virtual release at `0x10001e7cc`, virtual call at `0x10001e854`, and tail branch at `0x10001e8a0`. No safe hook contract follows from these patterns.
- Queue candidate `0x100022418–0x1000227e4` and adjacent function `0x1000227e4–0x100022b4c` both call helper `0x100022be4` (callsites `0x100022678` and `0x100022888`). This shared helper is the next queue-analysis priority. Queue operation roles and consumer thread remain unproven.
- `0x1000228fc` is a pointer-chain/vtable `+24` indirect call; queue-consumer relation is unproven. `0x100022dc0` uses vtable offset `+32` in a cleanup-like loop with deallocator calls. `0x100022ff4` is a refcount-zero virtual release path.
- Next: inspect `0x100022be4`, allocator/deallocator helpers `0x107c117c0`/`0x107c117c4`, release helper `0x107c21ed0`, then trace producer/consumer callers and thread drain path. Do not implement or enable hooks until ABI, thread affinity, lifetime and reversible teardown are established.
- Static read-only analysis only; no tests/build/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation. Build/test freeze remains active.


## 2026-12-30 — Queue helper and lifecycle windows expanded

- User ran the targeted disassembler against the exact Minecraft 1.26.71 IPA for queue helper `0x100022be4`, allocator/deallocator stubs `0x107c117c0`/`0x107c117c4`, release helper `0x107c21ed0`, and queue constructor/destructor `0x10002082c`/`0x100020754`. All six requested targets reported status `ok`; allocator/deallocator/release targets each resolve only to a 4-byte function window, so their implementation bodies are not available from this function-boundary output.
- Full destructor window `0x100020754–0x10002082c`: walks a linked structure via fields around offsets +0/+8/+24, dispatches an indirect vtable slot +0 on each node, then calls the deallocator. It also traverses additional structures rooted at object offsets +48, +40, and +24, with repeated deallocator calls. This is consistent with teardown of owned queue/storage structures; exact element semantics and ownership contract remain unproven.
- Constructor `0x10002082c–0x100020a2c`: initializes multiple object fields and many inline slots; establishes a pointer to an inline region at +24; initializes repeated slots from a global pointer; and allocates a region using a size calculation involving 1096 bytes and a loop that initializes per-entry fields. The function contains several undecoded raw ARM64 words, so exact layout/capacity semantics must remain provisional.
- Shared helper `0x100022be4–0x100022d14`: reads the existing storage pointer from object +96 and capacity/size-like state from +88; calculates a larger allocation size and calls allocator `0x107c117c0`; copies/moves existing slot contents in a loop; initializes additional slots; writes replacement storage/metadata back to the object; and updates the +88 state. This strongly resembles backing-storage growth/reallocation, not by itself enqueue or dequeue.
- The new helper evidence links both previously observed queue-operation candidates to a common capacity-management routine. It strengthens the MPMC queue interpretation but does not identify producer vs consumer, exact node/callable layout, or the thread that drains the queue.
- Next static-only step: inspect the full caller windows around `0x100022418–0x1000227e4` and `0x1000227e4–0x100022b4c` with argument/state tracking, and resolve the undecoded words in constructor/helper paths before assigning queue operation roles. Then trace the consumer/drain call chain to its thread/lifecycle boundary.
- No builds, tests, CI, Cargo, XCFramework generation, IPA packaging/signing, installation, or device validation were performed. The user's build/test freeze remains active.


## 2026-12-30 — exact IPA queue caller comparison

The full windows for 0x100022418 and 0x1000227e4 were captured. The former contains atomic retry/CAS-style loops and initializes a 104-byte allocation before calling shared helper 0x100022be4. The latter uses a different set of object fields and calls the same helper, plus an indirect vtable +24 call at 0x1000228fc. Shared helper 0x100022be4 allocates and appears to resize/migrate an internal slot array. Evidence supports concurrent queue/node management, but does not yet prove enqueue/dequeue roles, callback execution semantics, or thread affinity. Next analysis: decode remaining .word instructions, map object fields and xrefs, and trace the indirect callable invocation to a proven thread/lifecycle contract. Build and runtime validation freeze remains in force.


## 2026-12-30 — Exact-IPA follow-up function 0x100023a7c

- User supplied the remaining disassembly for function 0x100023a7c (function range 0x100023a7c–0x100023e4c). The pasted tail ends mid-instruction at 0x100023e40, so the final few bytes are not independently visible; the main control-flow and data-structure paths through 0x100023e3c are available.
- The function receives a manager/context in x0 and a second object in x1 (the known caller at 0x10001e644 passes the non-null result of 0x100022418 as x0 and its original x2 as x1). It updates a counter/slot structure rooted at manager offsets +32 and +64, and accesses a secondary backing array rooted at +96. It can invoke indirect methods from the object supplied through x1 (+16 and +24 vtable byte offsets are observed).
- The +96 structure is indexed and updated; the function calls 0x100022be4 to grow its backing storage, then stores x20 into a slot. This connects the function to the already identified storage-growth helper, but does not by itself establish whether this is a queue, free-list, registry, or task pool.
- The function also accesses manager +80 and performs multiple exclusive-load/store retry loops against fields around +16/+32 of that object. It tests and changes state around offsets +1072, +1080 and +1088 of a 1096-byte allocation. The allocation and atomic transitions are consistent with concurrent node/control-block management. A 1096-byte object is initialized on a slow path, then linked/recorded through the surrounding manager state.
- Combined with the direct caller at 0x10001e644, this is stronger evidence for a concurrent work-item/node management subsystem than the earlier isolated helper windows. However, producer vs consumer role, callback invocation meaning, queue-drain site, game-thread identity, and lifetime/teardown guarantees remain unproven. Do not label this as the Tick or Render queue and do not hook it yet.
- Next static-only step: enumerate direct BL xrefs to 0x100023a7c and 0x100022b4c; inspect any additional callers and the function tail; then trace the atomic +80 structure's readers/writers and indirect calls to identify the actual drain/invocation path and its thread boundary. Decode remaining raw words before assigning exact field semantics.
- No source builds, tests, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation were performed. Build/test freeze remains active.


## 2026-12-30 — Xrefs for 0x100023a7c / 0x100022b4c

- User ran the direct-BL xref scanner on the exact Minecraft 1.26.71.01 executable.
- Target 0x100023a7c has 85 direct BL immediate callsites, all reported in __TEXT,__text. This broad fan-in makes it more likely to be a shared generic manager/registration primitive than a function dedicated to one Tick or Render event. It does not prove that interpretation; caller contexts are needed.
- Target 0x100022b4c has exactly one direct BL xref, at 0x100023e2c, inside 0x100023a7c. This supports treating it as a cleanup/release helper used by the 0x23a7c slow/teardown path, not as a separate event-dispatch entry point.
- Next: disassemble a representative spread of 0x23a7c callsites (sampled across the 0x1052b...–0x10530... address range, plus known caller 0x10001e644), resolve their containing function boundaries, and compare argument setup and post-call use. Only then classify the manager's role.
- Direct-BL xref scan remains incomplete for indirect calls, tail branches, data pointers, and runtime thread identity. No safe Tick/Render hook is established.
- Static analysis only; build/test freeze remains active.


## 2026-12-30 — Manus exact-IPA adapter analysis update

The user supplied a detailed Manus static-analysis report for the exact Minecraft Bedrock iOS 1.26.71.01 executable:
- SHA-256: `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`
- Mach-O UUID: `2420A368-8C38-342D-BB29-73DDDF3B0D73`
- arm64, preferred image base `0x100000000`; report is static-only, with no runtime debugger/thread trace.

### Critical correction
- The earlier interpretation of `0x10001e3fc` as an `IMinecraftGame` virtual call was wrong. It loads ivar offset cell `0x11212dadc = 0x18`, so receiver is `_platform = self+0x18` and the call is AppPlatform_apple vtable byte offset `+0xf8`. Never use it as a game Tick/Render hook.
- `_minecraftGame = self+0x10`; `getMinecraftGame` body `0x10001d5dc` returns a borrowed pointer only. Do not retain, own, cache across callbacks, or expose to WASM.
- `mCreateGame = self+0x20`; `mMainQueue = self+0xb8`.
- `shutdownApp` body `0x10001e2c8` clears platform/game fields before destruction. Invalidate any BeMod-side state at shutdown entry, before object destruction.

### Frame/queue evidence
- `drawFrame` body `0x10001d05c` drains `mMainQueue` using `try_dequeue` at `0x100023524`, then invokes a dequeued callback at `0x10001d104` through callable vtable byte offset `+0x30`.
- `enqueueForMainThread:` body `0x10001e628` reaches queue producer reserve path `0x100022418`.
- This identifies a reported frame-side callback drain, not a proven UIKit-main-thread contract, game-thread scheduler, Tick callback, safe Render hook, or reentrancy/lifetime guarantee. Do not hook `drawFrame` or run MOD code there yet. The queue is not to be treated as a game-thread scheduler.

### Still unresolved
- Actual `pthread_create` callsites and start routine.
- Concrete implementation VAs/callers for `MinecraftGame::update/_update/onTick`.
- Concrete C++ Render path/callers for `startFrame/updateGraphics/endFrame`.
- How the factory result is published to `self+0x10`, and the exact safe lifecycle/thread boundary.
- No concrete Minecraft 1.26.71.01 adapter is ready. Keep Tick/Render/player/world/entity/F3 live APIs and entity draw suppression fail-closed.

### Work performed from this report
- Updated main repo `docs/MINECRAFT_1_26_71_BINARY_EVIDENCE.md` (commit `e1f374ee46cc5e3dd2f08f5075782808e757ccf9`).
- Updated `docs/BEMOD_FOUNDATION_COMPLETION_PLAN.md` (commit `a415536b054b46868ed5aba07bee3fc348b52f5d`).
- Next analysis is intentionally narrow: find actual pthread_create callsites/start routine, trace to update/onTick; resolve C++ frame callers; trace game pointer publication and shutdown invalidation. Stop broad BLR frequency scans and unrelated queue analysis.
- User's build/test freeze remains active: no build/test/CI/Cargo/XCFramework/IPA package/sign/install/device validation until all source-side blockers and checks are complete.

Provenance: the findings above are from the user's supplied Manus report and are not independently recomputed in this chat.


## Session update (2026-12-30, registry/dispatcher source follow-up)
- Re-read current branch `feature/bemod-foundation-integration-20261230` source for `BeModGameAdapterRegistry.swift`, `BeModGameEventDispatcher.swift`, and their focused tests.
- Corrected a stale audit statement: adapter-owned methods are not called while holding the registry state `NSCondition` lock. The registry takes an in-flight lease, releases the state lock, invokes adapter code, then releases the lease; lifecycle transitions stop new leases and wait for current leases before teardown.
- The lifecycle `transitionLock` is held while serializing activate/deactivate transitions. A narrower contract gap remains: explicitly define whether adapter lifecycle methods may wait on callbacks that reenter registry lifecycle operations. Current callback contract forbids callback blocking/reentrancy, but lifecycle-method behavior is not separately stated.
- Dispatcher source ordering is coherent at the source level: generation invalidation and pending-event clearing precede handler unregistration; queued WASM work runs on a serial worker queue; stop-all is enqueued behind earlier worker work. Native adapter callback-drain semantics remain unproven.
- Focused tests exist for registry lock release and partial handler-registration rollback, but were not executed.
- No source code changed and no build, test, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation was run. The build/test freeze remains active.
- Implementation audit: `Docs/analysis/2026-12-30-parallel-runtime-game-integration-audit.md`, section 9 (branch `feature/bemod-foundation-integration-20261230`).


## IPA release roadmap (2026-12-30)
- User requested a single efficient roadmap to the first IPA and asked to proceed along it.
- Created `docs/IPA_RELEASE_ROADMAP_20261230.md` on `feature/bemod-foundation-integration-20261230` (commit af6024ef71c99772da7b776f88679d5ac96fd62b). It defines dependency-ordered phases: inventory/scope; exact IPA binary evidence; host/runtime integration; product/package flow; static release audit; one deliberate validation/build pass; device release gate; post-release gameplay capabilities.
- Critical sequencing: existing user freeze remains absolute until Phase 4 static audit has no known source-side blockers. No compilation, tests, Cargo, CI, XCFramework, IPA assembly/signing/install/device validation before then. Once Phase 4 exit is genuinely met, validation/build is authorized without another approval request.
- First IPA scope is loader/runtime + built-in Mods/Settings + package management + exact-build fail-closed adapter boundary. F3, entity culling, FPS hooks, gameplay writes, and schematic features remain evidence-gated follow-on features, not fabricated release claims.
- Immediate next work follows Phase 1: trace `pthread_create` -> platform-thread start routine -> `update/_update/onTick`; locate frame function implementations/callers; then game pointer publication and shutdown lifetime.
- The roadmap explicitly preserves original IPA/test IPAs and requires a proven Minecraft world backup/restore path before any destructive reinstall or app replacement.


## Parallel progress + version identity fix (2026-12-30)
- User asked to move faster, run independent work in parallel, and fix efficiency/correctness issues as they are found. Workstreams A exact IPA evidence, B host lifecycle, C release engineering, D product surface are now tracked in `docs/IPA_RELEASE_ROADMAP_20261230.md`.
- Found a real identity mismatch gap: the packager accepted arbitrary explicit `--minecraft-version` without comparing it to source IPA Info.plist metadata; the runtime composition also accepted a version string independent of the actual executable fingerprint. This could mislabel a binary for MOD package compatibility selection.
- Fixed in source: packager requires explicit version to equal source `CFBundleShortVersionString` or `CFBundleVersion`; runtime composition requires the supplied version to equal the fingerprint's corresponding metadata. Added Python and Swift regression tests and wired Python unit discovery into the existing validation workflow.
- Commits: composition `f1d1023`; packager `4a0ac56`; workflow `2fcbcf0`; Python tests `3bd3dd7`; Swift test `2e90210`; roadmap `e70e6384eb5e06d5cc225bc410be794fffa8b8fb`; audit `20b81d3ebb94ac4e8d48b836e30ba6f058bf2018`.
- Pipeline distinction: `build-hello-mod.yml` emits framework ZIPs/packaging inputs; `one-shot-ipa-validation.yml` emits a diagnostic-only IPA; `tools/prepare_minecraft_ipa_dual.py` creates the separate unsigned Minecraft IPA from the user's clean IPA. Do not represent the workflow diagnostic artifact as the final Minecraft IPA.
- Tests were authored but not run. No build, test, CI, Cargo, XCFramework, IPA packaging/signing/install, or device validation was performed. The freeze remains in force.


## Focused IPA analysis tooling (2026-12-30)
- To improve speed and avoid huge pasted output after Manus credits expired, added `Tools/find_macho_import_callers.py`: resolves imported `_pthread_create` through Mach-O symbol stub/indirect-symbol tables, finds direct BL callsites, emits containing function windows, and conservatively traces x2 (third argument/start routine candidate).
- Added `--only-pthread-create` mode to `Tools/run_ipa_one_shot_report.py`, refreshing only the two needed dependencies and emitting compact README + JSON + ZIP. Full inventory mode is unchanged.
- a-Shell instructions: `docs/ONE_SHOT_IPA_ANALYSIS.md`; pinned runner commit `4c2ef569b7259c745384bf1e82fd609662628b31`; pinned helper source commit `0e42f66ce1df53f9b58560e2f282cfcf61a4cc2b`.
- Static code review only; analyzer and tests were not executed due to the explicit freeze. It finds direct BL-to-stub callers only and does not establish runtime thread or hook safety.
- Audit/roadmap docs updated in commits `9a8d96f86dda25a989e8ac9302bb9feb2979f0e3` and `40f754fb7bfe6fa510a54a2f71321eda150f3e4f`.


## a-Shell crash avoidance and compact pthread trace (2026-12-30)
- User's a-Shell app crashed after a one-line Python post-processing command loaded the entire `BeMod_IPA_OneShot_Report/callers_23a7c_deep.json` via `json.load`. Exact cause is unconfirmed; likely memory/output pressure, so do not repeat this full-file load.
- Preserved the nine BLR context sites supplied by the user in conversation; no need to regenerate that extraction.
- Added `--summary-only` to `Tools/find_macho_import_callers.py` on the active branch. Commit: `71f0db2fe236cbae1572cf474b1980e1320979e4`. This emits compact callsite/caller ranges and conservative x2 provenance without instruction windows.
- Next action: run only this focused helper directly against the IPA (12 callsite cap), not the full one-shot report or large JSON post-processing.
- No build/test/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation was performed; explicit freeze remains in force.


## Daily close report — 2026-12-30 (user stopped work for the day)
### User/device outcome
- No IPA deliverable was produced today. Do not describe diagnostic ZIPs, workflow artifacts, or source commits as an IPA deliverable.
- The user reported a-Shell crashing after executing the same large one-line Python extraction over BeMod_IPA_OneShot_Report/callers_23a7c_deep.json.
- The pasted output shows nine BLR contexts across three functions:
  - 0x1052b5974: 0x1052b59f4, 0x1052b5a74, 0x1052b5b1c.
  - 0x1052b8c20: 0x1052b8d00, 0x1052b8d30, 0x1052b8db8.
  - 0x1052defa4: 0x1052df000, 0x1052df064, 0x1052df0b0.
- These are indirect/vtable dispatch observations only. They do not establish pthread start routines, Tick, Render, thread identity, or hook safety.
- Exact crash cause is unconfirmed. Full-file json.load plus constructing/printing an additional object is a plausible memory/output risk, not a proven diagnosis.
- The compact helper command previously supplied was not what the user ran; they pasted the old large-JSON command again. Do not assume compact helper was executed or crashed.

### Work actually completed
- Added --summary-only to Tools/find_macho_import_callers.py to omit per-callsite instruction windows. Commit 71f0db2fe236cbae1572cf474b1980e1320979e4.
- Updated roadmap and project memo with the low-memory analysis approach.
- Preserved the nine BLR observations above; no need to ask user to regenerate them.
- No IPA was created. No build, test, CI, Cargo, XCFramework, packaging, signing, installation, or device validation was run.

### Next session — execution order
1. Start from repository/source work, not by asking the user to repeat the failed command. Confirm branch/latest commit; statically inspect compact helper and dependency compatibility.
2. Fix analysis workflow so user receives one unambiguous short command, with no full JSON post-processing and no huge terminal output. Prefer bounded JSON file plus tiny summary.
3. Continue independent static audits in parallel: adapter lifecycle/reentrancy and callback-quiescence contract; packaging script/workflow distinction; built-in Mod Menu/Settings and package-management gaps.
4. Continue binary analysis narrowly: pthread_create direct import callers and x2 provenance, then only candidate start-routine function windows/callers. Do not infer semantics from vtable offsets or BLR sites alone.
5. Maintain explicit freeze: no tests/build/CI/Cargo/XCFramework/IPA package/sign/install/device validation until all known blockers are resolved and source audit exit criteria are met. Do not promise overnight tests or claim tests ran.
6. Once freeze exit criteria are genuinely met, report resolved blockers and remaining validation; then authorized validation/build sequence may begin.
7. Final release must be a separate IPA; preserve original IPA/worlds and prove backup/restore before destructive replacement.

### Accountability / communication
- Prior guidance failed to prevent repetition of the large-JSON command and was not sufficiently explicit. Do not blame the user.
- Be concise and precise; do not claim the crash was definitely memory exhaustion.


## Next-session IPA delivery plan — 2026-12-31
- User asked to plan the next day's work around actually submitting an IPA and requested that work proceed. The current hard freeze remains in force: source/static work only until every known blocker is closed and Phase 4 audit exits.
- Fresh read-only review at project branch tip `6a4699aa450fb49552e86bf6b64558127a1638c3` found:
  - `one-shot-ipa-validation.yml` builds a standalone Bootstrap diagnostic app/IPA, not Minecraft.
  - `build-hello-mod.yml` creates Bootstrap/ModMenu/HelloMod framework ZIPs and a packaging-input bundle. The bundle README tells the user to run the separate IPA packager against their clean Minecraft IPA; the workflow itself does not emit the final Minecraft IPA.
  - `tools/prepare_minecraft_ipa_dual.py` creates a new unsigned Minecraft IPA, requires Bootstrap + ModMenu framework ZIPs, checks their dependency, and validates source version metadata. Signing and device verification are separate steps.
  - `BedrockBootstrap.xcodeproj/project.pbxproj` describes only the Bootstrap C framework target; ModMenu/Core/WASM are composed by the separate workflow script, so both build paths must be audited as one link/load graph.
  - `ModMenuView.swift` includes Mods/Settings and package UI, but the Settings status path explicitly labels WASM runtime, Minecraft Game API, and external package execution unavailable. Do not market them as active without proof.
- Next-session work order: (1) audit workflow artifacts/provenance and packager/load graph; (2) close adapter/dispatcher/bootstrap lifecycle contracts; (3) map Mods/Settings UI to real host callbacks and mark unavailable capabilities; (4) statically verify compact pthread analysis helper and use bounded output only if needed; (5) reconcile all work into Phase 4 static audit.
- IPA definition: only a newly assembled Minecraft IPA based on the preserved clean source IPA, containing the verified Bootstrap + built-in ModMenu/Core + linked WASM composition and exact-build fail-closed boundary. Framework ZIPs, input bundles, diagnostic IPAs, unsigned intermediates, and source commits are not equivalent to the final signed/device-verified deliverable.
- No compile/test/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation was run during this review. Build/test freeze remains unchanged. Preserve original IPA and Minecraft worlds.


## User-requested next feature — Simple Voice Chat Bedrock compatibility (2026-12-30)
- User asked to add tomorrow's work to create a Bedrock version compatible with the supplied Java Fabric mod JAR: Modrinth project `9eGKb6K1`, version `yAnufIxa`, artifact `voicechat-fabric-2.6.28+26.4.1.jar`, Minecraft Java 26.4.1.
- Verified public Modrinth metadata: Simple Voice Chat 2.6.28+26.4.1 for Fabric, Java 26.4.x, Beta, license ARR. The project advertises push-to-talk, voice activation, proximity voice, groups, Opus, RNNoise, 3D audio, AES encryption, and uses UDP 24454 by default. Sources: https://modrinth.com/project/9eGKb6K1/version/yAnufIxa ; https://github.com/MINEZ/SimpleVoiceChat ; https://dev.modrepo.de/minecraft/voicechat/faq
- Official FAQ says Simple Voice Chat does not support Bedrock today. So target is a new Bedrock/iOS implementation, not running or converting the Fabric JAR. ARR means do not copy/decompile/repackage its implementation; assess public protocol documentation and licensing. If exact wire interoperability is not documented/authorized, build a separate BeMod voice service instead of misrepresenting compatibility.
- Working assumption to confirm: Bedrock players on BeMod iPhone should join a Java server running Simple Voice Chat and talk with Java players. If the target is only Bedrock-to-Bedrock, the design changes.
- Architecture: microphone capture, AVAudioSession, UDP, Opus, encryption, output mixing are privileged native host services; expose only constrained, permissioned APIs to WASM. Build in stages: permission/loopback, handshake and one-to-one, proximity, groups/controls/UI. Include explicit mic indicator, mute/deafen, background/permission-revoke shutdown, bounded queues/packets, and no audio/key logging.
- This is a separate feature workstream and must not bypass the existing BeMod build/test freeze. Do not delay first stable loader IPA on unverified voice interoperability unless user reprioritizes. Added detailed scope and acceptance requirements to main repo roadmap.


## Master product roadmap and user-confirmed priorities (2026-12-30)
- User explicitly confirmed the north-star objective: deliver a real, separately installable BeMod Minecraft Bedrock iOS IPA for iPhone 16e / iOS 27, not just analysis, diagnostic IPAs, framework ZIPs, or source commits.
- Product order: (P0) protect original Minecraft IPA/worlds and prove backup/restore; (P1) first usable IPA with reliable Bootstrap, always-included built-in Mods/Settings menu, actual Core + WASM composition, exact-build fail-closed checks, truthful runtime/capability status, and safe package-management foundation; (P2) complete secure package lifecycle and documented SDK; (P3) add evidence-backed game APIs, F3-like debug overlay, entity culling, FPS/memory/startup/stability improvements; (P4) Java Simple Voice Chat interoperability as a separate track; (P5) grow a beginner-friendly third-party MOD ecosystem.
- Explicitly confirmed voice-chat scenario: a Bedrock player using BeMod on iPhone joins a Java server running Simple Voice Chat and speaks directly with Java Edition players. This requires an independent Bedrock/iOS implementation; do not run/convert/copy/decompile/repackage the Fabric JAR. First verify public protocol feasibility and licensing. If genuine wire compatibility cannot be established, do not claim it; consider a separate BeMod voice service. Voice work must not delay the first stable IPA unless user reprioritizes.
- Execution gates: inventory/source of truth; exact-build binary evidence; native host/runtime lifecycle and resource safety; real Mods/Settings/package flow; release engineering + Phase E static audit; one consolidated build/test/CI/Cargo/XCFramework/IPA pass only after audit exit; separate signing and staged SideStore/device validation; then post-release game APIs and ecosystem.
- Hard freeze remains binding: before the Phase E static audit has no known source-side blockers, do not compile, test, run CI, run Cargo, generate XCFramework, assemble/patch/sign IPA, install, or validate on device. Static inspection, source edits, docs, and read-only analysis are allowed. Once the audit exit is genuinely achieved, the previously granted conditional authorization permits the consolidated validation/build pass without asking again.
- Never overwrite original Minecraft IPA/app/world data. A separate IPA is required; verify world backup and restore before any destructive app operation.
- Current status at close of 2026-12-30: no final Minecraft IPA produced; no tests/build/CI/Cargo/XCFramework/IPA packaging/signing/install/device validation performed during the freeze. Binary thread/Tick/Render evidence, pointer publication, final framework load graph, and some runtime/package wiring remain open. Do not describe hypotheses or source-only existence as validated functionality.
- Work-management rule: every session starts from this roadmap and the latest GitHub memo, chooses the next blocker-removing task, avoids repeated huge a-Shell JSON processing, uses bounded output, records exact changes and non-executed checks, and asks whether each task advances a safe usable IPA. Full detailed phases and acceptance gates are in `docs/IPA_RELEASE_ROADMAP_20261230.md` on branch `feature/bemod-foundation-integration-20261230`.


## 2026-12-31 source-only work session
- Confirmed active branch tip at session start; latest source commit at close: `d2545a69d7a599758497460e93c96135eb2d3ea5`.
- **WASM workflow dependency gap found and fixed in source:** no XCFramework was committed under `Runtime/BeModWasmRuntime/dist`; the ModMenu build workflow expected it, while the separate WASM workflow only uploaded an Actions artifact and no artifact download existed. Added pinned Rust 1.86.0 + iOS targets + XCFramework generation/structural checks to `build-hello-mod.yml` before Swift package resolution. Commit `2edbf29bc2eab1746d91d5dc23612bff0e9a7944`; build timeout extended to 45 minutes in `b3cb7c3eaa9aedacf905962a3ae3cadeff32b713`. Not executed.
- **IPA packager rpath gap found and fixed:** ModMenu's Bootstrap dylib dependency was checked, but the required `@loader_path/..` run path was not. Added pre-assembly and post-assembly linkage checks plus unit cases for success/missing dependency/missing rpath. Commits `73b1436e52e7136d798768eb2e8efb8d25fb5646`, `ba40207ce802cc3265e1a6e4adb38c4dcb596b88`. Tests not run.
- **Adapter lifecycle reentrancy gap hardened:** nested registry lifecycle transitions during adapter activation/deactivation are rejected; lifecycle calls made synchronously from a leased adapter operation are guarded by a thread-local marker to avoid self-wait/deadlock; documented the adapter-side no-reentry contract in commit `d2545a69d7a599758497460e93c96135eb2d3ea5`. Added registry tests. Commits `7c0493a6d4904ff1da3faf0a2813f2379fa5d9b8`, `c6a849fff9b07987935943f9b6980d60d78cc65e`, `a7954671387261e2f7a6b8a884137f6eefe7a48b`, `19c2b875eecebe620c3c1936127cc6fec4e02d76`. Tests not run.
- **Settings status corrected:** WASM runtime row now uses the actual host runtime status; Minecraft Game API remains explicitly unavailable until exact-build adapter evidence exists; MOD execution distinguishes linked WASM from IPA-embedded native MODs. Commit `4cf3d69ac458d9353a96c81d3cc44c02cf64e4c3`. Not device-verified.
- No build/compile/test/CI/Cargo/XCFramework/IPA package/sign/install/device validation was performed. Freeze remains active. No final Minecraft IPA has been produced.
- Next: continue release-engineering dependency/load-graph/signing audit; complete lifecycle/dispatcher/bootstrap callback-quiescence review; trace all Mods/Settings callbacks; continue bounded exact-binary pthread/Tick/Render/pointer evidence; then reconcile Phase 4 before any build/test.

- Roadmap consistency fix on 2026-12-31: corrected the hard-stop text so the no-build/no-test freeze ends only at the **Phase 4 static-audit exit**, after which Phase 5 validation/build is authorized; Phase 6 is the subsequent device-release gate. Also changed the roadmap's current next-action order to C (release engineering), B (lifecycle), D (product surface), then A (bounded binary evidence). Roadmap commit: `c4f6e91c2a4d96e5b771a5ee5e483bea62bab6fd`.


## 2026-12-30/31 parallel work update — package lifecycle, release safety, versioning, voice bridge

### Package/runtime lifecycle race found and corrected in source
- Found a real race: `startEnabledPackages()` reconciled the enabled-package snapshot under the package transaction lock but released the lock before creating WASM sessions. A concurrent disable/revoke/remove could therefore race a stale startup snapshot.
- Added shared `InstallableModPackageUpdateCoordinator.withActivationTransaction`; WASM startup now holds the same recursive transaction lock from activation reconciliation through session creation. Direct package start and stop use the same boundary. Incoming archive import is deliberately completed before entering the transaction to preserve lock order.
- Added a deterministic semaphore-based test that asserts a concurrent disable waits for the startup activation transaction. Test was authored but not run.
- Fixed a second UI race: ModMenu actions previously captured `runtimeComposition` when the menu opened. If it was still nil while executable fingerprinting was in progress, a later disable/revoke/remove action could retain nil and fail to stop a runtime that had since started. Added a lock-protected Sendable composition reference, published before session startup; actions resolve the current composition at execution time. Revoke and removal now serialize runtime stop + durable revoke/removal in one activation transaction.
- Source commits: shared transaction boundary `3a1c42dbb9c43aeb6feeccb477b45b7dea5b4ac8`; coordinator serialization `4c1250746bde4453b786d0676272f1bf4b817ad7`; dynamic runtime reference `ae9c8fe48fb1746b339ef0f62ddcd2608686b759`; removal/revoke atomicity `5f6b3c563bbd355b149d547264789fc68b9cc571`; public transaction API `bd93aaa18e123ffcecf2c014ddd0fbc569d3de9f`; concurrency test `9f7c56e2f57f3766833efd2d5605e672f5b2441a`, Dispatch import `1ccfd503e8a40631f10a982ab859000302a9c14d`.
- All changes remain source-only; no test or build was run.

### Minecraft package version mismatch found and corrected
- Packaging-input README used `--minecraft-version 1.26.71.01`, while MOD manifest templates and sample compatibility values are intended to use the Minecraft short version (for this target, `1.26.71`). Passing the build number through to the package coordinator could reject otherwise compatible packages.
- `BeModHostRuntimeComposition` still validates the supplied version against the exact running fingerprint, but now canonicalizes the MOD compatibility version to `CFBundleShortVersionString`. Exact build identity remains pinned by both bundle version, arm64 UUID, and executable SHA-256.
- Updated the packaging example, packager CLI help, architecture docs, SDK template READMEs, and F3 sample docs. Added a Swift composition test for build-version input normalization.
- Commits: composition `1ab36c6e17d9bc87783d0c8fa26ede452dd49345`; test `ce53532c2311cfbecf7a1bfd908710122b3b2c09`; workflow example `553b7a3d22725fd5a12370c4e610ab47ee37462e`; packager help `9bd3e7f7324d2d661fdd41199a39c35b771a2161`; architecture docs `7fd116630ab5237de55e50d917494d11e6151266`; SDK/docs commits `88c42fef9840a6a571c072ca2136a988310945dd`, `f53d5270feaf47979fe50ff9a87b3a4867bc9382`, `2e3caa391cda53fc18750dbe749e0c3024963402`.

### IPA output publication hardening
- The packager previously wrote directly to the final output path and only then validated the resulting ZIP. A failed validation could leave a partial file with the final IPA name.
- It now writes and validates a temporary IPA in the destination filesystem, then atomically publishes it using a no-overwrite hard link. Existing output files are preserved; a failed pre-publication step leaves no final output file.
- Added tests for successful publication and refusal to overwrite an existing destination. Tests were authored but not run.
- Commits: packager `fa9c43e1611b69da1abe4339d754c23c3e668690`, hard-link atomic publication `0c46a2a2a573cb3dd5576f6936129b5d1e4f1064`; tests `5d83ce6dc266c5be1f902809d29de42f696fc61a`.

### Artifact provenance hardening
- Added the exact IPA packager script to `SHA256SUMS.txt` and the generated `BUILD-PROVENANCE.json` artifact list, and made the packaging-input bundle use that same hashed copy.
- Workflow source commit: `1d3c1088dcb04ee0dd56f26b45381be8975a5894`. Not executed.

### Voice chat architecture correction (research only)
- Official Simple Voice Chat FAQ says its stock product does not support Bedrock Edition and the server is not a standalone relay. Do not claim direct native BeMod compatibility with the stock SVC UDP protocol.
- Official public SVC API exposes `VoicechatServerApi.createAudioSender(VoicechatConnection)`, `AudioSender.send(byte[] opus)` for players without the client mod, and `PlayerAudioListener` for receiving a player's incoming sound packets. `SoundPacket` exposes Opus bytes, sender, sequence, channel and category. `VoicechatConnection` exposes connected/disabled/group state for no-mod clients.
- Geyser/Floodgate public APIs can identify online Bedrock players by UUID. A companion BeMod server plugin using SVC's public API plus a separate authenticated BeMod transport is now the preferred feasibility candidate. It is not yet validated; the server must install/configure the companion plugin and expose a separate endpoint. Do not copy/decompile the ARR SVC implementation.
- Public references: https://dev.modrepo.de/minecraft/voicechat/faq ; https://voicechat.modrepo.de/de/maxhenkel/voicechat/api/VoicechatServerApi.html ; https://voicechat.modrepo.de/de/maxhenkel/voicechat/api/audiosender/AudioSender.html ; https://voicechat.modrepo.de/de/maxhenkel/voicechat/api/audiolistener/PlayerAudioListener.Builder.html ; https://voicechat.modrepo.de/de/maxhenkel/voicechat/api/packets/SoundPacket.html ; https://geysermc.org/wiki/floodgate/api/ ; https://geysermc.org/wiki/geyser/api/
- This replaces the earlier assumption that BeMod must implement the stock SVC UDP protocol directly. The voice feature remains separate from first-IPA delivery and under the global build/test freeze.

### Current branch and validation state
- Latest source branch tip before roadmap/memo updates: `0c46a2a2a573cb3dd5576f6936129b5d1e4f1064`.
- No Swift/Python tests, builds, CI, Cargo, XCFramework generation, IPA packaging/signing, installation, or device validation was run during this parallel source-only work.
- Next: continue release dependency/load graph and lifecycle callback-quiescence audit; verify the new activation lock order; continue bounded binary evidence; separately design the Paper/Floodgate SVC bridge feasibility spike for after the freeze.


## 2026-12-31 parallel source-only session closeout
- Current source branch tip: `12d3c484cefcb80f5e9a4d62bc9e086fc4b353ef`.
- Package startup race fixed: shared recursive activation transaction now covers activation reconciliation through session creation; direct start/stop and menu revoke/remove share it. Incoming archive import stays outside to preserve lock ordering. Added concurrency test; not run.
- Delayed ModMenu callbacks now resolve the current runtime composition through a lock-protected reference instead of capturing an early nil. Revoke/removal serialize teardown and durable state changes; revocation is persisted before guest teardown. Remaining caveat: cross-thread synchronous adapter lifecycle reentry is not yet proven impossible.
- Minecraft version compatibility now canonicalizes to `CFBundleShortVersionString` (1.26.71) after validating the supplied value against the exact executable fingerprint (short/build versions, UUID, SHA-256). Updated workflow example, docs and SDK templates; added test; not run.
- IPA packager now writes/validates a temporary archive and atomically publishes using a no-overwrite hard link. Added tests; not run. Packaging-input provenance now hashes the packager script as well as framework ZIPs.
- Voice-chat architecture research: stock Simple Voice Chat does not officially support Bedrock/custom clients. Its public API does expose AudioSender for players without the client mod and PlayerAudioListener for a player's incoming Opus packets; Geyser/Floodgate exposes Bedrock player UUID identification. Preferred candidate is a BeMod companion Java server plugin that bridges Geyser/Floodgate player to SVC via public API and communicates with native iOS client over a separate authenticated transport. Not validated; requires server plugin and separate endpoint. Does not block first IPA.
- No build/compile/test/CI/Cargo/XCFramework/IPA packaging/sign/install/device validation occurred. Phase 4 remains open; no final Minecraft IPA exists.


## 2026-12-31 continued parallel source-only progress

Latest implementation branch: `feature/bemod-foundation-integration-20261230`
Latest source commit: `fb9cdd39aafcd75bd9b5382ad307a026fc69c9d3`
Roadmap: `docs/IPA_RELEASE_ROADMAP_20261230.md`
Static audit: `Docs/analysis/2026-12-30-parallel-runtime-game-integration-audit.md`

### Lifecycle
- ModMenu now starts runtime suspension on `UIApplication.willResignActiveNotification`, earlier than the prior did-enter-background notification.
- Adapter registry lifecycle transition lock is acquired nonblockingly. Cross-thread lifecycle reentry during adapter-owned transition methods returns a transition-in-progress result rather than waiting on the transition lock.
- Registry `deactivate()` now returns whether teardown completed. Host suspension retries deactivation asynchronously while a concurrent transition is active; guest event generation is invalidated immediately, and WASM stop is queued only after adapter teardown succeeds.
- Added cross-thread activation reentry regression coverage. Not run.

### IPA packaging
- Added 50,000-entry per-archive limit and rejection of duplicate/case-insensitive paths, special ZIP entry types, and file/directory prefix conflicts across source IPA and framework archives.
- Framework destination checks reject case-folded collisions and parent-file blockers.
- Packager now parses Mach-O `LC_ID_DYLIB` and requires exact `@rpath/<Framework>/<Executable>` install names for Bootstrap, ModMenu, and embedded native MOD frameworks. ModMenu still requires the Bootstrap dependency and `@loader_path/..`.
- Added Python tests for archive path defenses and Mach-O install-name parsing. Not run.

### Product surface source trace
- Package import inspects requested permissions and requires explicit consent before install/enable.
- Package enablement is saved for next launch; disabling a currently active package stops its runtime session.
- Permission revoke persists revocation and next-launch disablement before guest teardown.
- Package update/removal/rollback use the shared transaction coordinator.
- Data-only packages are stored and validated but not applied to Minecraft.
- Settings reflects current WASM runtime status and keeps Minecraft Game API unavailable until an exact-build adapter is verified.

### Source commits
- Early suspension notification: `714bb97b89446f17284e4194a8830fce49a1b3a4`
- Nonblocking registry transition gate: `05261ee9be8f4f26ba780278e4c22f78c6154afe`
- Cross-thread lifecycle test: `1ae9aef74125cee4f8aad3420fb4064dda0d5f7f`
- Test capture correction: `6e6ad92c33d6c34a4825b2992592ff88d1d0eb01`
- Deactivation completion result: `f8cb64925b30abe1bd21e19b33e3964957dc6979`
- Host suspension retry: `dba966d081fdad6cd42fa15955f74f0a6553ec5e`
- ZIP validation hardening: `1d69b2703dbeb5aeb1c365ae99f587f47d1fb962`
- ZIP tests: `94bdc5ede75a7a27ff008c40296dfd7d2bfc99b7`
- Mock import: `2f1a8511ba4b1db313a69033ce0ed6c3a0f40d96`
- Mach-O install-name validation: `4c78efc55db1055eac6436e9a1c995f538cb94ed`
- Mach-O terminator correction: `429c01e17f781c43e080e4479cb625be222f6d9d`
- Mach-O tests: `cd0a63718355b2b9c956c87fa8c2f9529e82d167`
- Test fixture correction: `fb9cdd39aafcd75bd9b5382ad307a026fc69c9d3`

### Validation and remaining blockers
- No tests, Python syntax checks, Swift compile, build, CI, Cargo, XCFramework generation, IPA packaging/signing, installation, or device validation was run.
- Phase 4 remains open. Exact-build pthread start routine, Tick/Render implementation/callers, game pointer publication, and engine callback thread/lifetime are still unproven. No game adapter is enabled. Framework load/signature/SideStore/device behavior remain unverified.
- No final Minecraft IPA exists. The user's build/test freeze remains in force until Phase 4 exit criteria are actually met.


### Lifecycle test follow-up
- Added a second test proving cross-thread `deactivate()` returns `false` promptly during adapter activation instead of blocking. Host suspension retries adapter teardown asynchronously after the active transition ends.
- Updated the adapter protocol comment to prohibit lifecycle methods synchronously waiting for work that reenters registry lifecycle APIs.
- Commits: `673af07e66d3add396325a1d566661ee5a578695`, `acda1db36a111925f531cf6ac4d0957e3c678900`. Tests not run.


### Framework device-platform and deployment-target gate
- Packager now parses Mach-O platform load commands and requires device iOS platform 2 for Bootstrap, ModMenu, and native MOD frameworks. arm64 simulator platform 7 and missing platform metadata fail closed.
- Native MOD frameworks now require valid, bounded `MinimumOSVersion` metadata no higher than the target device iOS 27.2.1.
- Added tests for device/simulator platform, missing platform metadata, and malformed/too-new minimum OS values. Not run.
- Commits: `bbd12ab7c4599e36704431de5aa952c07754e1e3`, `36889bb076f3664db9dc725e80816b5bd9cd0c37`, `7dff62ad3638e2e294cac8666847a61c3affdab5`, `073bd8ed5aa9e0550cafb50bc9cb4041d50d1828`, `7985001633f56e34cc796ff4aa6a37baf7a2fdcc`, `692209f5be7f0c88358dff5e5529c8ddbea29a43`.


## Critical P0 blocker — same bundle ID would replace original Minecraft

- Current packager checks for and preserves `CFBundleIdentifier=com.mojang.minecraftpe`. `BeModHostGameFingerprintProvider` also hard-requires that ID. A separate IPA filename is not a separate installed app.
- Apple states that a bundle ID uniquely identifies one app throughout the system: https://developer.apple.com/help/glossary/bundle-id/
- Do not sign/install the current same-ID output over the original Minecraft. This conflicts with the user's P0 requirement to preserve original app and worlds.
- Required next decision: audit a separate BeMod bundle ID while preserving the exact original Minecraft executable fingerprint separately from the host container ID. Inspect application-identifier, keychain groups, App Groups, URL schemes, Xbox/Microsoft login, data container, and world import/export/restore. Merely changing Info.plist is not enough.
- Replacement is not authorized unless the user explicitly changes the preservation requirement and a full world/app backup+restore path is demonstrated.
- Added `Tools/summarize_ipa_identity.py` and `Tools/tests/test_summarize_ipa_identity.py`. The helper prints one compact JSON line with bundle/version, URL schemes, CodeDirectory Team ID, and selected entitlements while streaming the large executable rather than extracting it. Not run.
- Commits: helper `d456324a5e3f4a5990da881c6b38371421296468`; bounded output `0609261d22eaeb3aeee545a54a9e9e26cb7ee3b2`; tests `f930952aaaf198d9c23e3a27626c79d33d8a5d2c`; executable guard `b172e55bfdc19e5b23a32772167ebe73cf34509d`.
- Phase 4 stays open. No signing, installation, or device validation.


### Identity-summary test discovery correction
- Moved tests to `tools/tests/test_summarize_ipa_identity.py` so existing Python unittest discovery will find them; helper remains at `Tools/summarize_ipa_identity.py`. Not run.
- Commits: `0da9a56d1c0e05461b88b83957f0444e399a7c6f`, `7c5b51a083334c7f9930503fd158e1d99ca12ec7`.


## Exact-build identity after injection/signing
- The packager may insert Bootstrap's `LC_LOAD_DYLIB` into Minecraft's main executable; SideStore signing later rewrites the embedded code-signature blob. Both change the full-file SHA-256 from the pristine source IPA.
- `BeModHostGameFingerprintProvider` currently hashes the entire running executable. No game adapter is registered and the default evidence verifier denies all adapters, so Tick/Render/game APIs remain unavailable.
- Before enabling game APIs, implement a signature-independent identity binding the original source executable hash and UUID/version to the exact BeMod patch transformation. Never weaken to version-only matching.
- This is a Phase 1/2 blocker for game API support, not WASM-only MOD execution.


### Same-bundle-ID install warnings
- The workflow packaging README and packager output now explicitly warn that the output retains `com.mojang.minecraftpe`, cannot coexist with the original, and must not be installed while the original-preservation requirement remains. The packager distinguishes source IPA immutability from install identity.
- Commits: `280b5a5bc2fc22c6839693600c9bbe3fb676caed`, `9e5691b7d458da9ce1a3223dc70c1971dc700a82`.


## 2026-12-31 parallel static audit continuation
- Found and fixed a critical IPA packager loop bug: the source IPA ZIP entry loop appended each entry to the array it was iterating, making it unbounded. Removed the self-append. Commit `822c0c475b1dc903c1eb79b8340c3d52b8bdd8c8`. No tests or packager execution run.
- Moved host adapter deactivation/retry off the UIKit main thread because registry teardown can wait for in-flight adapter leases. Commit `2a5fc4f327fc96be72aba7f57a6b86528a3a232f`. Source-only.
- Reviewed workflow integration and static release checks: pinned Rust 1.86.0, both iOS targets, XCFramework generation before package resolution, ModMenu runtime link, Bootstrap dependency/RPATH, device platform/minimum OS checks. Confirmed runtime include contains C header and module.modulemap.
- Direct GitHub Action uses references are full-SHA pinned: build-hello-mod 6/6, build-wasm-runtime 2/2, one-shot-ipa-validation 3/3. Pin format only; no attestation of commits/transitive dependencies.
- Bootstrap startup loading, recovery marker, main-queue load, dispatcher generation invalidation/coalescing/serial drain, Mods package actions and Settings capability reporting reviewed at source level.
- Exact Minecraft Tick/Render/thread/pointer evidence remains incomplete. Default adapter verifier is deny-all; game APIs stay disabled. WASM-only package path remains the first-IPA target.
- Phase 4 remains OPEN pending final cross-file audit and written exit decision. Build/test/CI/Cargo/XCFramework/IPA/sign/install/device validation freeze unchanged. No final Minecraft IPA exists.


## 2026-12-31 adapter-lock and app-identity audit continuation
- Found that `withActiveAdapter` read adapter-owned `capabilities` while holding the registry state lock. Moved it under an in-flight lease and adapter-operation marker after unlocking. Added cross-thread regression coverage. Implementation commit `b6c7a76a1ef29752eb80dd9c2a62fd69bedfc135`; test commit `6d4da4c16510fce49587561197474ba16cc6d812`. Not run.
- Static auth research: Apple says bundle ID uniquely identifies one app; Microsoft MSAL's default iOS redirect URI is `msauth.<Bundle_ID>://auth`; HyniSign explicitly warns changing Minecraft's bundle ID breaks Microsoft's OAuth redirect scheme. Do not change bundle ID by editing Info.plist alone.
- P0 remains open: current output shares `com.mojang.minecraftpe` and cannot be side-loaded alongside the original. Do not install over or remove original Minecraft. Need exact original IPA URL schemes/entitlements from `Tools/summarize_ipa_identity.py` and a verified auth compatibility path before selecting a distinct app identity.
- Phase 4 remains open; Phase 5 frozen; no tests/build/CI/Cargo/XCFramework/IPA/sign/install/device validation. No final IPA exists.


## 2026-12-31 original IPA identity report and Xbox callback finding
- User successfully ran the read-only IPA identity helper (downloaded locally as `Tools/ipa_identity_report.py`). Original IPA report: `com.mojang.minecraftpe`, executable `minecraftpe`, version `1.26.71`, build `1.26.71.01`; URL schemes are `minecraft`, `ms-xal-000000004c17c01a`, and `fb221094574568058`; MinimumOSVersion 14.0; UIFileSharingEnabled and LSSupportsOpeningDocumentsInPlace true.
- Embedded executable signature summary: CodeDirectory identifier `minecraftpe`; Team ID unavailable; no embedded XML/DER entitlements blob and no embedded provisioning profile. This does not prove the installed App Store app lacks platform-managed entitlements.
- Important correction to prior MSAL-only framing: Minecraft's observed Xbox scheme is XAL, not `msauth.<Bundle_ID>`. Public Bedrock iOS auth config uses XAL client ID `000000004c17c01a` and redirect `ms-xal-000000004c17c01a://auth`; Microsoft XAL docs describe `ms-xal-<clientId>://auth`. It is not visibly derived from Bundle ID.
- Apple warns custom-scheme delivery is undefined when multiple apps register the same scheme. Registering the same XAL scheme in original Minecraft and a separate BeMod app could collide for OS-routed callbacks. SISU/XAL references indicate the redirect may be handled inside the sign-in WebView, but exact Minecraft 1.26.71 callback implementation is not yet established. Do not conclude either that changing Bundle ID necessarily breaks XAL or that sharing the scheme is safe.
- P0 identity/auth gate remains unresolved. No identity/plist change, signing, install, or authentication test. Preserve original app and worlds.
- Roadmap updated with detailed finding. Phase 4 remains OPEN; Phase 5 freeze remains in force.


## 2026-12-31 native MOD partial-enable rollback hardening
- Source audit found Bootstrap called `unload()` immediately when an MOD's `enable()` callback returned an error. A partially completed enable could leave hooks/resources installed.
- Fixed `bi_activate_record()` to call `disable()` before `unload()` on every failed enable attempt. Documented that ABI `disable()` must be idempotent and safe after a partial/failed enable.
- Commits: Bootstrap `df997bf1b9b1519197ba81452adaa060789d142a`; ABI contract `75e67181194555c906d5e0fba6170186f7aae7d9`; roadmap `ce6287302b518c6e599868c46f723515541ff8fe`.
- No tests/build/CI/Cargo/XCFramework/IPA/sign/install/device validation were run. Add explicit failure-path coverage in Phase 5 after Phase 4 exit.
- User has authorized choosing whichever install identity strategy is technically viable. Original Minecraft app and worlds must still be preserved; same-ID replacement remains prohibited without proven backup/restore.
- Exact post-injection/re-sign executable identity binding and XAL callback routing remain unresolved. Keep game APIs fail-closed; do not switch to version-only identity.
- Phase 4 remains OPEN; Phase 5 remains frozen; no final IPA exists.

- Follow-up roadmap ledger commit: `9a534b2a012624f19266c6f29a9fea60be6ca459`. Phase 2/3 remain in progress; Phase 4 is explicitly marked IN PROGRESS / OPEN, not exited.


## 2026-12-31 Files picker security-scope fix
- While auditing every Mods import path, found that archive URLs returned by SwiftUI `fileImporter` were passed to detached inspection/import tasks without explicitly acquiring security-scoped access.
- Added `withSecurityScopedAccess(to:operation:)` in `Sources/BedrockModMenu/ModMenuView.swift`; it wraps community download inspection, Files-picker MOD inspection, data-package import, and permission-approved MOD import. Scope is acquired on the worker doing file I/O and released with `defer`. App-sandbox-owned download URLs remain valid when `startAccessingSecurityScopedResource()` returns false.
- Commit: `3f0d4e339ec718483a832fea586d336f5cb8b519`. Static source edit only; no test, build, CI, signing, packaging, install, or device validation. Add coverage/manual picker verification after Phase 4 exit.
- Phase 4 remains OPEN and Phase 5 remains frozen. Preserve original Minecraft app/worlds; no final IPA exists.


## 2026-12-31 consolidated MOD lifecycle, runtime, auth, fingerprint audit
- MOD activation choices are persisted as next-launch state through the package transaction coordinator. Removal disables first, then removes files; failed deletion leaves the package disabled. Last-package removal clears stored grants. Consent flow validates manifest requests, rejects unrequested grants, and restores previous grants if install fails. Permission storage is deny-by-default and uses validated atomic writes.
- **Open P1:** `revokePermissionAndDeactivate` only clears persisted activation and revokes the permission; it does not receive or stop the currently running WASM session. A live session may remain until another lifecycle event. The game-snapshot permission is rechecked on the next update, at which point the snapshot is cleared, not synchronously at revoke completion. Add a stop/clear barrier to host wiring and regression tests before calling revocation safe. The UI revoke handler is injected/optional; verify concrete app wiring.
- Bootstrap failed-enable rollback now calls disable before unload. WASM stop clears snapshot, calls stop export when safe, cancels/destroys handle, and marks stopped. Dispatcher invalidates event generations, unregisters callbacks, and queues stop after accepted guest work. Adapter teardown waits off the main thread. Still need failure-path, concurrent stop/invoke, callback setter partial failure, repeated background/foreground, and race/recovery tests; none run due to build/test freeze.
- Original IPA identity: `com.mojang.minecraftpe`, executable `minecraftpe`, version `1.26.71`, build `1.26.71.01`; URL schemes include `minecraft`, `ms-xal-000000004c17c01a`, and `fb221094574568058`. XAL callback scheme is tied to XAL client ID `000000004c17c01a`, not visibly the bundle ID. Same bundle ID cannot coexist with original; different bundle ID may create a custom-scheme collision. Exact 1.26.71 auth callback path remains unproven. Keep original app/worlds untouched and do not change identity/schemes before a proven auth and backup/restore plan.
- Current runtime fingerprint hashes the full Mach-O; BeMod load-command injection and SideStore re-signing change bytes, so pristine input SHA cannot directly match the running executable. Proposed canonical signature-independent Mach-O digest must normalize only signature payload/offset fields, validate exact injected load command and all other structure, and bind to pristine hash + UUID/version + patch manifest. Needs threat review and test vectors. Keep adapter verifier deny-all and all game APIs fail-closed until complete.
- Phase 4 remains OPEN; Phase 5 build/test freeze unchanged. No tests/build/CI/Cargo/XCFramework/IPA/sign/install/device validation; no final IPA.


## 2026-12-31 WASM manager teardown race audit
- Found a second lifecycle race in `BeModWasmModRuntimeManager.stop(modID:)`: it removed the old session from the manager and released the manager lock before `session.stop()` completed. A concurrent `start()` could therefore admit a replacement session for the same MOD while the previous session was still running its stop export and native-handle destruction.
- Fixed stop/stopAll to retain the manager lifecycle lock through session teardown, serializing replacement starts against completion of the prior generation. Source-only commit: `04c4831370ac94d4b6751fa74acd3a7dd4ee8c99`.
- This fix does not close the separate live-permission-revocation gap: the permission coordinator/UI still needs a guaranteed host callback that stops the matching active session and clears its snapshot before reporting revocation complete. Keep that P1 open.
- Regression coverage for stop/start races and concurrent stopAll remains required after Phase 4 exits. No tests/build/CI/Cargo/XCFramework/IPA/sign/install/device validation were run. Phase 4 remains OPEN; Phase 5 freeze remains unchanged; preserve original Minecraft app/worlds.


## 2026-12-31 permission-revocation and UI-thread audit update
- Closed the previously recorded P1 live-permission-revocation wiring gap at source level. The WASM coordinator now serializes revocation with activation transactions, persists grant revocation and next-launch deactivation, stops the matching live WASM session through idempotent `stopIfRunning`, then marks any remaining isolation record disabled. Session teardown clears its cached game snapshot and destroys the native handle before return. Exposed through host composition and wired the Mod Menu callback to use it whenever a live composition exists; the no-composition fallback persists deny/deactivation because no composition-owned WASM session can be active.
- Added `stopIfRunning` as idempotent manager-lock-serialized teardown and a repeated-stop regression assertion. Source commits: `25f923102697d4e14da2f51a7412745bacdb0c6d`, `a93de59aa3dbf9ea506955233f6f89008f918af2`, `add408dd7288b628cf029d70c5f38f2c2062ad49`, `debf7af227a384fd4478731f141af3c3387f98fb`, `3b94bfc018e1b94ec84e8effd8a47b7fc2a7ab33`.
- Found and fixed a UI responsiveness issue: package enable/disable performed package-store and activation file I/O synchronously from the SwiftUI toggle. The callback is now `@Sendable` and runs in a detached user-initiated task; UI state updates after completion. Source commits: `c3bac4032b6fa15c766c70c85a883ed9a3f37ff8`, `2cd173c8e938057ebf4fd0c5fe88953180cf3b68`, `5abeeeda0ae2bbf8d9d6465c00304ae06d29a5e2`.
- Static review confirms package-removal and permission-revocation UI paths already run file operations in detached tasks; file-picker imports likewise run archive inspection/import off the main actor and use scoped URLs.
- Required proof remains: tests for revocation during event delivery, stop/start races, callback queue ordering, and snapshot clearing after Phase 4 exits. Source-only edits; no build/test/CI/Cargo/XCFramework/IPA/sign/install/device validation. Phase 4 OPEN; Phase 5 freeze unchanged; preserve original Minecraft app/worlds.

- Follow-up static concurrency review caught a non-Sendable activation-store object being captured by the newly backgrounded `@Sendable` callback. The callback now captures only the immutable activation-file URL and constructs the store on its worker thread. Commit: `2ca30fc0ea8c317b9ea4a6b2c3f9d4330a196430`. No build/test was run; compiler validation remains pending after Phase 4.


## 2026-12-31 noon deadline audit and source updates
- User requested an aggressive plan to finish the remaining work by 12:00 JST: permission-revocation/event-delivery/stop races, post-signing fingerprint and tamper detection, XAL auth/app coexistence, and UI/package/crash-recovery audit.
- Added a manager regression test that blocks an in-flight guest export and asserts stop cannot destroy the WASM session until that export returns. Commit: `d86fd47ebd9a83aa9a181a0fbd0f5b75e6b410db`. This is not yet the full queued-event/revocation integration test. It has not been run.
- Moved native MOD activation selection file I/O off the UI thread, marked the worker callback Sendable, and serialized controller selection/recovery writes. Moved startup recovery resolution file operations off the UI thread. Commits: `1ad5ddb698017fe6e3505cd291f255943cfc7463`, `c52c5e7092802f2b46eb8ed91cf3013d1bcc317f`, `ad793e9299581b378c751adb87ef97381c05eedd`, `2db77e0cbdf70c25dbb51493759807de74a596f7`, `80539b574f08923c5aa5c5fd884d0f603c063a16`, `1dd039cf9a61cfbbde44e84cf97e9dbae9a8567f`.
- XAL finding: original IPA registers `ms-xal-000000004c17c01a`. Microsoft Xbox XAL docs form redirect URI as `ms-xal-` + client ID + `://auth`; Apple says routing is undefined if multiple apps register the same custom scheme. A different Bundle ID does not solve this if the same XAL scheme remains. A unique scheme needs an authorized XAL client/redirect registration or proof of an internal callback route. Do not change scheme/Bundle ID or overwrite original app without proven backup/restore.
- Fingerprint design: canonical digest should hash the exact expected patched arm64 Mach-O while excluding only the code-signature payload and normalizing only signature-related fields proven to change on SideStore re-sign. Validate UUID, versions, architecture, all load commands, exact injected BeMod dependency/RPATH, and a signed provenance manifest with a dedicated pinned Ed25519 public key. Need an actual pre-sign / SideStore-signed binary pair to establish normalization rules. Keep adapter verifier deny-all until implementation and test vectors exist.
- Remaining audit: full queued event delivery vs permission revoke, concurrent stop/start/stopAll, callback setter partial failure, foreground/background/termination, startup recovery failure paths, UI callback Sendable validation, and package transaction crash windows.
- Updated source audit: `Docs/analysis/2026-12-31-noon-release-audit.md`; roadmap update appended to `docs/IPA_RELEASE_ROADMAP_20261230.md`.
- No build/test/CI/Cargo/XCFramework/IPA packaging/sign/install/device validation was run. Phase 4 remains OPEN; Phase 5 remains frozen; no final IPA exists. Preserve original Minecraft app and worlds.


## 2026-12-31 canonical fingerprint and event-revocation implementation follow-up
- Added BeMod v1 canonical executable digest generation to `tools/prepare_minecraft_ipa_dual.py`. It stores `BeModCanonicalExecutableSHA256` in the patched app Info.plist and verifies the digest again from the output IPA before atomic publish. Runtime `MachOCanonicalExecutableHasher` recomputes the same digest; `BeModHostGameFingerprintProvider` requires the metadata and fails closed on missing/mismatch.
- v1 profile: thin arm64 MH_EXECUTE; exactly one LC_CODE_SIGNATURE at EOF; exactly one __LINKEDIT ending at EOF; omit signature payload; zero LC_CODE_SIGNATURE dataoff/datasize and __LINKEDIT filesize; preserve __LINKEDIT vmsize and all other bytes. This is an identity-consistency profile, not independent publisher authenticity. SideStore's iOS code signature protects the executable and Info.plist after signing; a separate Ed25519 signature is optional if BeMod later needs independent release provenance.
- Added synthetic Python and Swift tests for signature-size variation, executable-byte tampering, and malformed signature ranges. Commits: packager `577c8286111b031f39d0da5e8d1b117a37f84da3`, `3e2e182af0c6126551d074b68d6aca32f02506cd`, `521ade98a28888f75429b087d3709db16d663a14`, `d12c9e4f7807646535fa319d43b052bcbe308589`; runtime `8285fa8293007c4665f41098f45fb6176561d2d2`, `f5defe2fc75d0a8fb80d1384c7c04d8f8dde1d37`, `52621d6fb9b4ae1f90f411af7a3b43cd64528c9f`, `fc398853a4ef1be195cd68bd9da5c58a6a1820c9`; tests `14ff14068e61c616c0623966c9e404abbbebe745`, `5489908c91296b32eaeec4c0ec78f971140097f0`, `deac1b736c16e1045cd914590570ced406599713`, `e29ad3eb5c052301993a2279282b9512a6625f13`.
- Must still compare a real pre-sign patched executable with the SideStore-signed installed counterpart after the build freeze is lifted. Any unexpected field/byte change keeps the adapter gate deny-all. Tests have not been run.
- Added dispatcher test `testPermissionRevocationStopsInFlightEventDeliveryBeforeReturning`: blocks guest tick, persists permission deny, verifies stop waits for in-flight callback, then verifies no later tick delivery. Commits `e436ec77119b1cabeb1a5090ebc56f69cc782bbd`, `8de3ab68e32e47860f0efc1bbf9577aaaac2cb98`. Lower-level test only; full package-coordinator integration test remains outstanding and this test is unexecuted.
- Fixed the native activation callback type to remain `@Sendable` end-to-end through ModMenuOverlay: `4902b7974d22a4f69264e68ad7604dffc4d8eb18`.
- XAL: Microsoft XAL examples and a public Bedrock auth implementation corroborate `ms-xal-000000004c17c01a://auth` for Minecraft iOS. This does not prove the exact build's callback delivery path. Apple's duplicate custom-scheme routing warning means separate Bundle ID with the same XAL scheme is not a safe coexistence plan. No app identity changes/install attempts.
- Phase 4 remains OPEN; Phase 5 freeze remains. No build/test/CI/Cargo/XCFramework/IPA packaging/sign/install/device validation. Preserve original Minecraft app/worlds; no final IPA.


## 2026-12-31 package recovery and lifecycle follow-up
- Moved startup package update-journal recovery to a utility task; WASM runtime startup waits for successful recovery and foreground state.
- Mod Menu package scan/import, activation, and removal callbacks are withheld while recovery is pending or failed. Permission revocation remains available. Opening the menu retries recovery; reopen after success to refresh controls.
- Added startup permission-grant reconciliation: after journal recovery, compare stored grants against the permissions requested by installed package manifests and prune unrequested grants. This closes the narrow crash window between consent persistence and transaction-journal creation. Added `testStartupRecoveryPrunesStalePermissionGrantsNotRequestedByInstalledPackages`; not run.
- Coalesced duplicate app suspension notifications and ignore stale completion callbacks with a generation token.
- Commits include `e0eed2cb23838ede5bbf57414e2eeaa745deaeb7`, `b90c9e5e1c44cc9c3dcb224b83f7d9057424846c`, `590cab6b1de8c0af6ba51dadffda71741ea3260e`, `44976a86d3ffa6b840f92c1da8b74e6631ca9791`, `73b6d05ef472c2132c1ca1293b095bc56a65c574`, `c3cceb01138b2c6263dc57e5425564ef7ca19cb6`, `52712d5c698f90088865fb7090a0b5f436b845c8`, `80d0172c694bd21a54ece50bb441e50665447cfe`, `81451181a78613b18021a1512ed8ae1bfb6b1cd4`.
- Remaining: actual SideStore signed-binary fingerprint comparison, XAL callback/coexistence proof, complete package coordinator revoke integration test, compiler/test execution after Phase 4 exit, and failure injection for journal rollback/permission-store errors. Phase 4 remains OPEN and Phase 5 frozen.


## 2026-12-31 runtime/package/UI audit expansion
- Expanded `testPermissionRevocationStopsInFlightEventDeliveryBeforeReturning` to exercise the actual `BeModInstallableWasmRuntimeCoordinator.revokePermission` path, checking durable permission deny, activation removal, isolation desired-state clearing, in-flight callback barrier, and no later tick delivery. Commit `98fee9a4b2bf667b089a7ed3db149fe56c89863`.
- Added stop/start race regression: replacement session cannot start until old native handle destruction completes. Commit `fbc30e3c2b275fddb89432114e41ac4468daca23`.
- Stop/revoke now always attempts live-session teardown even if persistence fails; revoke falls back to direct activation/permission stores when package-store access fails. Added fallback regression. Commits `88891549ab9b2c0ea7264277d82b2c8c016e20ed`, `a1030c409348138a4346b4d28f5f2b8cde2854ba`, `cc655ab02f1a05705ee0fcf869fcb34eb459bcfa`, `b04f4776bce4142759d272f49dabf88d6092ec7c`, `484b5f7b882867f4ef1cf49d23882b08060d345b`.
- Host suspension drains events then stops runtime under activation transaction lock; adapter deactivation retry backs off to 250 ms. Commits `f76c86b6dcb3ee12d8a7a656f1b741ae0695817d`, `a53502f2ba887d3a82f3df605f776608df18c965`, `f7f4a058c606c1f66d210ef0de6d76b4f84b90e4`, `e71d2c3fb4b142f1e5421935158e88559156d783`.
- Successful package update stops the old live session while preserving next-launch activation for the new version; regression test added. Commits `2db800da108653556ef890413d9e781a04f87b94`, `337d7e1747cd65c8224c352225b0488c60fbba31`, `24b8efc2604f08a604bf2eebcb9717e63eb62bfc`, `c7b2a4dcc9e87edebd1f1b77fbb49791e0be18a8`.
- Activation controller serializes all selection store reads/writes; imported/rejected download archive cleanup is off-main-thread. Commits `538e09ddc2c426fa5da8c6532b3e6b70541fed20`, `233230f1dee68bcb44ba45ed4eb9560f88c106b4`, `e9a662548f40f6524f3c14248d093a780b11670d`.
- Fingerprint runtime requires exact Bootstrap dependency and Frameworks RPATH; hashing is bounded-memory streaming; __LINKEDIT vmsize remains integrity-covered. Commits `686fffa2a87174c3dac3cc90b034d4d90956cbba`, `5f2d40be93afecfe0ca7e3f6a43f33c12bbfa5a8`, `08d491371befcc4f9eb3b896c8a8ae0277f113ef`, `4a0859441a67d9ee767b94802c61b1f813cfb9ee`, `887c1a3dbc423257818521d2c0e93eeff03a3657`, `eb8d1719c43a81a5d96a077288b369aeccea0807`, `818ca137f5e60c1b3d0b7d6360c6e7d149cf2e7c`, `8af2c632fb1b55694bce09be4dfafe2277c13ce3`.
- All additions are unexecuted source/tests. Still need real pre-sign / SideStore-signed binary comparison, XAL callback/coexistence proof, full compiler/test validation after Phase 4 exit. No IPA build or installation.


## 2026-12-31 coordinator and package-update verification follow-up
- Permission/event race regression now calls real `BeModInstallableWasmRuntimeCoordinator.revokePermission`; asserts it waits for an in-flight guest tick, then verifies permission denied, activation removed, isolation desired state cleared, and no later tick. Unexecuted.
- Added stop/start race regression: replacement start waits until old native handle destruction. Unexecuted.
- Stop/revoke always attempt live teardown even if persistence fails. Permission revoke retries direct activation/permission-store writes if package-store access fails; original storage error is still surfaced. Added fallback regression. Unexecuted.
- Successful package update stops old live session while preserving next-launch selection for new version; regression test added. Unexecuted.
- stopAll is serialized under activation transaction; host suspension drains queued events before coordinated stop. Adapter deactivation retry uses exponential backoff to 250 ms.
- Mod Menu activation controller serializes selection store reads/writes; downloaded archive cleanup moved off-main-thread.
- Remaining: permission-store write failure injection, journal phase crash-window injection, actual SideStore signed binary comparison, XAL callback/coexistence proof, and all compiler/test/device validation after Phase 4 exit.


## 2026-12-31 fail-safe revocation and journal crash-phase coverage
- Permission revoke destroys live WASM handle without calling guest `bemod_on_stop`; guest code must not execute after revoke, especially when permission-store persistence fails. Tests assert no stop export and handle destruction.
- Added permission-store write-failure regression: coordinator revoke still stops session, clears activation and isolation desired state even when permission file is unreadable.
- Callback unregister failure forces adapter deactivation off-main-thread; dispatcher blocks reactivation until teardown completes. Added regression for failed tick callback clear.
- Startup recovery now requires a permission store, ensuring stale grant reconciliation always runs.
- Added journal crash-phase tests: remove newly owned package after interrupted activation, preserve committed package, and conservatively preserve candidate before ownership marker.
- Disable path attempts live stop and direct activation-store fallback even if package persistence fails.
- Commits include `2722b04d9b7a89e54c66fd01796722e84945d1f0`, `a3f682d1a73d74640296833a860b771422cbd0c9`, `aa5c8957f86183b0bed713ec1be902a21101d0c6`, `aff64e567a970c9dbf668ddf69f5510ba94ba3a4`, `b5b580a1add1da7fb9e2e84725f2c3933bc80777`, `da0f8bf173931a8665b43ddefdcd4798b65f9df3`, `d330e0ec214c792104f4fa8761d400e7adccccfd`, `8e88738344df9657caae87587889596baec6b461`, `d3ce1ebef4ee22f3a557bdf79d5c7d6dae5bfe30`.
- Tests remain unexecuted. Still blocked by XAL callback/coexistence proof and real SideStore-signed fingerprint comparison. Phase 4 remains open.


## XAL callback coexistence gate — 2026-12-31
- Supplied IPA reports bundle ID `com.mojang.minecraftpe` and scheme `ms-xal-000000004c17c01a`.
- Public Minecraft Bedrock iOS XAL config maps client ID `000000004c17c01a` to `ms-xal-000000004c17c01a://auth` (community corroboration: https://github.com/Sandertv/gophertunnel/blob/master/minecraft/auth/xbox.go#L1135-L1162).
- Apple's custom URL scheme docs warn that if multiple apps register the same scheme, the target app is undefined: https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app
- Separate Bundle ID alone does not solve scheme collision; same Bundle ID prevents side-by-side installation. Exact Minecraft 1.26.71 XAL callback path (internal auth-session capture vs UIApplication/UIScene URL dispatch) is not proven.
- Do not alter Bundle ID/scheme or install over original. Need a real callback trace or authorized distinct XAL client registration. External blocker to safe app coexistence.


## 2026-12-31 08:31 JST — noon plan and latest source-only changes
- Added a manager regression test that blocks an in-flight guest export and proves stop does not destroy the WASM handle until the export exits. The gate is armed after start to avoid intercepting optional on_start. Commits: d86fd47ebd9a83aa9a181a0fbd0f5b75e6b410db, b708a23b94efa04e1986cb691eca8738b6211084.
- Strengthened the coordinator-level permission-revocation/event race test to assert the revoked MOD is absent from both future game-event and game-snapshot routing sets. Commit: 1d33df82dc667846a40852a7dfc2c41d7cbc7fd1.
- Moved native MOD selection persistence off the SwiftUI callback thread; the handler is Sendable, writes are serialized, and UI state commits only after successful persistence. Commits: 1ad5ddb698017fe6e3505cd291f255943cfc7463, c52c5e7092802f2b46eb8ed91cf3013d1bcc317f.
- Fingerprint implementation already exists in Python packager and Swift runtime. V1 hashes the patched arm64 executable, excludes signature payload, normalizes only LC_CODE_SIGNATURE dataoff/datasize and __LINKEDIT filesize, and retains all other bytes including UUID, load commands and __LINKEDIT vmsize. Runtime checks the signed Info.plist digest plus expected Bootstrap dependency/RPATH. Personal SideStore integrity relies on iOS code signing of the app bundle; Ed25519 is optional if independent publisher provenance is required for distribution. Still requires a real pre-sign / SideStore-signed binary pair before the normalization profile can be trusted.
- XAL remains unresolved: exact Minecraft 1.26.71 callback delivery path is unknown; original IPA registers ms-xal-000000004c17c01a. Apple warns duplicate URL schemes route undefinedly. Separate Bundle ID alone does not solve this; same Bundle ID prevents coexistence. Do not alter identity/scheme or overwrite original app/worlds without exact-build callback evidence or authorized alternate XAL redirect.
- UI/package/recovery source review covers detached I/O, security-scoped imports, serialized package transactions, update journals, startup recovery gating, stale permission-grant reconciliation and safe-mode recovery. Native selection persistence now detached too.
- Noon plan as of 08:31 JST: 08:31–09:15 event/stop ordering; 09:15–10:00 fingerprint parity/tamper review; 10:00–10:40 XAL evidence/decision; 10:40–11:30 UI/package/recovery audit; 11:30–12:00 Phase 4 gate and memo closeout.
- Noon forecast: source-audit/documentation closeout may be achievable; validated installable IPA is not responsible to promise because actual SideStore signed-binary comparison and XAL callback path are unavailable and the user freeze prohibits build/test/CI/package/sign/install/device validation. Phase 4 remains OPEN; Phase 5 frozen; no final IPA. All new tests unexecuted.


## 2026-12-31 08:34 JST — stopAll concurrency test coverage
- Added unexecuted stopAll/start regression test: a blocked in-flight guest export must finish, old native handle must be destroyed, and only then may a new MOD session start. Commit 0b8f5288c7138e2d3f2a4f86e1f55e2e010281e3.
- Corrected the existing replacement-start test so its fake bridge blocks the intended invoke after initial session startup, not an optional on_start export. Commit f14b6fc576469a59efe878711ed226b2556f4029.
- No tests/builds run. This adds source coverage only; Phase 4 remains OPEN and Phase 5 frozen.


## 2026-12-31 08:35 JST — stopAll race follow-up
- Added stopAll/in-flight-export/new-start regression source, commit 0b8f5288c7138e2d3f2a4f86e1f55e2e010281e3.
- Fixed the existing replacement-start test to arm the blocked-call gate only after the initial session start, commit f14b6fc576469a59efe878711ed226b2556f4029.
- Both tests remain unexecuted. No build/test was run; Phase 4 open, Phase 5 frozen.


## 2026-12-31 08:37 JST — recovery API contract fix
- Static audit found recoverIfNeeded declared permissionStore optional but dereferenced it unconditionally during stale-grant reconciliation. Changed it to a required non-optional ModPermissionStore; inspected production/test call sites pass the store. Commit 9762290170c51b5e4ce3149c5d8e71682234bf1d.
- This is source-only; no compile/test. Full call-site/compiler validation still required after Phase 4 exit.


## 2026-12-31 08:38 JST — fingerprint tamper tests
- Added parallel Python and Swift vectors: modifying an LC_SEGMENT_64 load-command field changes the canonical digest; duplicate LC_CODE_SIGNATURE commands are rejected. Commits 1934ee3ee90023df35521a6651f659116233b82d and a583383a197c75429169f94cf8d9edfb3aa376f0.
- Required permission store in recoverIfNeeded; commit 9762290170c51b5e4ce3149c5d8e71682234bf1d.
- No tests run. Actual SideStore signed binary comparison still blocks fingerprint release confidence; XAL callback/coexistence still unproven.


## 2026-12-31 08:38 JST — stopAll lock probe
- Strengthened stopAll/in-flight-export/new-start regression with an activeMODIDs probe that must block on the manager lifecycle lock while stopAll waits for the guest call. Commit 69d8d9779b25a1a165a2f6dfe34ec6f1811a64d1. Unexecuted.


## 2026-12-31 08:39 JST — signed update UI I/O
- Moved installed-package scans in signed release check/update actions to utility detached tasks and live WASM session stop/guest teardown to a user-initiated detached task before update install. Commits 44e0201472a8f6cd04c3e7355f3cd81918f9b6a7 and ffcd5adbd4cec2563b3ba0eae211716a3eeec227.
- No compiler/tests run. Swift actor/Sendable validation remains required after Phase 4 exit.


## 2026-12-31 08:39 JST — Mod Menu overlap guards
- Added defensive isWorking guards across file/data/package imports, permission approval/revocation, removal and community MOD download so stale callbacks cannot overlap shared UI operation state. Commit ad19754b5e43fd9cc4c56df50605c8d61a30491c. Source-only, untested.


## 2026-12-31 08:39 JST — revised noon schedule
- 08:39–09:15 event/stop race audit; 09:15–10:00 fingerprint/tamper review; 10:00–10:40 XAL decision; 10:40–11:30 UI/package/recovery audit; 11:30–12:00 Phase 4 gate and project status closeout.
- 3 h 21 min remain. A source-audit closeout may be possible; validated IPA remains blocked by actual SideStore-signed fingerprint comparison, exact-build XAL callback evidence, and the user's build/test freeze. No original app/worlds changes.


## XAL primary-source confirmation — 2026-12-31
- Microsoft's official Xbox Live mobile sign-in example constructs XAL redirectUri as ms-xal- + clientId + ://auth and requires Partner Center game Client ID/Title ID/Sandbox; its audience is Managed Partners. A made-up alternate scheme is not a valid fix without an authorized client registration. https://github.com/MicrosoftDocs/xbox-live-docs/blob/docs/xbox-live-docs-pr/get-started/add-signin-code/live-getting-xsapi-to-sign-in.md
- Apple's custom URL scheme docs say duplicate registrations have undefined target app behavior: https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app
- BeMod coexistence needs an authorized alternate XAL client/redirect or exact-build evidence of internal callback capture. Neither is available. Do not change identity/scheme or overwrite original.


## 2026-12-31 08:42 JST — native activation selection crash recovery
- Found dual-file crash window: activation-order.txt is written before activation.json, but Bootstrap consumes the order file directly. Added Documents/BedrockIOSMods/bootstrap-selection-pending.txt before both writes; Bootstrap skips native MODs while marker exists; ModMenu reconstructs order from durable root JSON and removes marker. Marker remains on any failed rollback, preserving fail-closed behavior. Bootstrap still processes native startup-pending recovery before selection-pending state.
- Added tests for both crash windows and symlink marker rejection. Source commits: 70c77c64606bb3cf73bb911843696b37f4b4cbae, 433ec1faf924ea544d8e8be8a61f3f47e9f5b58a, 6e402e00f50635f0e4bf83ff9f0031fbe566ad8a, 8a1eb34d17596cf4e78b10b4ee45f061d5dd6eaa, 2540a463cc3ddc1d0eefbe977815db5c59cbeae3, 121e93a31646e5619cb04931b6e270c1559d89ff, 5f426b893cd8088cb083e9eb196ac00452098979, 8ca9c7909e6f3a223926d712b7b63a76e7b2e30a, f1d7f0f13c7e110f92d7a2fa57266d996121a393.
- No tests/build/compiler/device validation run; user freeze remains in force. The source mitigation is not yet proven on device.


## 2026-12-31 — permission-revocation event race regression
- Added `testPermissionRevocationWaitsForInFlightGuestEventBeforeDestroyingSession` to `BeModWasmModRuntimeManagerTests.swift`.
- The test starts a WASM session with game-snapshot permission, blocks an in-flight guest event, requests coordinator-level permission revocation, asserts revocation cannot report completion before the event exits, then checks session destruction, durable permission denial, and disabled activation.
- Commit: 0ca7f2b9f727a600c980b2fe45d3b31ce9b7123c.
- Source-only; test/build not run. It supplements existing stop, stopAll/start, replacement-start, and permission-store-write-failure coverage. Phase 4 remains open and Phase 5 build/test/IPA freeze remains unchanged.


## 2026-12-31 08:45 JST — selection recovery hardening
- setEnabled/replaceSelection now reconcile any pending selection marker before new edits. Marker parent must be private (no group/other permissions), matching Bootstrap C check. Failed two-file transaction always retains marker; next launch remains safe and reconstructs order from whatever activation.json state survived. Successful commit test asserts marker cleared. Commits 5f426b893cd8088cb083e9eb196ac00452098979, 8ca9c7909e6f3a223926d712b7b63a76e7b2e30a, f1d7f0f13c7e110f92d7a2fa57266d996121a393, 26949744459947c1d294f2955d3223bb63df70e4, 0a742554967c1ec2c49457ed9cec766077d03bfa, aae68f3cbcd7628cddef21af036b6866cbf746b0.
- No tests/builds/device validation run; marker recovery remains source-only until freeze lifts.


## 2026-12-31 — parallel source audit follow-up
- Re-read the active integration branch at head f9b7ac7997ee50059335b5bfc8035fa6f8854ea4. The permission-revocation/in-flight-event regression test is present in the branch; its activation assertion calls the existing InstallableModPackageActivationStore.isEnabled(modID:version:) API. This resolves the earlier static API-existence uncertainty, but does not establish compilation or runtime success.
- Rechecked runtime teardown ordering: manager stop/stopAll retain the manager lifecycle lock while session teardown runs; permission revocation uses stopIfRunning(invokeStopExport: false), so revoked guest code is not invoked for on_stop. The new test asserts revoke waits for a blocked event, then checks handle destruction, denied permission, and disabled activation. Still unexecuted under the user's freeze.
- Fingerprint source path is implemented in both packager and runtime: signed Info.plist digest is recomputed from the executable; Mach-O canonicalizer rejects malformed/duplicate signature metadata and normalizes only the explicitly documented fields. Release confidence remains blocked on a real pre-sign vs SideStore-signed executable pair; no source-only substitute can prove that.
- Repository tree/source scan found no XAL callback handler or URL-scheme registration/redirect implementation in the current source tree. Existing Minecraft XAL scheme evidence is external IPA metadata only. Therefore XAL coexistence is an unresolved integration blocker, not a code path that can be fixed by changing Bundle ID alone.
- UI/package/recovery pass reviewed ModMenu startup recovery gating, detached package recovery, runtime generation invalidation on suspension, and coordinator-level serialized stop/revoke. Full UI lifecycle and Swift concurrency correctness still require the prohibited compile/test/device pass.
- No build, compile, test, CI, framework generation, IPA packaging/signing, install, or device validation was performed. Phase 4 remains OPEN; Phase 5 remains frozen; original Minecraft app/worlds remain protected; no final IPA exists.


## 2026-12-31 08:47 JST — Mod Menu launch responsiveness
- Kept BootstrapSnapshotBridge.readSnapshot on main thread due its C borrowed-pointer/main-thread contract, but moved embedded framework discovery, manifest parsing, activation JSON read, dependency resolution and selection-marker recovery to a utility detached task before presenting the sheet. Added duplicate-open guard and marked catalog result Sendable. Commits cdaa0f0f8a3a8be01e713029cb24df80dd02c269, dfdde5f49d14ca1515f5b6cb61d61d3bd5906b6d, d33abfe5359474dc8de075654395888a958bf6ea.
- Source-only; no build/test/UI validation. Freeze remains.


## 2026-12-31 — parallel audit continuation (current branch tree 0cc7db71c4cc95ee0195ac92c997d2ceda8f01dc)
- Re-audited event dispatcher and lifecycle composition. Dispatcher deactivation invalidates its generation and clears queued snapshots before callback removal; failed callback unregistration schedules forced adapter teardown. Host suspension performs adapter quiescence on a utility queue, then appends WASM stop to the serial event worker so already accepted guest work drains first. Existing dispatcher tests cover partial registration rollback, failed unregistration teardown, permission revocation during an in-flight tick, and no subsequent delivery. These remain unexecuted due the freeze.
- Re-audited package transaction journal recovery. Recovery restores the prior activation set for activation-pending or missing-package cases; it removes a newly-owned candidate only when ownership was durably recorded, and retains ambiguous packages inert rather than guessing ownership. Permission-grant reconciliation follows journal recovery and intersects grants with permissions declared by currently installed packages.
- Re-audited canonical executable fingerprint parity: Swift and Python suites contain corresponding vectors for signature payload/size normalization, code and load-command tampering, duplicate signature command rejection, malformed signature ranges, and retained __LINKEDIT virtual-size coverage. Python packaging validates framework device platform, install name, minimum OS, ModMenu Bootstrap linkage/RPATH, and atomically refuses output overwrite. These are source/test definitions only; no execution was performed.
- Rechecked packager identity mutation: it preserves the Minecraft bundle ID and does not alter CFBundleURLTypes or XAL scheme. This is deliberately not presented as a coexistence fix. Current workflow notes also warn that the same Bundle ID is treated as the same iOS app; separate-ID plus XAL callback remains unresolved pending authorized redirect or exact-build callback evidence.
- No source defect with a safe, evidence-backed patch was established in this pass. No speculative identity/scheme edits were made. No build, compile, test, CI, framework generation, IPA packaging/signing, installation, or device validation was performed. Phase 4 remains OPEN; Phase 5 remains frozen; original Minecraft app/worlds remain protected; no final IPA exists.


## 2026-12-31 08:49 JST — update rollback off-main
- Moved signed MOD update failure rollback's candidate-session stop and restored-package restart into a user-initiated detached task. Commit 0cc7db71c4cc95ee0195ac92c997d2ceda8f01dc. Source-only; no compiler/test run.


## 2026-12-31 08:50 JST — Mod Menu final source pass
- Async menu preparation keeps Bootstrap snapshot copying on main (required for borrowed C pointers) and moves framework discovery, manifest parsing and activation/marker reads off-main; duplicate opens are gated. Update rollback stop/restart moved off-main. Selection marker test fixtures use exact Bootstrap filename. Commits 0cc7db71c4cc95ee0195ac92c997d2ceda8f01dc and f0e3079f4466af01475d4da95174db4cec98aa50.
- No compile/test/UI validation; remaining after source audit exit.


## 2026-12-31 08:51 JST — queued event revoke regression
- Strengthened permission-revoke race test: emit a second tick while the first guest export is blocked; after revocation stops the session, the queued/coalesced event must drain without a second guest callback. Commit 1d12f2bf843df60dfab6298d4662de5bc89765bf. Unexecuted.


## 2026-12-31 — user approved sacrificing official Minecraft app/data for BeMod replacement
- User explicitly clarified that the official Minecraft app's data does not need to be preserved; losing it is acceptable. This relaxes the prior preservation constraint and authorizes choosing a same-Bundle-ID replacement strategy if technically necessary.
- Current packager source requires `CFBundleIdentifier == com.mojang.minecraftpe`, preserves the original `CFBundleURLTypes` (including `ms-xal-000000004c17c01a`), and prints an install warning that the output cannot coexist with the original Minecraft app. Therefore the current packaging identity already follows the replacement model; no Bundle ID mutation is required.
- Consequence: the duplicate custom-URL-scheme conflict can be removed by having only the BeMod-signed Minecraft app installed. Depending on iOS signing identity, the official App Store app may need to be uninstalled before SideStore installs the re-signed same-ID build. This is a deployment-path hypothesis to validate later, not a claim that installation or XAL authentication is proven.
- XAL callback scheme must remain intact. Same-ID replacement removes the two-app scheme collision but does not by itself prove the exact 1.26.71 XAL callback flow or Xbox sign-in success.
- Original app/world preservation is no longer a release requirement. Still do not uninstall or overwrite anything before a built IPA is ready and its install path is verified.
- This user decision does NOT lift the previously explicit build/test/CI/package/sign/install/device-validation freeze. Continue source-only work until Phase 4 static audit exit; no build/test was run as a result of this clarification.


## 2026-12-31 08:52 JST — selection marker permissions
- Added test rejecting a non-private (0755) marker directory, matching Bootstrap C fail-closed directory permissions; fixture mode explicitly set. Commits 87ebe6e7547a0f1acc9f12b969e05552c193c8fa and 1065b56f751dd042b862bc9d403b842576bd7062. Unexecuted.


## 2026-12-31 08:53 JST — XAL source identity guard
- Packager now requires exact Minecraft 1.26.71 callback scheme ms-xal-000000004c17c01a and rejects missing/other schemes; tests added. This protects XAL metadata during repackaging but does not solve duplicate-scheme app routing. Commits b11f53b0167779f6591387cf41cbdb9956a662b8 and ea994d8c8cc19ed4d30789f4db242a20a0a37ad1.
- Coexistence remains blocked by lack of authorized alternate XAL client redirect or exact-build callback trace.


## 2026-12-31 08:54 JST — menu recovery status freshness
- Menu now samples package-recovery readiness after async catalog preparation completes, avoiding stale recovery warnings. Commit 281870d9604088552b0f01b3af3a049050481e8b. Source-only, untested.


## 2026-12-31 08:56 JST — XAL callback path nuance and report tool
- Refined XAL coexistence analysis: ordinary app-level custom URL routing is ambiguous with duplicate schemes, but Apple guarantees ASWebAuthenticationSession delivers callback only to the initiating session even when multiple apps register the scheme. Therefore exact Xal.framework callback path is decisive; do not assume collision or safety.
- Added read-only Tools/ipa_xal_callback_report.py plus tests to scan minecraftpe/Xal.framework for ASWebAuthenticationSession, WebKit, URL callback and XAL strings, and list dylib dependencies. Commits 505fc80c8bf6e0580adda07b00842503c82d865a and 7719e86c1cb774df7d25d68e551f1b0047f39f64.
- User can run: python3 Tools/ipa_xal_callback_report.py "Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa". Static strings are triage only, not proof. No IPA modifications.


## 2026-12-31 08:58 JST — XAL report output bound
- Capped XAL printable-string evidence at 80 entries per binary and reports total/truncated state; tests updated. Commits b5d5f98d3f25c54cdf05e2f6dba5ab45938ef95c and 707a2c863ecb0255f1b077e8edacd759efd2594d.


## 2026-12-31 08:59 JST — XAL report priority
- Report now sorts authentication-session/callback evidence ahead of generic openURL strings and retains bounded output; tests cover priority. Commits 3849f6f3ae666658123ae463e435f7e60c87b1d4, 39bea364fce2d6ff0429fbe15817fbc3355406ec, 72766c0c0cf5825e0e44de75ec4a0253cf2bf4cc.
- Still only static triage, not callback-path proof.


## 2026-12-31 09:00 JST — XAL report import path
- Fixed report script import to resolve the shared Mach-O parser from lowercase tools/ while report lives in Tools/. Commit f3fbba4362721c673f80764f3ef61e92a8d5688c. No Python tests run.


## 2026-12-31 09:01 JST — XAL report test import
- Fixed the test module's import path to uppercase Tools/ (separate from lowercase tools/). Commit 9483776fa3e08634c5ae637e64c6428928fa5547. Tests not run.


## 2026-12-31 09:02 JST — exact marker path alignment
- Swift marker URL now uses NSHomeDirectory()/Documents/BedrockIOSMods, matching Bootstrap.c getenv("HOME") path exactly. Commit bd18a55e64e1ad2ce267441e81ba9b3846e5bd9d. Runtime path check still needed after freeze.


## 2026-12-31 09:03 JST — SHA-256 performance
- Found the dependency-free SHA256Hasher appended every byte individually; hashing the hundreds-of-MB Minecraft executable would be unnecessarily slow. Apple targets now use optimized incremental CryptoKit SHA256; fallback retained for non-CryptoKit platforms. Existing vector/incremental/file tests remain unrun. Commit e8e8808917d2091f3c0b05dbbad0222148c68353.
- Device timing/memory profiling still required after freeze.


## 2026-12-31 09:05 JST — WASM process-crash recovery
- Found stale `.running` isolation records after process death: a fresh manager previously accepted only `.ready`/`.starting`, preventing restart after kill during/after on_start. Added isolation-store recovery to reconcile stale `.starting`/`.running`/`.stopping` to `.ready` or `.discovered` per desiredEnabled, preserve quarantines, and run once per fresh manager before first session. Tests cover enabled/disabled/quarantined states, idempotence and manager restart. Commits c2a6ed49ffa22a35c2b7893c953f7e8ed9131a39, 966a851db4000d119c1e2462a4983574dcd8f3c8, 3cef6e326ff05294fed4e5be422aa98ab1c38937, 87421d928b4873eb030489051926c68eda005257.
- No tests run; device kill/relaunch validation remains after freeze.


## 2026-12-31 09:08 JST — canonical fingerprint strictness
- Python packager and Swift runtime hashers now require LC_CODE_SIGNATURE cmdsize exactly 16 bytes, rejecting oversized/ambiguous command payloads. Matching malformed-command tests added. Commits c30da8f619ccaae350f5862b4fa0e01c4e840f62, 2c591684f94082e25f6649a2eb8f9c16145250dc, 2d0d925fff0c86163ef48cf8d9e6b633ab09964a, 8c26cdfdcaaacfd2f01a6128dfd58b83ae1714b3. Unexecuted.


## 2026-12-31 09:10 JST — package identity cleanup
- Found inactive package disable/remove after suspension could leave isolation records desiredEnabled=true, leaking exact identity slots. Disable/remove now clear records even with no live session; fallback store cleanup when composition is absent. Import/update stop previous identity before replacing bytes while preserving activation; failure rollback restarts prior selection through composition startup-recovery gate. Commits 5dd8512ee434fe843f2d2cb7e74071d730e2323b, 4fd45977b9dcc73a8b2dc634fb299ffe327a0658, 9f5462db8cd689bfcef9a0c4347211b4db3d8bd7, 5c3e44e2669f9bc09c091186d5d24b8146256b1e.
- No tests/build run; import/update rollback and inactive removal tests remain post-freeze.


## 2026-12-31 09:12 JST — inactive identity cleanup regression
- Added coordinator test proving stopLiveSessionPreservingActivation clears desiredEnabled for stale/inactive identity while preserving package activation selection. Commits b83d258d37bc8df3ff815c6291d51a0dbc278209 and f22fafabc042538d64911f98141ad115c5d77ee2. Unexecuted.


## 2026-12-31 09:14 JST — identity cleanup errors surfaced
- stopLiveSessionPreservingActivation now propagates isolation-store reconciliation failures rather than swallowing them. Import/update replacement aborts if cleanup cannot persist; update rollback best-effort cleanup preserves original error. Coordinator test updated. Commits 403c0c9f0431fdf54ff58f78b97c2901d59b28b6, a6fc5a8488f5157037667c2ffbd0ba7d86ee8807, dd5eba5d1e70bb0fc8ddff25982619ff62158339. Unexecuted.


## 2026-12-31 09:16 JST — package journal recovery before restart
- Import/update failure handlers now explicitly call InstallableModPackageUpdateCoordinator.recoverIfNeeded with permission store before restarting previous selection. The host startup gate alone did not recover this package journal. Update recovery reconstructs stores on detached worker; if cleanup/recovery fails, restart is suppressed and combined error surfaced. Commits 4a00bd287a3b9abbf76f3b29a20e8ba92c9d6c81, a94e0c7a23edd71a868661311e9aa78c345a4093, 84fa8b82050900cf53db0328c5647a5a0b2e399b. Unexecuted.


## 2026-12-31 09:18 JST — canonical fingerprint schema versioning
- Added explicit canonical fingerprint schema version 1. Packager writes `BeModCanonicalExecutableFingerprintVersion=1` with canonical SHA-256; runtime rejects missing/unknown versions. Python and Swift tests assert metadata/version. Commits b748dd47b8d5afdd6f04dcbaad162fb5a7bed30f, da965471c4f50f8768b1922986587afe87b0b44a, a6bfeb2a727c7155884b4b7887eaecd11db3717e, 4d80dbbdd65f2c683e2410ae9759a841c343d485, 8ab143823595e2880b8d90ad5cf1eef2b64c1482. Unexecuted.
- Exact SideStore-signed pair still required to prove post-sign stability.


## 2026-12-31 noon closeout roadmap (checkpoint 09:18 JST)
- 09:18–09:45: permission/event/stop race and lifecycle lock-order audit.
- 09:45–10:25: signed fingerprint canonicalization parity, schema version and tamper test-vector review.
- 10:25–10:55: XAL callback path analysis from user's static report if supplied; no app identity change without evidence.
- 10:55–11:35: SwiftUI callback/UI I/O, package management, transaction recovery, native selection and WASM crash recovery final audit.
- 11:35–12:00: Phase 4 gate, source-side blocker list, roadmap/memo handoff.
- Forecast: source audit closure and regression suite preparation are plausible by noon if no new blocker appears. A verified final IPA is not responsibly promised by noon because build/test remains frozen until Phase 4 exits and exact signed-pair/XAL evidence is outstanding. No intermediate/diagnostic IPA will be misrepresented as final.


## 2026-12-31 09:20 JST — signed MOD update pipeline off UI actor
- Moved feed verification, package scan, stop, download/install, synchronous health checks, journal recovery and rollback restart into one detached user-initiated task. Previously synchronous package/archive work ran after async awaits in a SwiftUI callback and could block the main actor. UIKit lifecycle flags are sampled before handoff. Commit 20c4f2dc3f1e2a6cbf40eb86bf9975715466cfeb. No tests/build; concurrency and UI responsiveness need post-freeze verification.


## 2026-12-31 09:21 JST — detached update capture
- Freeze validated pinned-key map into immutable let before detached update task to avoid mutable-local capture. Commit d111a124dd457bea61b8acd9f463d01a5c1b1f36. No compiler run.


## 2026-12-31 09:24 JST — signed network workflows off UI actor
- Moved signed release-feed checks/trust-store reads/package scans, community catalogue signature verification/sequence persistence, community artifact downloads and host IPA download/verification into detached utility tasks. Immutable pinned-key maps cross the task boundary; UIKit/Bundle values sampled before handoff. Commits 05e479adf5e0c0e0ace20293efc1b49e7af43b9c, 17fe2ff7daf53360be3c45ba3500dd599d6c70ce, 65be10708470bc2363f72624c9047d6b8929238f, 607ffab37b075f7c9df494b90767752bcd06bda0. Unexecuted.


## 2026-12-31 09:28 JST — atomic stopped identity normalization
- Added `markAllStoppedAndDisabled(forMODID:)`: after synchronous teardown, atomically disable every exact identity for a MOD ID, normalize stale running/stopping/ready states to discovered, preserve failed/quarantined. Wired into stop/revoke/update-preserving stop and UI fallbacks. Tests cover idempotence, quarantine, stale state and activation preservation. Commits 1947283813b7d4f11a46ef1e2b53c9f13e112682, ce93fb3ada28efa80e1e306f46dac452324f091c, 11f15acbaaef86c46aa07c079ce13bc7c47584fe, baab64117eefc4b36b7d4beb44a54b399944262d, 5d8b1975a2b1c69e1b3a5bb61c50765b791c8e8a. Unexecuted.


## 2026-12-31 09:31 JST — XAL report extractor fix
- Corrected double-escaped printable-ASCII regex in `ipa_xal_callback_report.py` that truncated/omitted strings. Expanded probes for ASWebAuthenticationSession/Safari APIs, XAL web event hooks, URL dispatch selectors and Microsoft XAL keychain access-group/SecItem APIs. Added NUL-separated string regression test. Commits e1d1c9af651d361c613aabd85a239f98b6e97bec, 27123ee929fdade5f1db64c91f799861286c3b17, 6f66f14f9547381d6ddb4113db30bd3872abccb2. Unexecuted; static report still not runtime proof.


## 2026-12-31 09:33 JST — XAL coexistence evidence refined
- Apple documents that ASWebAuthenticationSession sends the callback only to the calling session even when multiple apps register the same custom scheme: https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession. Thus duplicate `ms-xal-...` is safe if this is Minecraft 1.26.71's actual XAL path.
- Microsoft XAL iOS setup docs specify registering `ms-xal-<clientId>` and Keychain Sharing group `com.microsoft.xal`; XAL sign-in docs expose `XalPlatformWebSetEventHandler`. Exact Xal.framework browser/callback implementation and post-SideStore keychain entitlement remain separate unresolved checks. Decrypted source IPA has no embedded entitlements, which does not establish installed app entitlements.
- Keep original Minecraft app/worlds untouched; prefer separate BeMod Bundle ID. No XAL completion claim until exact report and signed entitlement evidence are reviewed.


## 2026-12-31 09:35 JST — Xal.framework version surfaced
- XAL report now includes embedded `Xal.framework/Info.plist` identity/version fields; added synthetic IPA regression test. Commits 3c8e337332fb847ba92501763388225c25b0e9c4 and 31f28c2c00ae72f52d76e088b27fea49ae889160. Unexecuted.
