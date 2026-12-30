# 2026-12-30 Deep Analysis 8: stale analyzer dependency pin fixed

## User run result
Deep Analysis 8 completed with seven successful runs and `stub_windows=error`. The exact error remained:
`ValueError: invalid __objc_stubs reserved2/stride: stride=0, size=25888`.

## Root cause (confirmed)
The one-shot runner at commit `42503993e6abbb970e6001385b3035766251d7bb` downloaded analyzer dependencies from a different pinned commit:
`338d6c943fe16d25ea93adc5bfb2f06a459a2759`.
That older `inspect_macho_stubs.py` still rejected every zero stride, including `__objc_stubs`. The report's inspector SHA-256 `2411f25ec53feced45845f7d132d1fd559cd9d8935d1ee408e00ad9dd842bf00` corroborated that the intended fix was not being executed.

## Fix committed
Updated `Tools/run_ipa_one_shot_report.py` so its immutable dependency base points to commit `42503993e6abbb970e6001385b3035766251d7bb`, which contains the corrected section-type-aware handling:
- enforce nonzero stride only for `S_SYMBOL_STUBS` (section type 0x8);
- inspect `__objc_stubs` with stride 0 as a bounded address window;
- preserve section bounds checks.

Commit: `fdc5296d49ff15381f173e2d027841dd7801c920` on `feature/bemod-settings-files-optimization-20261229`.

## Next step
User should download the updated one-shot runner from commit `fdc5296d49ff15381f173e2d027841dd7801c920` and rerun once. Verify README dependency SHA for `inspect_macho_stubs.py` is no longer `2411f25...` and inspect exact `stub_windows` output. Avoid repeated reruns if the updated dependency hash is correct; diagnose the new output directly.

## Build freeze
No build, test, CI, compile, signing, packaging, installation, or device validation. Continue static analysis and source audit only until identified blockers are resolved.
