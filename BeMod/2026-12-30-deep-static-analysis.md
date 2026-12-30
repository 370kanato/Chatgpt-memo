# BeMod project update — 2026-12-30 deep static analysis

The user supplied `BeMod_IPA_OneShot_Report_Deep.zip`. All six static-analysis passes completed with status `ok`. IPA SHA-256 `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`; executable SHA-256 `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`.

Key evidence:
- `0x10001e628` computes `self + mMainQueue` and BL-calls `0x100022418`; callee semantics unresolved.
- `0x10001e668` returns the address of mMainQueue.
- `0x100020754` is a complex teardown routine with repeated indirect calls and calls to `0x107c117c4`.
- `0x10002082c` initializes the queue structure and calls `0x107c117c0`; partial decoder limitations prevent inferring exact type/thread contract.
- `0x103465c28` has several vtable-shaped indirect calls and clears a pointer before final destruction-shaped branch; exact targets/types remain unresolved.
- Multiple requested helper addresses are branch veneers; follow destinations:
  `0x107c22014 -> 0x10fbc1418`, `0x107c21ed0 -> 0x10fbc0c8c`, `0x107c21f08 -> 0x10fbc1ebc`, `0x107c21f70 -> 0x10fbc1eb0`, `0x107c126d0 -> 0x10fbc4e40`, `0x107c12634 -> 0x10fbc4960`, `0x107c12b20 -> 0x10fbc70c0`, `0x107c12b40 -> 0x10fbc71c0`, `0x107c21ebc -> 0x10fbbee2c`.
- Correction: `0x107c117c4` was called by teardown but its own implementation window was not included; do not claim it is decoded.

The report orchestrator commit `a7e92c2e7f8aa90010149e86b29ec4644473bebf` now includes the missing factory/queue addresses and veneer destinations in the next report batch. Engineering evidence note: `568f443649e85034dc259f8e88ededdf14611947`.

Build freeze remains active: no build/compile/test/CI/sign/package/install/device validation until factory ABI, queue semantics/thread affinity, platform dispatch, lifecycle safety, and source integration audits are resolved. This update is static analysis only.
