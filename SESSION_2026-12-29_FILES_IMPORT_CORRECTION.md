# BeMod session correction — 2026-12-29

## Why this note exists
The user explicitly created https://github.com/370kanato/Chatgpt-memo so the assistant would consult durable project context and not lose decisions between conversations. Before continuing BeMod implementation, read `BEMOD_PROJECT_MEMORY.md` and relevant implementation-repository state. Do not rely on chat recollection when the repository memo can be checked.

## User correction: use the Files app directly for MOD placement
The user corrected the assistant: the in-app Mod Menu import flow had already been difficult/unreliable to use, and the agreed direction was to install/place MOD package files directly through the iOS Files app instead. Do not send the user back to retry the in-app Import picker as the proposed solution.

Expected direction:
- Provide a dedicated user-visible BeMod MOD folder in the app's Files-visible storage, intended path such as `On My iPhone -> Minecraft -> BeMod -> Mods` (confirm actual app display name/visibility from target configuration rather than assuming).
- User places supported package files in that folder using the Files app.
- BeMod discovers files from the folder, validates them safely, imports/registers them in its package store and shows their status in the Mod Menu.
- Discovery/import must be idempotent and handle duplicate, invalid, incomplete, and interrupted files safely.
- Decide and document whether successful source files are retained, moved to an archive/processed folder, or removed; never silently delete user files.
- This is distinct from `fileImporter` / document-picker UI. The picker must not be the only way to import.
- Inspect the iOS app target, Info.plist/build settings, app entry point, package-store paths and ModMenu callback wiring before implementing. Consider Files visibility settings such as `UIFileSharingEnabled` and `LSSupportsOpeningDocumentsInPlace`, but verify the correct target and user-facing behavior; do not assume keys alone prove the workflow.
- If exposing Documents makes more than the intended folder visible, document the UX/security trade-off and choose the safest supported design.

## Scope and truthful capability boundary
- The immediate Files workflow is package placement, discovery, validation, storage and management.
- Current package rows may truthfully show STORED / runtime unavailable. Do not imply that placing a `.bemod` or ZIP file makes gameplay code execute: WASM runtime execution is not implemented.
- Native Framework MODs still require embedding into the IPA and signing/reinstallation. Do not promise arbitrary downloaded native Mach-O loading.
- Keep package import/runtime milestones separate: Files placement working does not prove third-party gameplay execution.

## Current known project state carried forward
- Implementation repository: https://github.com/370kanato/Bedrock-iOS-ModLauncher
- Feature branch: `feature/bemod-package-import-20261228`
- Draft PR #9: https://github.com/370kanato/Bedrock-iOS-ModLauncher/pull/9
- Existing device-tested milestone is Minecraft launch/world entry with built-in Mod Menu and HelloMod active from the earlier test IPA. This does not validate the Files-folder workflow.
- Previous memo states PR #9 CI was pending/diagnostic at its last recorded checkpoint. Always inspect the live PR head and exact latest-head Actions result before claiming CI success or creating another IPA.
- Preserve original Minecraft IPA and all existing test IPAs.

## Required working behavior
1. Read this repository's project memory before acting on BeMod.
2. Inspect the live implementation branch/PR and actual source before proposing or claiming changes.
3. Implement the Files-folder workflow as the next distinct milestone, rather than reverting to the in-app picker.
4. Keep notes factual: distinguish inspected, changed, committed, CI-passed, packaged, installed, and device-verified.
5. Do not claim background work, a build, tests, or device behavior unless actually performed and evidenced.
6. Update this memo repository when durable decisions or verified milestones change.
