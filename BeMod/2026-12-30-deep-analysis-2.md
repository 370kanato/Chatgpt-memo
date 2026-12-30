# BeMod deep analysis 2 — 2026-12-30

## Report received
User supplied `BeMod_Deep_Analysis_2.zip`. All six original passes returned `ok`:
IPA inspection, chained slot, direct BL xrefs, lifecycle disassembly, ivar offset refs, deep function windows.

IPA SHA-256: `9a99ef6b7aa00eb98c988038715330026cb03413652ca7dfab4261014cac4654`
Executable SHA-256: `a3fd046fb9eceec2efe52414d66eba75e6692304bcae0baf2ed1fcfbd0acd1f2`

## Newly confirmed static evidence
- `0x10001e410` is a function with range `[0x10001e410, 0x10001e628)`.
- It reads the controller's `mCreateGame` field via ivar offset storage at global `0x11212db08`, loads a callable-related field at offset +16, then executes `blr x11` at `0x10001e468`. This confirms an indirect invocation through the stored factory callable. It does not yet prove the concrete target, complete C++ ABI, or safe hook.
- `0x100022418` is a function with range `[0x100022418, 0x1000227e4)`. It is called from `0x10001e628` after the mMainQueue address is formed. It calls `0x107c117c0` at multiple sites and manipulates linked/segmented internal structures. This is strong evidence for a queue operation, but the exact operation and concurrency/thread contract are not yet established.
- `0x100020754` walks queue-associated structures, invokes element destruction indirectly, and calls `0x107c117c4` for deallocation. The target itself was not disassembled in this report.
- `0x10002082c` initializes a structure and repeatedly writes a sentinel pointer into offsets through +520; it calls `0x107c117c0` at `0x100020964`. This does not establish the queue's full type or thread contract.
- `0x103465c28` includes multiple vtable-shaped indirect calls, clears a stored pointer, and branches to a function pointer loaded from an object vtable. Concrete method identities and ownership remain unresolved.

## Important correction: __stubs vs __text
The deep-function analyzer labels destinations such as `0x10fbc1418` as `outside_text`. The IPA metadata shows these addresses are inside `__TEXT,__stubs`, whose section begins at `0x10fbbd050`, size `0x5784`. They are not invalid addresses; they are outside the narrower `__TEXT,__text` section. Therefore, previous claims that these destinations were unavailable should be refined: the next analysis must decode stub instructions and resolve their referenced chained-fixup slots before assigning imported symbols.

## Tooling changes
- Added `Tools/inspect_macho_stubs.py` in commit `994bbb22138b55728ba5eeba59201f7382e2ace8`. It reads the Mach-O __stubs section using its reserved2 stride and emits bounded instruction windows.
- Updated `Tools/run_ipa_one_shot_report.py` in commit `83744350710f0a9ad9c21f98bd705253d6e85c0a` to include stub inspection as an additional pass, fetching dependencies from the immutable commit above.
- Next report should include `stub_windows` and enable import-slot resolution for the stub instructions.

## Remaining build blockers
Concrete factory target and full ABI/ownership; queue operation semantics and thread affinity; Platform virtual-dispatch target; lifecycle hook safety; BeMod source integration and fail-closed version gate audit. No build, compile, test, CI, sign, package, install, patch, or device validation has been performed. Build freeze remains active.
