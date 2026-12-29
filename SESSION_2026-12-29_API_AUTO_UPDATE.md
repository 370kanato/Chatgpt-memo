# BeMod automatic API / SDK updates — 2026-12-29

User-confirmed requirement: API additions and related platform updates should be discoverable and updateable automatically, not require manually rebuilding every MOD or manually editing API files.

## Required architecture
- Versioned signed platform manifest: host/API/ABI/SDK/runtime versions, capability IDs, Minecraft build fingerprints, compatibility ranges, package schema versions, hashes/signatures.
- Trusted release feed and update client: periodic/manual checks, release notes, compatibility impact, verified download, atomic staging/apply, health checks and rollback.
- Capability-based API: each MOD declares required/optional capabilities and version ranges. The host allowlists only capabilities actually implemented; missing required capabilities block activation with clear diagnostics.
- Keep SDK headers, generated docs, templates, samples and compatibility metadata synchronized from a canonical schema where practical. Include deprecation and migration notices.
- Update channels (stable/beta/developer), user auto-check/download controls, staged rollout, trusted-key rotation/revocation, diagnostics and safe network policy.

## Critical iOS distinction
- Data-only metadata, docs, templates and compatible interpreted runtime modules may update without an IPA only when the installed host already contains support for them.
- New native API implementations or embedded native Framework changes require a rebuilt, signed host IPA and reinstall/re-sign flow on normal iOS. Never promise silent arbitrary native API updates.
- MOD and data-pack updates remain separate package update tracks.
- A manifest cannot create new native capabilities; it may only describe capabilities implemented and allowlisted by the installed host/runtime.

## Test requirements
Old MOD/new host; new MOD/old host; required/optional missing capability; interrupted/corrupt download; signature failure; schema migration; rollback; deprecation warnings. Track source, tests, CI, release-feed, client-apply and device-verification evidence separately.
