# BeMod deliverables archive

This repository is the durable archive and hand-off point for BeMod work. Do not rely on chat attachments, temporary download links, or conversational context as the only copy of a deliverable.

## Archive rules (effective 2026-12-30)

1. **Every assistant-created project file is archived.** Source code, scripts, configuration, build recipes, SDK templates, sample mods, documentation, analysis reports, and generated text artifacts must be committed to GitHub.
2. **Source of truth for implementation files:** `370kanato/Bedrock-iOS-ModLauncher`, on the active engineering branch. The complete files live there; this memo repository records their paths, purpose, commit, and status. Do not duplicate large source trees here unless a standalone snapshot is specifically useful.
3. **Source of truth for project records and analysis:** this repository. Keep dated session notes and link them from this index or the project memory.
4. **Binary deliverables** (IPA, XCFramework, archives, large analysis bundles) must not be represented as archived merely because a link was shown in chat. Preserve them as GitHub Release assets or another durable GitHub-hosted artifact, with filename, size, SHA-256, source commit, and build/validation status recorded. Never upload a binary that has not actually been produced or verified.
5. **No silent omissions:** if an artifact cannot be recovered from the current repository/session, list it under "Recovery required" with the exact known filename and reason. Do not invent a replacement or claim it is archived.
6. **Before handing a file to the user:** commit the file or release asset first, verify the GitHub URL, then provide the link. Include the commit SHA and whether it is source-only, unbuilt, built, or device-validated.
7. Keep the user's build freeze in force: no build, compile, test, CI, Cargo, XCFramework generation, IPA packaging/signing, installation, or device validation until source-side blockers are resolved and source checks are complete.

## Archived project records

The following records are already present in this repository:

- `BEMOD_PROJECT_MEMORY.md` — consolidated project memory.
- `BeMod/2026-12-30-host-runtime-integration-progress.md` — host/runtime integration status and known blockers.
- `BeMod/2026-12-30-repository-source-audit.md` — source audit.
- `BeMod/2026-12-30-integration-work-checkpoint.md` and `BeMod/2026-12-30-runtime-integration-checkpoint.md` — integration checkpoints.
- `BeMod/2026-12-30-deep-analysis-*.md` — IPA analysis findings, dependency pin corrections, and queue findings.
- `SESSION_2026-12-29_*.md`, `SESSION_2026-12-30_*.md` — session decisions, requirements, and investigation notes.

## Engineering deliverables (canonical files)

Repository: [370kanato/Bedrock-iOS-ModLauncher](https://github.com/370kanato/Bedrock-iOS-ModLauncher)

Active branch: `feature/bemod-foundation-integration-20261230`

Known source deliverables already committed there include:

- WASM runtime Rust crate and C ABI: `Runtime/BeModWasmRuntime/` (including `Cargo.lock`, `src/lib.rs`, public header, and `build-xcframework.sh`).
- Dispatch-only runtime workflow: `.github/workflows/build-wasm-runtime.yml`.
- Swift runtime coordinator and host API registry/bridge: `Sources/BedrockModCore/` (community-store destination hardening: `320fd73a05a9fadb8b75211f5b906b2601eb80d1`; testable validation helper: `8c8a16578012b9e53267f5182690129da67ee9e3`; destination regression tests: `6543e6773c39fd439deb2aee329d10e7c81b5f41`; startup activation transaction-race fix: `ae3c591f49a77930ebd076e4e3efac639f2039ad`; transaction-locked activation choices and runtime stop (`2be705f9c841650899d24e64d269e11b2835a2cc`, `830362e45dc3416b0dcad5a066a4e90c09b61683`, `1eeb72540d38ac35bac5801031e9bd26a67df9ba`, `af42a365e4e845ca37e9157ae3bea848281fab35`); cross-instance activation lock: `91b16df13d85d78085684967a1dc1d839a8be403`; concurrent-write test: `191d6cbe5602289d6269eeb8d2a9655152f217d0` and collector correction `d2c5cf65e24a719c9d8c08d969cd6cbadcd3d1ff`; Swift interpolation correction `0e713de4b96dad7a1c827deef8ce216bda793b61`; all source-only, unbuilt). Additional live process-footprint telemetry: `Sources/BedrockModCore/BeModProcessMemoryMetrics.swift`; dispatcher payload and HUD/F3 mapping commits `ad952a393bde043aab01f7771a22d65b8b7f41ef`, `e546a4dae85e3f0d901a7ba51a38ed24aa8a5afe`, `0248c29cab6997a6cb651f348b1e5dd552776944`, `94dde9825807ee0870bd195a09e3abfcdc66b0ae`, `6ac18df36d595f599a6eb24613426f54d069f1c4`, `95c9222b84d599421ac4826b6c2c22448022edc2`, `2bb4e0b728dcc760518a90e50cb3995a7cf4a016`, `2e4cf5aba85815a1a39809a3306388b4fe9fc3c2`; source-only, unbuilt).
- Built-in HUD and Mod Menu integration: `Sources/BedrockModMenu/`.
- Entity-culling policy: `Sources/BedrockModCore/BeModEntityCullingPolicy.swift`.
- SDK templates, CLI resources, sample mods, and architecture/update/ecosystem documentation: `SDK/`, `Sources/BeModPackageCLI/`, `docs/`.
- IPA preparation tooling: `tools/prepare_minecraft_ipa_dual.py`.

The current branch's exact HEAD and per-file commit history must be refreshed from GitHub before relying on this list as a current inventory. The latest known engineering commit at the time this archive rule was added is recorded in the dated project memo, not assumed to remain HEAD.

## Binary / attachment recovery required

- No claim is made here that a final IPA or XCFramework has been produced. The build freeze explicitly prevents those operations until the source gate is cleared.
- Previously shared/generated binary or large analysis attachments are only considered archived if their exact bytes exist in a verified GitHub Release asset or repository object. A filename or old chat link alone is not proof.
- If an earlier assistant-provided file is absent from both repositories and cannot be retrieved from the current session, record its exact filename and ask for only that specific file when recovery becomes necessary. Do not ask the user to re-upload everything.

## Update log

- 2026-12-30 — Established this archive policy and initial inventory. Existing source files remain in the engineering repository; this memo repository is the durable index and record.
- 2026-12-30 — Indexed HUD process-memory refresh and state-preservation regression test (`95c9222b84d599421ac4826b6c2c22448022edc2`, `2bb4e0b728dcc760518a90e50cb3995a7cf4a016`, `2e4cf5aba85815a1a39809a3306388b4fe9fc3c2`); source-only, unbuilt.
- 2026-12-30 — Indexed the parallel runtime/game integration audit `Docs/analysis/2026-12-30-parallel-runtime-game-integration-audit.md` (engineering commit `c2e28b435fd56bd5f4dc30703aa89e14b7c136a5`) and real process-footprint telemetry source commits (`ad952a393bde043aab01f7771a22d65b8b7f41ef`, `e546a4dae85e3f0d901a7ba51a38ed24aa8a5afe`, `0248c29cab6997a6cb651f348b1e5dd552776944`, `94dde9825807ee0870bd195a09e3abfcdc66b0ae`, `6ac18df36d595f599a6eb24613426f54d069f1c4`, `95c9222b84d599421ac4826b6c2c22448022edc2`, `2bb4e0b728dcc760518a90e50cb3995a7cf4a016`, `2e4cf5aba85815a1a39809a3306388b4fe9fc3c2`); source-only, unbuilt.
- 2026-12-30 — Indexed community-store download hardening (`320fd73a05a9fadb8b75211f5b906b2601eb80d1`), testable validation helper (`8c8a16578012b9e53267f5182690129da67ee9e3`), destination regression tests (`6543e6773c39fd439deb2aee329d10e7c81b5f41`), startup activation transaction-race fix (`ae3c591f49a77930ebd076e4e3efac639f2039ad`), cross-instance activation lock (`91b16df13d85d78085684967a1dc1d839a8be403`), and concurrent-write test/collector (`191d6cbe5602289d6269eeb8d2a9655152f217d0`, `d2c5cf65e24a719c9d8c08d969cd6cbadcd3d1ff`, `0e713de4b96dad7a1c827deef8ce216bda793b61`); source-only, not built or tested.


- 2026-12-30 — Added exact-build direct ARM64 caller tracing helper \`Tools/trace_minecraft_direct_callers.py\` (engineering commits \`2c9009bce92846b85f670015d4860b4c312a459c\`, \`58d3236565df26afe3ef271aa602f491bf18b8af\`). It scans direct \`BL\` callsites for selected VAs and emits Capstone caller-function windows; it does not resolve indirect/Objective-C/vtable calls and has not been run on the user's IPA.
- 2026-12-30 — Hardened adapter registry callback safety with in-flight leases and lifecycle transition draining (\`ccebad38084d49f8c23af85e0f9d471349ea2bcb\`, \`9047e41499b12b31a10bd6c6317081666a70cd63\`) and added a cross-thread callback/registry reentrancy regression test (\`c8ba229b0920c825ea950e2bb558dc5351fb25c2\`). Tests remain unexecuted under the source-first freeze.
- 2026-12-30 — Expanded engineering audit with ABI v3 / host link-path static review, Apple Dispatch thread semantics, the new caller-tracing workflow, and remaining Tick/Render/Entity-Culling evidence gates (engineering audit update \`90cd7895660adff47b6f1f57e44fae18c0bf0985\`).
- 2026-12-30 — Updated the dated runtime integration progress memo (memo commit \`36fb5ec237fd7877f2c7ea321a2929ab510dbde7\`).

- 2026-12-30 — Made the direct ARM64 caller tracer usable when a-Shell lacks Capstone: optional import plus bounded project-decoder fallback, with raw bytes preserved and register annotations explicitly marked unavailable (engineering commit `51d9658abe6350e65682123839561a4755800a36`; progress memo commit `abe8f4be529f2346856d2efb033a9bde8e2086cf`). User's initial run failed at missing `capstone`; the zero-byte JSON is not evidence. Updated script still needs to be downloaded and run on the exact IPA.


## a-Shell tracer import correction (2026-12-30)

- Follow-up review found the previous optional-Capstone change had accidentally left an unconditional Capstone import above the guarded import. This explains why the user's second run still raised `ModuleNotFoundError`; the earlier note overstated the fix as complete.
- Removed the stale unconditional import. The remaining guarded import sets `Cs = None` when Capstone is unavailable, and the caller tracer uses the project's `decode(word, pc)` fallback while retaining raw instruction bytes and marking register annotations unavailable.
- Corrective engineering commit: `32dc5af844b61d5e6d11df9e86052789d92d2a9f`.
- User should re-download the script and rerun the exact command. The previous zero-byte JSON is invalid; no IPA analysis has yet been produced. No test, build, Cargo, XCFramework, packaging, or device validation was run.


## Raw download cache diagnosis (2026-12-30)

- User's retry still downloaded a 7,973-byte script whose line 20 unconditionally imported Capstone. The committed corrected file is 9,268 bytes and line 20 imports only the local lifecycle helper; Capstone is imported inside a guarded `try/except` at lines 22-25.
- Verified the corrected content through GitHub at immutable commit URL `https://raw.githubusercontent.com/370kanato/Bedrock-iOS-ModLauncher/32dc5af844b61d5e6d11df9e86052789d92d2a9f/Tools/trace_minecraft_direct_callers.py`. Use the commit-pinned raw URL rather than the mutable branch URL to avoid stale raw content/cache.
- The repeated 0-byte output remains invalid. No IPA analysis evidence exists yet; no tests/builds were run.
