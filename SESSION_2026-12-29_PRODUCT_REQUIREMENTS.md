# BeMod requirements correction — 2026-12-29

The user says the project has drifted and requires implementation to follow agreed decisions directly. This note records the additional product requirements and the audit facts; it does not claim the features are implemented.

## User-confirmed requirements
- Build a genuinely useful public MOD API/SDK, not only a draft lifecycle ABI.
- Support external MOD package import from Files and then actual execution through a supported runtime. Keep import/storage and runtime execution as separate milestones.
- Upgrade HelloMod from a diagnostic-only sample into a meaningful MOD demonstrating real supported API behavior.
- Implement a real updater, not just update architecture/journal/verification scaffolding. Include feed, trusted keys, download, compatibility checks, update UI, apply, health checks and rollback. Host IPA updates remain a re-sign/reinstall flow.
- Add a left-side navigation area with Mods and Settings.
- Support data packs as a first-class separate package type. BeMod's chosen extension is `.bedatapack`. Define a versioned format, validation, Files import, enable/disable, dependencies/conflicts, update, removal and rollback. Consider explicit import adapters for compatible Bedrock `.mcpack` / `.mcaddon` formats. Do not conflate Java datapacks with Bedrock packs or claim execution before the application/runtime path is implemented.

## Audit facts at time of note
- PR #9 head: `07191a51d2990f1bf4d2bced51b66f6fa4cf61bc`; still draft/unmerged.
- CI run `52488929581` passed all 17 steps for that exact head; CI success is not device validation.
- Current public header is explicitly a draft host lifecycle ABI; it does not expose verified player/world/entity/render/tick gameplay APIs.
- HelloMod logs lifecycle and writes `diagnostics.log`; it is diagnostic-only.
- Files Incoming-folder workflow is described in the implementation README as source implemented but not device verified; package validation/storage does not execute WASM/gameplay code.
- Update architecture exists, but updater client/feed orchestration/trusted key management/permission UI/runtime health checks are listed as incomplete.
- Inspected ModMenu source is Mods-focused and has no left-side Mods/Settings navigation.
- No data-pack implementation was established in the audit.

## Execution rule
Maintain one requirements checklist with evidence states: planned, source implemented, unit-tested, CI-passed, device-verified. Work in vertical slices and do not claim completion from docs or source presence. First validate Files import on device, then establish a safe execution path, implement real API capabilities and HelloMod sample, implement data packs, and complete updater + Settings UI. Keep native Framework additions separate because normal iOS requires embedding/signing them into the host IPA.
