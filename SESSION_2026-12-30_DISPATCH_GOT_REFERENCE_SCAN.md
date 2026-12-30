# Session 2026-12-30 — dispatch direct-call scan result

## User-run result

The user ran the direct ARM64 BL-immediate scanner against the exact Minecraft Bedrock iOS 1.26.71 IPA:

- Target stub VA: `0x10fbc1418`
- `__TEXT,__text`: VA `0x10000c000`, size `0xfbb1050`
- `match_count: 0`, no callsites.

This excludes only direct `BL` immediate references to the stub in that section. It does not exclude indirect calls, `BR/BLR` paths, register-copied function pointers, tail branches, or data references.

## Confirmed preceding fact

The exact GOT slot `0x111996960` was traversed in the chained-fixup page chain and bound to `_dispatch_async` in `/usr/lib/libSystem.B.dylib` (pointer format 2, 1325 chain pointers visited). The stub is a system dispatch trampoline, not a Minecraft gameplay API or safe MOD hook.

## New static-analysis tool added

Added `Tools/find_macho_arm64_got_slot_refs.py` to the active project branch. It searches for same-register `ADRP` + 64-bit unsigned-immediate `LDR` sequences that materialize the confirmed slot VA, and emits raw instruction windows.

User command:

```sh
curl -L 'https://raw.githubusercontent.com/370kanato/Bedrock-iOS-ModLauncher/feature/bemod-settings-files-optimization-20261229/Tools/find_macho_arm64_got_slot_refs.py' -o find_macho_arm64_got_slot_refs.py
python3 find_macho_arm64_got_slot_refs.py "Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa" --slot-va 0x111996960
```

Share the complete JSON. Matches must be disassembled and register dataflow checked. A slot reference alone does not prove invocation, queue semantics, or thread. This scanner is bounded and may miss copied registers, ADD-based formation, literal loads, and references outside `__TEXT,__text`.

## Project branch commits

Branch: `feature/bemod-settings-files-optimization-20261229`

- GOT slot scanner: `a124fc94603171a6fb1cbb8962bbdb7ecc610c5b`
- a-Shell procedure: `f01adf6d46abd23bd734803a8161cc19f779327f`
- engineering status: `c7b501df1a322bcdfb6c1f8c755efa11d025dfa1`

## Build/test freeze

No build, compile, test, CI, Cargo, XCFramework, IPA packaging/signing, installation, or device validation was performed. The build/test freeze remains active until all identified blockers are genuinely resolved and source checks complete.
