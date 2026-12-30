# BeMod Efficient Analysis Update — 2026-12-30

## New finding from uploaded one-shot report

The refreshed report is now attached and inspected. All four analyzer runs completed with status `ok`. The report records fresh dependency metadata (source URL, byte count, SHA-256) for all four tools:

- `disassemble_minecraft_lifecycle.py`: `e4b5e7fb52c456d1ebe3fa6c823d22a5a577a42f8ccbef3c580272a525cc23db` (10,655 bytes)
- `inspect_minecraft_ipa.py`: `1a1bd16a75fc3a49f47671bd1cf2b178a1aa5ff1a95257df973a97fbeb8bbeee` (36,310 bytes)
- `resolve_macho_chained_slot.py`: `a43e76f5ed3d4f5f0f7a31751aad003e855cad3ea59dd89207721c78d7f534b9` (12,952 bytes)
- `find_macho_arm64_bl_xrefs.py`: `38316e127c4e9ff1bb4cb6f62f06aee8e81878c78786f4667a613ac842e2e5a0` (4,715 bytes)

Pair load/store stack operands now render with `sp` (e.g. `ldp x29, x30, [sp, #64]`), not `xzr`. This resolves the earlier stale-decoder display discrepancy for this run. It does not validate every decoder instruction class; several instructions remain emitted as `.word`, and shifted-register LDR/STR formatting omits details.

## Corrected function-boundary interpretation

The lifecycle analyzer groups instructions from an Objective-C method start until the next higher Objective-C method implementation. That is only a listing range, not proof that all enclosed instructions belong to that method.

- `startApp` begins at `0x10001e374`; its visible control flow reaches `ret` at `0x10001e40c`.
- A distinct prologue begins at `0x10001e410` (`sub sp, sp, #80`, followed by saved-register stores). The subsequent indirect call at `0x10001e468` belongs to this separate function region, not to `startApp`.
- Therefore, previous references to `0x10001e468` as the `startApp` indirect call are withdrawn. The function identity and exact C++ callable semantics of the second region remain unresolved.
- The indirect call within the visible `startApp` body is at `0x10001e3fc`: it loads a field from `self` using an offset-table lookup, dereferences two pointers (second at offset 248), then executes `blr x8`. This establishes an indirect virtual-style call pattern, not the target method's identity or safe hook semantics.

## Chained fixup and direct-call limits

The chained slot at VA `0x111996960` is bound to `_dispatch_async` in `/usr/lib/libSystem.B.dylib`, import ordinal 1323. This proves only the slot's import binding. It does not prove a caller or execution path.

The direct BL scan for target VA `0x10fbc1418` found zero direct BL references in `__TEXT,__text`. It does not cover BLR/BR, tail branches, data pointers, veneers, or other sections. No dispatch callsite is established.

The known false GOT candidate at `0x105bb78b0` remains rejected: x8 is overwritten by the instruction at `0x105bb78b4` before the reported later LDR.

## Next focused static work

1. Treat `0x10001e374–0x10001e40c` as the `startApp` body for the next pass; separately identify the function beginning at `0x10001e410` before analyzing its indirect call at `0x10001e468`.
2. Add/verify explicit function-boundary evidence rather than using the next Objective-C method as a function end. Validate ARM64 decoder coverage for pair operations, register-31 SP semantics, and shifted-register addressing; preserve unknown encodings as raw words.
3. Trace the `startApp` call at `0x10001e3fc` with its actual object/offset provenance. Do not equate it with the unrelated chained slot at `0x111996960`.
4. Continue a register-liveness-aware search for actual code references to the chained slot; do not treat the import binding as a callsite.
5. Update the engineering status after the function-boundary and decoder work produces stronger evidence.

## Safety / validation gate

This was read-only static inspection of the uploaded IPA report. No build, compile, test, CI, signing, IPA packaging, install or device validation was performed. The prior build/test freeze remains in force. No safe Minecraft gameplay hook or API is established.


## Follow-up work after the refreshed report was attached

The attached report `BeMod_IPA_OneShot_Report(1).zip` was inspected directly. It confirms all four analyzer dependencies were refreshed with recorded SHA-256 values and all four runs returned `ok`. The IPA inspection also lists Mach-O load command `0x26` (`LC_FUNCTION_STARTS`, command size 16), which provides a stronger route to native function boundaries than the old next-Objective-C-method heuristic.

### Important boundary correction
- `startApp` at `0x10001e374` ends with `ret` at `0x10001e40c`.
- A new prologue starts at `0x10001e410`; the call at `0x10001e468` is in this separate function region, not in `startApp`.
- `startApp` itself contains an indirect call at `0x10001e3fc` after loading an object from `self` using an ivar-offset table and dereferencing a vtable-like pointer at byte offset 248. This does not identify the target method or establish a safe hook.

### Tooling changes committed
Updated `Tools/disassemble_minecraft_lifecycle.py` to parse `LC_FUNCTION_STARTS` ULEB128 deltas relative to the `__TEXT` VM address, use the next native function start as the disassembly boundary, and report exact method/function-start matches and containing/next function addresses. ULEB128 parsing now rejects overlong/truncated values and unaligned starts. Added MOVZ/MOVN/MOVK decoding.

- `03e658c0c761280c8149c960ee6829bbacd1b649`: function-start boundary support.
- `8fbc9ccbb14e5533f9c2922bc7b0258182a6bf80`: parser hardening and exact-start metadata.
- Updated `docs/ENGINEERING_STATUS.md` in commit `78b9e1088cdb0c07fe69274a33e3f60c8f8067e5`.

### What remains
The updated lifecycle analyzer has not yet been run against the IPA. The next evidence needed is one refreshed one-shot report using the current runner, which downloads the latest dependencies before execution. Then inspect whether `startApp` and the separate `0x10001e410` function each exactly match an `LC_FUNCTION_STARTS` entry and capture the correct function boundaries. Continue code/data reference tracing for the `_dispatch_async` slot with register liveness; import binding alone is not a callsite.

No build, compile, tests, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was performed. Build/test freeze remains active.


## Additional static tooling work: ivar names and getter function

A further gap was found: the IPA inspector extracted Objective-C class and method metadata but only recorded the class's `ivar_list` pointer; it did not decode ivar entries. The ARM64 code loads compiler-emitted ivar-offset globals, so names and concrete offset values are needed to tie those loads to declared fields without guessing.

Committed:
- `9c93dff55ff7f4d1841e631541d1941096458fed`: decode bounded Objective-C ivar records, including name, type encoding, offset-storage address, offset value, size and alignment.
- `5492d65d888e5828e9687e03d8cd561bea3132d2`: include `getMinecraftGame` in lifecycle disassembly targets.
- `a195c1b40dfeb068cad27cbb40c433dbbc5c7688`: expose a selector override in the one-shot runner and update its limitations to reflect `LC_FUNCTION_STARTS`.

The runner will refresh all analyzer dependencies before the next execution. The next report should provide:
1. Whether `startApp`, `shutdownApp`, `getMinecraftGame`, `.cxx_construct` and `.cxx_destruct` exactly match native function-start entries.
2. Their native function boundaries from `LC_FUNCTION_STARTS`.
3. The Objective-C ivar names and offsets needed to resolve the global ivar-offset loads in the lifecycle code.

These source changes have not been run against the IPA yet. No build/test/CI/compile/sign/package/install/device validation was performed. The build/test freeze remains active.


## Getter ABI evidence

The already uploaded IPA metadata records `getMinecraftGame` as Objective-C type encoding `^v16@0:8` at `0x10001d5dc`: it returns a `void *`. Its raw code window loads a pointer through an ivar-offset global and returns it directly; no retain/copy operation is visible in this short body. This does not establish ownership or lifetime, and the field name/offset mapping remains pending the new ivar metadata output. A symbol-name search in the exported-symbol list found no obvious `MinecraftGame`, `ClientInstance`, or `GameInstance` names, but that absence does not prove the internal types are absent.
