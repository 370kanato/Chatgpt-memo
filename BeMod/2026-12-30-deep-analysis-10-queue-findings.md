# BeMod: Minecraft Bedrock iOS 1.26.71 Deep Analysis 10 findings

Date: 2026-12-30

## Result
The corrected one-shot runner completed all eight analysis groups successfully. This note records the additional instruction-window output supplied by the user for:
- `0x100020754`
- `0x10002082c`
- `0x100022418`

No build, test, CI, packaging, signing, installation, or on-device validation was performed.

## Queue structure and lifecycle
Metadata identifies `mMainQueue` as `MPMCQueue<std::function<void()>>`, object offset 184, size 616. The class constructor path calls `0x10002082c` from `.cxx_construct`; the destructor path calls `0x100020754` from `.cxx_destruct`.

### `0x10002082c` — initialization
- Function range: `0x10002082c–0x100020a2c`.
- Clears queue state and initializes embedded storage.
- Calls allocator/helper `0x107c117c0` at `0x100020964`, with a computed allocation size based on 1096-byte units.
- Initializes node/segment-like structures and counters.
- Some instructions are still emitted as raw words by the current decoder; their exact semantics must be decoded before claiming a complete layout or algorithm.

### `0x100020754` — destruction
- Function range: `0x100020754–0x10002082c`.
- Traverses a linked/chunked structure, invokes an indirect vtable-derived operation on an object, and calls `0x107c117c4` repeatedly for deallocation.
- Also follows structures through offsets including +40, +48, and +1080.
- This supports a destructor/cleanup interpretation, but exact node layout and callable-destruction contract remain unresolved.

### `0x100022418` — queue operation
- Function range: `0x100022418–0x1000227e4`.
- Contains exclusive atomic load/store sequences (`ldaxr`/`stlxr` and encoded exclusive operations), retries, allocation calls to `0x107c117c0`, and a call to `0x100022be4`.
- Operates on state at offsets including +48, +56, and +600, with dynamically allocated structures and linked node-like objects.
- Together with the explicit `MPMCQueue<std::function<void()>>` type, this is strong evidence of a concurrent multi-producer/multi-consumer queue implementation.
- Do not yet label this specific entry point as enqueue or dequeue, nor assert a particular lock-free guarantee, until all control-flow paths, encoded instructions, and helper contracts are resolved.

## Game factory and lifecycle findings retained
- `mCreateGame` is typed as `std::move_only_function<std::unique_ptr<IMinecraftGame>()>`.
- The factory path at `0x10001e410` invokes a callable member and stores the returned game pointer in the `_minecraftGame` field.
- `getMinecraftGame` exposes the stored pointer; ownership transfer is not established.
- `startApp` dispatches through a vtable-like entry on `_platform`; target and semantic contract remain unknown.
- `shutdownApp` clears platform/game storage, so any integration must respect shutdown invalidation and object lifetime.

## Engineering implications
1. The iOS app lifecycle and game-factory boundary are now concrete analysis targets for a future supported integration layer.
2. The main queue is a concurrency-sensitive subsystem. Do not hook or replace it without fully understanding node lifetime, memory ordering, callable destruction, and shutdown behavior.
3. Continue static analysis only for now. The project build freeze remains in force until all identified blockers are genuinely resolved and source checks are complete.

## Next static-analysis tasks
1. Decode raw instruction words in `0x100020754`, `0x10002082c`, and `0x100022418` using an independent disassembler/decoder and verify control-flow boundaries.
2. Inspect `0x100022be4`, allocator/deallocator helpers `0x107c117c0` and `0x107c117c4`, and helper `0x107c21fbc`.
3. Resolve the queue's node/segment layout and determine which operation `0x100022418` implements from call-site register/dataflow evidence.
4. Continue identifying the actual game initialization and render/tick lifecycle entry points before defining a stable MOD API or hook contract.

## Confidence
- High: declared C++ types and constructor/destructor call relationships, as recovered from metadata and call sites.
- High: the queue routine uses atomic synchronization and dynamic allocation.
- Medium: linked/chunked node organization inferred from instruction flow.
- Not established: exact enqueue/dequeue identity, lock-free progress guarantee, safe hook points, full game API coverage, or end-to-end MOD-loader feasibility.
