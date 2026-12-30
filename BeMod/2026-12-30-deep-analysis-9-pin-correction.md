# BeMod 2026-12-30: Deep Analysis 9 dependency pin correction

## What failed
The Deep Analysis 9 run still reported:
`stub_windows: error`, with:
`ValueError: invalid __objc_stubs reserved2/stride: stride=0, size=25888`.

The report's dependency source URL was commit `42503993e6abbb970e6001385b3035766251d7bb`. Fetching that exact revision showed that its `inspect_macho_stubs.py` still rejected every zero stride. The previous memo/claim that this commit contained the zero-stride fix was incorrect.

## Actual fix location and correction
The corrected inspector is present at commit `fdc5296d49ff15381f173e2d027841dd7801c920`. It checks the Mach-O section type:
- `S_SYMBOL_STUBS` (type 0x8): validates and uses nonzero `reserved2` stride.
- Other instruction sections such as this IPA's `__objc_stubs`: treats each requested address as a bounded instruction window, without dividing by zero or inventing a fixed entry boundary.

The one-shot runner was corrected to pin analyzer dependencies to the actual fixed commit `fdc5296d49ff15381f173e2d027841dd7801c920`.

Runner pin correction commit:
`cb6e90a529a2707a2d97810f787de37c74908aed`
Branch: `feature/bemod-settings-files-optimization-20261229`.

The exact inspector blob at the corrected pin is `9c623b7061f14a00a0cf9bf706f4178dfae0508d`. Its source was reviewed and contains the zero-stride address-window branch. The corrected runner source was fetched back and verified to reference the fixed commit.

## Validation status
- Static source inspection of the corrected inspector: passed.
- Static source inspection of the runner pin: passed.
- No build, test, CI, package, signing, installation, or device validation was run.
- Deep Analysis 9 itself remains failed because it was executed with the previous pin. A fresh read-only analysis run is required to confirm the fix end-to-end.

## Next command
Run the corrected runner from the exact immutable commit:

```sh
cd ~/Documents
curl -L 'https://raw.githubusercontent.com/370kanato/Bedrock-iOS-ModLauncher/cb6e90a529a2707a2d97810f787de37c74908aed/Tools/run_ipa_one_shot_report.py' -o run_ipa_one_shot_report.py
python3 run_ipa_one_shot_report.py "Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa" --output-dir BeMod_Deep_Analysis_10
```

Expected verification: `stub_windows` should no longer fail on zero stride. Review its resulting per-address windows before drawing any runtime or hook conclusions.
