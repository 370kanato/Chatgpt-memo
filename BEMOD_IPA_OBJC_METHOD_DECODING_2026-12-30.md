# BeMod project memo — Minecraft IPA Objective-C method decoding addendum (2026-12-30)

This addendum records user-provided results from the read-only inspection of the exact Minecraft Bedrock 1.26.71 IPA. It supplements `BEMOD_PROJECT_MEMORY.md`.

## User-run command/result
- Inspector source commit: `28676a419731ebd09aa8440e560fb5a491568b6f`.
- IPA: `Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa`.
- Output: `minecraft-evidence-objc-fixed.json`.
- Three sampled classes all returned `status=decoded`: `DocumentManager_iOS`, `GameControllerHandler_apple`, `minecraftpeViewController`.
- Error list: empty.

## Decoded sample selectors
- `DocumentManager_iOS`: `loadFromContents:ofType:error:`, `data`, `setData:`.
- `GameControllerHandler_apple`: `onConnectController:`, `onDisconnectController:`, `setupController:`, `processButton:withState:`, `processStick:x:y:`.
- `minecraftpeViewController`: `viewDidLoad`, `pickSkinImage:`, `imagePickerController:didFinishPickingMediaWithInfo:`, `imagePickerControllerDidCancel:`, `popoverControllerDidDismissPopover:`.

## Technical conclusion
The prior selector corruption was caused by interpreting relative targets inside `__DATA,__objc_selrefs` as direct strings. Commit `28676a4` adds section-aware selref detection and chained-pointer dereferencing. The user's output shows readable selectors and plausible type encodings for the sampled methods, with no parser errors.

This is static metadata decoding only. It does not prove method semantics, full ABI correctness, object lifetime, thread affinity, or safe callable gameplay APIs. These sampled classes are app/controller/input/document-facing; they do not establish a player/world/entity API. Keep all game hooks fail-closed.

## Next
Continue bounded class/method/ivar cross-reference analysis and distinguish app-owned classes from UIKit and third-party SDK metadata. Investigate official integration surfaces. Do not build/test/CI, compile Rust, generate/link XCFrameworks, package/sign/install IPA, or validate on device while the conditional build-freeze blockers remain unresolved.
