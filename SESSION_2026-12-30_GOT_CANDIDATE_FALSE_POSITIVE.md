# Session 2026-12-30 — GOT candidate rejected by register liveness

The user's first run of find_macho_arm64_got_slot_refs.py returned one syntactic ADRP/LDR candidate: ADRP at 0x105bb78b0 into x8, nominal LDR at 0x105bb78d0 using x8 and loading x19, with a direct BL at 0x105bb78ec.

Critical correction: instruction 0x105bb78b4 (0xf943f508) is an LDR that writes x8, overwriting the ADRP destination register immediately after the ADRP. The later LDR therefore does not use the original ADRP-derived page address. The first scanner result is a false positive, not evidence of a reference to GOT slot 0x111996960. The direct BL at 0x105bb78ec resolves to 0x103769898; it is not an indirect BLR through the GOT value. This window does not establish _dispatch_async invocation.

Updated Tools/find_macho_arm64_got_slot_refs.py to reject candidates when recognized intervening instructions overwrite the ADRP base. This is a bounded liveness filter, not full ARM64 symbolic execution. User should re-download and rerun the same command.

Commits: scanner 63ae5c8df2abd19efa458bf6061af95a9f6b8d80; a-Shell instructions 6ba0beed882e781fdbf9ac044ca38447490743ed; engineering status be3b33d9cc93a8f50d5bde7a91bd3bd2511d1433.

No build, compile, test, CI, Cargo, XCFramework, IPA packaging/signing, install, or device validation was performed. Build/test freeze remains active.
