# BeMod Deep Analysis 5 — 2026-12-30

## Report integrity
- User supplied `BeMod_Deep_Analysis_5.zip`.
- ZIP contains README_REPORT.md, ipa_inspection.json, report.json.
- All eight top-level analysis runs completed successfully:
  - ipa_inspection
  - chained_slot
  - chained_stub_slots (all five nested slots succeeded)
  - direct_bl_xrefs
  - lifecycle_disassembly
  - ivar_offset_refs
  - deep_function_windows
  - stub_windows
- The grouped-status KeyError fix is confirmed by successful report completion.

## Five stub imports resolved
All five ADRP/LDR/BR stubs were decoded and their chained-fixup slots resolved:
- Slot `0x111996770`: `__Unwind_Resume`, `/usr/lib/libSystem.B.dylib`.
- Slot `0x1119963a8`: `std::__1::__shared_weak_count::__release_weak()`, `/usr/lib/libc++.1.dylib`.
- Slot `0x111996960`: `_dispatch_async`, `/usr/lib/libSystem.B.dylib`.
- Slot `0x111994610`: `_objc_alloc`, `/usr/lib/libobjc.A.dylib`.
- Slot `0x111994618`: `_objc_alloc_init`, `/usr/lib/libobjc.A.dylib`.
These establish import-slot bindings only, not caller identity or runtime call path.

## Factory/lifecycle evidence
- `0x10001e410–0x10001e628` is a complete function window in this report.
- It reads the `mCreateGame` field from the controller object using ivar offset storage at `0x11212db08` (metadata offset 2824), loads a callable-like object field at +16, and invokes it indirectly at `0x10001e468`.
- The code then handles a returned pointer through a temporary stack slot, stores it into the controller's game-related field (ivar offset 2796), and releases previous/reference-counted objects on adjacent paths. This is consistent with type-erased factory invocation and unique-owner-like game storage, but the exact callable implementation, C++ ABI details, and full ownership contract remain unproven.
- The same function performs cleanup / refcount work and invokes helpers at `0x107c21ed0`, `0x107c21f08`, `0x107c12b20`, `0x107c12b40`, `0x107c21f70`, `0x107c126d0`, and `0x107c12634`; these need target resolution before semantic naming.
- `0x10001e628` forms the address of `mMainQueue` (ivar offset 2764) and calls `0x100022418` with a second argument preserved from x2. The caller shape suggests an operation on the queue, but enqueue/dequeue semantics are not yet proven.

## Queue implementation evidence
- `0x10002082c` initializes a 616-byte `mMainQueue` object; it clears fields, initializes embedded storage, and calls `0x107c117c0` for allocation/setup with a computed size. The exact helper and concurrency algorithm remain unresolved.
- `0x100020754` is its destructor/teardown helper. It walks linked/chunked storage, invokes a vtable-derived destruction call, and repeatedly calls `0x107c117c4` as a deallocation helper. Additional cleanup paths traverse storage at offsets including +40, +48 and +1080; exact object layouts need further proof.
- `0x100022418` uses atomic exclusive operations and node/segment-like storage, plus allocation helper calls to `0x107c117c0`. It appears to implement a concurrent queue operation, but do not label it push/pop or assign thread-safety guarantees until its full control flow and helper functions are understood.
- The report did not include function windows for `0x107c117c0` or `0x107c21fbc`, so these are added to the next pass.

## Important section mapping
The four previously unresolved branch destinations `0x10fbc4960`, `0x10fbc4e40`, `0x10fbc70c0`, and `0x10fbc71c0` are inside `__TEXT,__objc_stubs` (not the ordinary `__TEXT,__stubs` section). The previous stub inspector correctly reported them as outside its single inspected section; this is a coverage limitation, not evidence that the addresses are invalid.

## Next analyzer updates
- `inspect_macho_stubs.py` now inspects both `__TEXT,__stubs` and `__TEXT,__objc_stubs`, using each section's `reserved2` stride.
- One-shot report now pins this updated inspector and adds `0x107c117c0` and `0x107c21fbc` to deep function windows.
- Bedrock-iOS-ModLauncher commits:
  - `338d6c943fe16d25ea93adc5bfb2f06a459a2759`: Objective-C stub-section inspection.
  - `42503993e6abbb970e6001385b3035766251d7bb`: next-pass orchestration updates.

## Build freeze
Static inspection only. No build, compile, tests, CI, IPA packaging/signing, installation, or device validation was performed. Do not proceed to build until the previously identified blockers are genuinely resolved and source checks are complete.
