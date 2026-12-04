# Roof Sans — Build notes

These notes record how the build implements `docs/ROOF_SANS_DESIGN.md`: the input pinning, the glyph naming, the decisions made where the design or the plan was open or wrong, the tolerances the tests use, and the values the build solves or measures. The design stays the binding authority. Where these notes and `docs/ROOF_SANS_IMPLEMENTATION_PLAN.md` disagree, these notes describe the code as built.

Labels such as "R17" are the numbers of the rulings made during implementation. They are kept so a reviewer can trace a decision. Each entry here states the decision in full; the ruling log is not needed to read it.

All values are in font units (2048 per em) unless stated otherwise. "t" is the normalized Roof axis position: t = (wght − 400) / 600.

## 1. Inputs and pinning

`inputs.lock.json` pins ten files. Each entry has the upstream repository, the path, a `raw.githubusercontent.com` URL at the full 40-character commit, and the SHA-256. `shs_cn`, `shs_jp`, and `shs_license` came with the Simplified Chinese extension (section 12). The three `slices_*` files are Google Fonts slicing strategies; only the web build reads them (section 13).

| Name | File | Commit | SHA-256 | Bytes |
| --- | --- | --- | --- | --- |
| `wanted` | `WantedSansVariable.ttf` (1.003) | `02c9b822349c188ada95f9e2d90c2ed18f853235` | `9953a7cf…a967f5` | 4,669,352 |
| `pretendard` | `PretendardJPVariable.ttf` (1.309) | `7aeb0698819be2b4097dae8ec8fe6a795e5cf3ae` | `bc1d77db…535cbb` | 13,087,888 |
| `wanted_ofl` | Wanted Sans `OFL.txt` | `02c9b82…` | `db345ad0…0d4331` | 4,394 |
| `pretendard_license` | Pretendard `LICENSE` | `7aeb069…` | `82e9c8a4…f088d70a` | 4,816 |
| `shs_cn` | Source Han Sans `SourceHanSansCN-VF.ttf` (2.005, `Variable/TTF/Subset/`) | `a4f7cf94edfb9d7ffbdfc4841de276358bd7e0f2` | `25a01e41…f2ba0b` | 17,749,860 |
| `shs_jp` | Source Han Sans `SourceHanSansJP-VF.ttf` (2.005, same folder) | `a4f7cf9…` | `4acc3492…7f55bbc` | 9,564,672 |
| `shs_license` | Source Han Sans `LICENSE.txt` | `a4f7cf9…` | `fcac737e…c2bac5a2` | 4,463 |
| `slices_ja` | nam-files `slices/japanese_default.txt` | `2a68014b16056e965c18fd47de1f3fde9a5b0095` | `3032f27d…b8509d` | 893,039 |
| `slices_ko` | nam-files `slices/korean_default.txt` | `2a68014…` | `100b9a96…64807b` | 876,086 |
| `slices_zhs` | nam-files `slices/simplified-chinese_default.txt` | `2a68014…` | `cd022036…22c2c1` | 889,189 |

`roofsans-fetch` (`src/roofsans/inputs.py`) fills `inputs/` in lock order:

1. A file already in `inputs/` whose SHA-256 matches the lock is reused.
2. Otherwise, with `--from-refs DIR`, the file is copied from `DIR/<repo>/<path>` when it exists there.
3. Otherwise it is downloaded from the lock URL.

The data goes to a temporary file in `inputs/`, is checked, and is then moved into place. A mismatch removes the temporary file and raises `InputChecksumError`. Nothing is written under `refs/`. The build itself only reads `inputs/`. `ensure_files(names)` fetches only the named entries; `roofsans-web` uses it so the web build does not download the font inputs. The test fixture `inputs` calls the same function with `refs/` as the copy source, so tests copy from `refs/` when it exists and download otherwise.

Python dependencies are pinned with `==` in `pyproject.toml` and locked in `uv.lock`: Python 3.12 (3.12.13 in the current `.venv`), fontTools 4.60.2, skia-python 144.1, uharfbuzz 0.57.0, opentype-sanitizer 9.2.0, pytest 9.2.0, brotli 1.2.1, and the build backend uv_build 0.11.27. brotli was added for the specimen page: fontTools needs it to write WOFF2, which keeps the self-contained page near 5 MB instead of 16 MB with the TTF. The plan's selection counts were measured with Python 3.9's Unicode 13.0 data; Python 3.12's Unicode 15.0 data gives the same count for every rule.

The package version in `pyproject.toml` is `1.3.0`. The font's own version, 1.300, is `VERSION` in `finalize.py`: package `X.Y.0` is font version `X.Y00`. The package does not use the font's form because PEP 440 would normalize `1.000` to `1.0`. Roof Sans 1.0.0 was font version 1.000; 1.1.0 (1.100) added weights below 400, 1.2.0 removed them again (section 14), and 1.3.0 removed Wanted Sans's logo and added the upstream trademark notices (section 15). The package metadata declares `license = "MIT"` with `license-files = ["LICENSE"]`: that covers the build code; the font is OFL 1.1.

## 2. What the build produces

`roofsans-build` (`src/roofsans/build.py`) runs these steps:

1. Load both inputs and assign every code point either font maps to one rule (`selection.py`).
2. Collect the Pretendard glyphs to copy and name them (`rules/h6_copy.py`).
3. Plan the cmap.
4. Run the rule modules in a fixed order: `h6_copy`, `r3_fullwidth`, `h4_letters`, `h5_symbols`, `h2_compose`, `h3_construct`, `h3_enclosed`. A later rule may use a glyph an earlier rule contributed; for example, unit squares use H4's `Ω`.
5. Remove Wanted Sans's logo glyphs and its `liga` feature from the Wanted Sans binary (section 15), then insert the glyphs. If any planned code point has no glyph, the build stops with `no glyph for N planned code points (RULE: n, …)` (R11).
6. Write the cmap (formats 4, 12, and 14), the OpenType features, and the names, then save the font and the license text.

Counts on the pinned inputs:

| Rule | Code points | What it does |
| --- | --- | --- |
| `WANTED` | 12,028 | Wanted Sans glyph, unchanged |
| `H6_COPY` | 7,986 | Pretendard JP glyph copied unchanged (Han, kana, Japanese punctuation) |
| `R3_FULLWIDTH` | 62 | fullwidth digits and letters from Wanted Sans ASCII |
| `R3_SIGN` | 23 | fullwidth signs from Wanted Sans, at Pretendard's position |
| `H2_COMPOSE` | 228 | decomposable Latin letters, including Vietnamese |
| `H3_SEQUENCE` | 127 | 80 unit squares, 11 digraphs, 32 Roman numerals, `₨ № ℡ ℻` |
| `H3_FRACTION` | 7 | `℀ ℁ ℅ ℆ ⅓ ⅚ ⅟` |
| `H3_ENCLOSED` | 23 | `⑩`–`⑳`, `⓫`–`⓴`, `❿`, `➉` |
| `H3_SUPSUB` | 10 | `⁺⁻⁼⁽⁾ ₊₋₌₍₎` |
| `H4_LETTER` | 1,012 | harmonized Pretendard letters (669 lowercase zone, 343 capital zone) |
| `H5_SYMBOL` | 208 | aligned Pretendard symbols (OTHER 114, CURRENCY 30, ARROW 27, GEOMETRIC 20, MATH 17) |
| `EXCLUDED_PUA` | 382 | Pretendard's Private Use Area, left out |
| `EXCLUDED_LOGO` | 4 | Wanted Sans's logo, U+F0000–F0003, left out (section 15) |

The cmap has 21,714 code points and 524 variation sequences. The font has 22,919 glyphs: 12,659 from Wanted Sans, 8,537 Pretendard copies, 1,699 glyphs for the other rules (`➉` shares `⑩`'s glyph), and 24 helper glyphs.

The counts above are without the Simplified Chinese extension. With it, `C1_HANZI` adds 3,260 code points, so the cmap has 24,974 code points and the font 28,400 glyphs (section 12). Before 1.3.0, both counts were 4 higher: the logo code points and glyphs.

The build takes about 20 seconds with the extension (12–14 seconds without). The font committed before the extension (`roofsans-build --without-chinese` reproduces it) is 11,798,960 bytes with SHA-256 `6a01839de58c49b41cfa6bba64a6653ab8b66fcab74e7150ae55cd4173272325`. An earlier version of these notes gave `9927013a…8defe` (11,779,304 bytes), from a build before the last change to the committed font. With version 1.200 (section 14), `roofsans-build --without-chinese` gave that font with only the version changed: 11,798,960 bytes, SHA-256 `4b4791d6815c4d6ee59bef123325db039c90691f27d1289647b29511f8ad0606`. Since 1.3.0 (section 15), it gives that font without the logo and with the 1.3.0 names: 11,797,900 bytes, SHA-256 `93cd005f51f97c7d8f514ed8631e749a0f0e2331bf38cd4ab4d599d75cd0835f`, which `test_a16_baseline.py` pins. Two builds from the same inputs are byte-identical (`test_build_determinism.py`).

## 3. Glyph naming

- Wanted Sans glyphs keep their names.
- Pretendard copies keep Pretendard's names. A copy whose name Wanted Sans already uses gets the suffix `.pj`. There are 68 such copies: the 13 shared CJK punctuation glyphs (for example `uni300C.pj`), quotes such as `quoteright.pj` and `quotedblbase.pj`, and Hangul compatibility jamo such as `uni3131.pj` that Pretendard uses as components of its enclosed Hangul.
- Every glyph the build synthesizes or harmonizes is named `uniXXXX` (BMP) or `uXXXXX`, with the suffix `.roof` when that name is already taken. No name is taken in the current build, so no `.roof` glyph exists.
- Helper glyphs with no code point start with `roof.`: `roof.ring` and `roof.disc` (the enclosures), `roof.pair.10`–`roof.pair.20` (the figure pairs inside the ring), and `roof.knockpair.10`–`roof.knockpair.20` (the knocked-out figure pairs inside the disc).
- `➉` U+2789 maps to `⑩`'s glyph `uni2469`; there is no separate glyph (R14).

## 4. Axis and variation data

- The Roof axis is `wght` 400–1000, default 400. Constants are in `src/roofsans/axis.py`.
- Pretendard JP's 930 master sits at t = 530/600, stored as F2Dot14 `14473/16384` (0.88336, `PJ_PEAK`). Wanted Sans's 750 master sits at t = 0.58331298828125 (`W_MID`), the value stored in its `gvar` regions.
- **Copied Pretendard glyphs** keep their own `gvar` tuples. A tuple on the region (0, 1, 1) is replaced by two tuples with the same deltas: (0, `PJ_PEAK`, 1) and (`PJ_PEAK`, 1, 1). The glyph then reaches its 930 shape at `PJ_PEAK` and holds it to 1000. Tuples with a negative peak (Pretendard's range below 400) are dropped. Any other region raises an error, so an input change cannot pass silently.
- **Harmonized glyphs** are built as master outlines and turned into `gvar` tuples with `fontTools.varLib.models.VariationModel` (`tuples_from_masters`). H4 letters and H5 symbols use masters at t = 0, 0.5, 0.75, 1 (`H4_LOCS`, 400/700/850/1000). Composites use t = 0, 0.5, `W_MID`, 1 (`COMPOSITE_LOCS`). The enclosed numbers and sup/sub signs use t = 0, `W_MID`, 1.
- **Sampling past 930.** `PretendardSampler` evaluates Pretendard's tuples with extrapolation, so it can sample any weight from 45 to 1100.
- **Component transforms (R4).** 47 Pretendard composites use a 2×2 component transform: mirrors such as `parenright` (mirrored `parenleft`) and `uni3009` (mirrored `uni3008`), rotations such as `arrowdown` (`arrowup` turned 180°), and one scale (`Ю` uses `hyphen` at x-scale 0.70001220703125). The samplers decompose composites with the full transform and with the component offsets varied through `gvar`. A mirror reverses the contour direction, and the points are kept as the transform gives them. The emboldening code therefore takes orientation from the total signed area of the glyph, not from each contour.
- **Rounding.** Delta rounding (≤ 0.5) and the IUP optimization tolerance (0.5) can add up, so a master reconstructed from `tuples_from_masters` is within 1 unit of its outline, not within 0.5 (0.749 measured over `A a zero S g` at 25-unit steps). Tests on harmonized glyphs therefore allow at least 1 unit.
- **Composite offsets (R20).** `composite_glyph` used to round each master offset to an integer before computing deltas, so values at `W_MID` drifted by up to 1 unit, and a fullwidth glyph's two side gaps differed by up to 2. It now computes the deltas from unrounded offsets and advances and rounds them progressively. Every master reconstructs within 0.5.
- **Overlap flags.** Copies keep their flags. Every composite in both inputs sets `OVERLAP_COMPOUND` on its first component, so `composite_glyph` does the same for every composite it builds (R21). An outline decomposed from a composite carries `OVERLAP_SIMPLE` on its first point.

## 5. The corrected advance fact

The design's planning found that Wanted Sans's advances vary with weight. For example, `zero` is 1280 / 1373 / 1440 at 400 / 750 / 1000. A measurement that misses this sees a fixed advance.

The trap: in fontTools, `TTGlyphSet[name].width` returns the default `hmtx` advance until the glyph has been drawn, even when the glyph set was made for another location. All code measures variable advances from the phantom points instead (`Outline.advance()` in the samplers), or from a `fontTools.varLib.instancer` instance. This matters for rule 3 (each fullwidth glyph needs its own centering offset per weight), H3 sequences (cumulative advances), and the H5 advance ratio.

## 6. Decisions by rule

### Selection

- `JAN_SHARED` has 13 code points: U+3000, U+3008–3011, U+3014, U+3015 (R9). Earlier text said 11; that was a counting error. The ranges, the character list `　〈〉《》「」『』【】〔〕`, and both fonts agree on 13.
- Zone (lowercase or capital) for every H4 letter comes from the Unicode category: `Lu Lt Nl` are capitals, everything else uses the lowercase zone. This includes Greek and Cyrillic.
- 22 Greek and Cyrillic code points that are not letters (spacing accents, U+037E `;`, U+0387 `·`) fall under H4 with the lowercase zone, because H4 takes the Greek and Cyrillic blocks whole.
- Wanted Sans's logo code points U+F0000–F0003 are `EXCLUDED_LOGO` (section 15), checked before `WANTED`. Pretendard JP maps none of them.
- `〈 〉` U+2329/232A are outside the design's Han/Japanese blocks, so they are H5 symbols (category OTHER) and follow H5's weight rule, not the 930 plateau.

### H6 copies

- The copy set starts from the `H6_COPY` glyphs, the 13 `JAN_SHARED` glyphs, the 524 variation-sequence targets, and the outputs of Pretendard GSUB lookups 34 (`locl` KOR), 73–76 (`jp78 jp83 jp90 nlck`), and 77–85 (the `rlig` kana alternates). It then adds every component of a copied composite, recursively. That gives 8,537 glyphs. 12 of them are composites, and 5 of those carry a 2×2 transform.
- Copies are sampled through `PretendardSampler` when the build measures them, because only the sampler applies component transforms.
- Of the copies, 8,536 carry an overlap flag in Pretendard, and all 8,537 keep Pretendard's flags.

### Rule 3: fullwidth letters and signs

- `R3_FULLWIDTH`: one component, the Wanted Sans ASCII glyph, at x offset (1920 − Wanted advance(t)) / 2 at each `COMPOSITE_LOCS` location; advance 1920. Worst difference between the left and right gaps: 0 at 400 and 1000, 0.996 at 750.
- `R3_SIGN`: one component, the Wanted Sans glyph with the name of Pretendard's single component (five are `.case` glyphs such as `plus.case`). Its ink-box center x is placed on the ink-box center x of Pretendard's fullwidth glyph sampled at min(wght, 930). The Wanted component itself follows Wanted Sans to 1000. Worst ink-center error: 0.497 at 750.

### H3 sequences and fractions

- Unit squares (U+3380–33DD) take the code points of the components of Pretendard's composite, in order, and use the Roof cmap glyph for each one. None of the 80 squares uses a component transform (R5). `sequence_parts` raises an error if a future input adds one.
- Eleven squares, `㎕` among them, use U+00B5 MICRO SIGN, as Pretendard's composites do (R15). Wanted Sans has that glyph, so they use Wanted's `uni00B5`, not Greek `μ`. Only `㏀ ㏁` need an H4 glyph (`Ω`, `uni03A9`).
- Digraphs, Roman numerals, `₨ ℡ ℻` use the Unicode compatibility decomposition.
- `№` U+2116 has no useful decomposition, so the plan chose `N` + `ordmasculine` (`º`).
- Fractions are `<first>.numr` + `fraction` + `<last>.dnom`, the way Wanted Sans builds `½`; `⅟` has no denominator. `fraction_offsets` reproduces Wanted's own `onehalf`, `onequarter`, and `threequarters` exactly.
- Offsets are the cumulative Roof advances at each location; the advance is their sum.

### H3 enclosed numbers

Scope: the 23 code points Pretendard JP has and Wanted Sans lacks: `⑩`–`⑳`, `⓫`–`⓴`, `❿`, and `➉` (22 glyphs). Wanted Sans already has `①`–`⑨`, `⓪`, `❶`–`❾`, `⓿`, and the other enclosed forms in U+2460–24FF and U+2776–2793 that either font maps. No other enclosed number is in either font.

The final rule (R22 as amended, and R27 with both addenda):

- `roof.ring` is contours 0–1 of Wanted's `①` (`uni2460`), with `uni2460`'s own `gvar` deltas sliced to those points. The ring therefore equals `①`'s ring exactly at every weight. `roof.disc` is the largest contour of `❶` (`uni2776`).
- Figures come from Wanted's own enclosed digits, not from `.numr`: ring numbers from `⓪` and `①`–`⑨` (the contours other than the ring), disc numbers from `⓿` and `❶`–`❾` (the contours other than the disc). Wanted's `.numr` figures overlap themselves (the crossbar of `4` over its stem, the flag of `1` over its stem). Reversed inside a disc, each overlap winds back to ink and leaves black slivers in the white figures. Wanted draws its enclosed figures without overlaps, and the disc figures are already reversed.
- The two figures sit side by side with the `.numr` pair's ink gap, scaled by the figure-height ratio. Each figure keeps Wanted's vertical position.
- The pair is scaled about its ink center by s(t) = min(1, limit / reach). "Reach" is the distance from the pair's ink center to its farthest ink point. "Limit" is the inner radius of the ring (or the disc's radius) minus Wanted's tightest distance from a single figure in `①`–`⑨` (`❶`–`❾`) to that circle.
- There is no stroke restoration. Restoring the stroke weight with an outline offset made the ring numbers dark blobs at 1000 (`⑳` was unreadable). On the discs, the offset folded concave corners into ink inside the white figures (up to 7,404 units² in `⓴` at 1000).
- Each enclosed glyph is a composite: the ring or disc plus its pair helper, centered on the enclosure's ink, with the enclosure's advance (1878 / 1934 / 1974 at 400 / 750 / 1000).

Measured scale s at 400 / 750 / 1000: ring and disc numbers both range 0.64–0.83 at 400 and 0.63–0.80 at 1000. `⑪ ⓫` are the largest (0.833 at 400), and `⑳ ⓴` are the smallest (0.640 / 0.632 / 0.627 for `⑳`). Figure stems are s × the enclosed `1`'s stem (136 / 180.3 / 212), so the stem ratio equals s.

Earlier rules that were tried and replaced:

- Plain `.numr` pairs overran the ring's inner gap in 9 of 11 numbers at 1000, and `⑳` crossed the ring.
- A straight-gap target shrank the pairs to s = 0.32–0.57 and closed counters.

### H3 superscript and subscript signs

`⁺⁻⁼⁽⁾ ₊₋₌₍₎` are simple glyphs built from Wanted's `plus minus equal parenleft parenright` at t = 0, `W_MID`, 1:

1. Scale by k = 0.5 (height of `zero.dnom` / height of `zero` at 400).
2. Embolden in x and y by (k_s − k) × the sign's stroke, where k_s = figure stem of `one.dnom` / figure stem of `one`. The figure stem is the first horizontal run at 25% of the glyph height (R16). The plan's 75% height crossed the flag of Wanted's `1`, not its stem. k_s = 0.7907 / 0.6464 / 0.6029.
3. Shift y by −strength/2 (R23). FreeType's emboldening keeps bottom edges and raises tops by the full strength, which would lift each sign by 18–26 units at 400.
4. Shift y by +936 (superscript) or −208 (subscript), the offsets Wanted Sans uses for `²` and `₂`.
5. Set the advance to k × the source advance, with the ink centered.

Wanted's own `+` is thinner than its `1` at heavy weights (bar / stem 1.023 / 0.900 / 0.863). The rule keeps that ratio, so the test checks the sign-to-figure ratio within 2% (R18), not an absolute stroke width. Measured for `⁺`: 1.029 / 0.899 / 0.862 against Wanted's 1.023 / 0.900 / 0.863.

### H4 letters

Method per master (`src/roofsans/harmonize.py`):

1. Sample Pretendard at w′, the weight where its `l` stem equals Wanted's at the target weight.
2. Embolden in y only by δy, with x strength 0 (`embolden_xy`, a port of FreeType's `FT_Outline_EmboldenXY`). x and the advance are unchanged.
3. Map y piecewise-linearly so each zone lands on Wanted's value: descender, bottom overshoot, baseline, x-height, top overshoot, and ascender for the lowercase zone; bottom overshoot, baseline, cap height, and top overshoot for capitals. The Pretendard zones are measured after emboldening.
4. Keep Pretendard's advance sampled at w′.

Solved values (the solver runs at build time, and its results are cached per build context):

| Master wght | w′ | δy | F |
| --- | --- | --- | --- |
| 400 | 388.85 | 7.10 | 0.360 |
| 700 | 672.18 | 41.24 | 0.757 |
| 850 | 813.33 | 61.34 | 0.934 |
| 1000 | 954.22 | 80.26 | 0.993 |

How δy is chosen (R17): δy is the value in [0, 200] that minimizes F = max(|median r| / 0.03, max |r| / 0.10). r is the relative error (Roof − Wanted) / Wanted of each horizontal stroke that `test_a05_h4` checks, in two groups:

- reference group: Pretendard `o` top, `o` bottom, `e` top, `H` bar, `n` arch;
- letter group: Cyrillic `о` top and bottom, `е` top, `п` arch, `Н` bar, and Greek `ο ε π`.

The median term takes the worse of the two groups' medians. F ≤ 1 means every Acceptance 5 stroke check passes. The pair list is defined once in `harmonize.py` (`REFERENCE_STROKES`, `LETTER_STROKES`) and shared by the solver and the test. The solver searches a 0.25-unit grid, then refines within ±0.25 of the best point; ties go to the middle of the F ≤ 1 window.

Two simpler rules fail Acceptance 5:

- The plan's zero-median rule over the reference group gives δy 5.0 / 48.1 / 94.3 and fails `е` top at 1000 (+12.7%).
- The spike's values (13 / 37.5 / 78.5) came from a different set: its "`o` top" and "`e` top" columns measured the bottom strokes. That set fails the reference median at 400 (+3.6%) and the letter median at 700 (−3.2%).

At 1000 the window where F ≤ 1 is only about δy 80–80.5. Wanted's `e` top (304) is much thinner than its `o` (360), while Pretendard's `е` follows its `о`. Any change to the zone glyphs or the stroke measurement can break `test_a05_h4`.

Other H4 decisions (R19):

- **Masters at 400, 700, 850, and 1000.** With three masters, the letter-group median at 850 was −3.2%, 0.2 points outside ±3%.
- **Cyrillic `у`** is compared with Wanted's `y` (−432), not `g` (−460). Pretendard's `у` ends at the depth of its own `p y q`.
- **Cyrillic `н п` stems.** Pretendard draws them thinner than its `n` (375 and 371 against 400 at w′ 954), as optical compensation, and H4 keeps that. The test checks that the Roof `н`/Wanted `n` stem ratio equals Pretendard's own `н`/`n` ratio within ±3%. Raw differences against Wanted's `n` at 1000: `н` −6.2%, `п` −7.3%.

Letter group on the built font:

| wght | median | worst stroke |
| --- | --- | --- |
| 400 | −0.6% | `о` bottom −3.7% |
| 700 | −2.25% | `е` top +7.4% |
| 1000 | −3.0% | `е` top +9.9% |

At 700–1000, thickening by δy fills some sharp notches and narrows some apertures. Section 8 explains how the outline check treats this.

### H5 symbols

Each category maps through a reference glyph both fonts have (`src/roofsans/rules/h5_symbols.py`):

- ARROW → `→`: height ratio, its own advance ratio, center 725;
- MATH → `+`: width ratio, center 540;
- GEOMETRIC → `■` (`●` for the one circle, `◯`): height ratio, centered on Wanted's measured center;
- CURRENCY and OTHER: identity, sampled at H4's w′.

For ARROW and MATH, the sample weight is solved so that the scaled stroke equals Wanted's (three iterations from H4's w′). The vertical shift maps the Pretendard reference's measured center at the sample weight onto 725 or 540 (R29 addendum). Pretendard's `+` center rises from 566 to 588.7 across its weights, so a fixed center would put `+` at about 564 at 1000.

| Category | wght | scale | shift_y | advance ratio | sample wght | scaled stroke / Wanted |
| --- | --- | --- | --- | --- | --- | --- |
| ARROW | 400 | 0.9986 | 91.9 | 1.0956 | 381.90 | 152.0 / 152.0 |
| ARROW | 700 | 0.9361 | 132.2 | 1.0834 | 760.52 | 234.5 / 235.0 |
| ARROW | 850 | 0.9004 | 155.1 | 1.0764 | 975.34 | 275.2 / 276.5 |
| ARROW | 1000 | 0.8929 | 160.1 | 1.0725 | 1100 (clamped) | 301.5 / 318.0 |
| MATH | 400 | 1.1309 | −100.1 | 1.1309 | 348.93 | 164.0 / 164.0 |
| MATH | 700 | 1.0977 | −92.1 | 1.0977 | 626.59 | 250.1 / 250.0 |
| MATH | 850 | 1.0840 | −91.1 | 1.0840 | 772.89 | 293.0 / 293.0 |
| MATH | 1000 | 1.0701 | −90.0 | 1.0701 | 923.31 | 336.1 / 336.0 |
| GEOMETRIC (`■`) | 400 / 1000 | 1.0618 / 1.0784 | −43.8 / −54.7 | = scale | H4 w′ | — |
| GEOMETRIC (`●`) | 400 / 1000 | 1.0700 / 1.0898 | −48.7 / −64.0 | = scale | H4 w′ | — |

- **Clamp at 1100 (R28).** Pretendard's `→` head grows with weight, so the height-ratio scale falls as the sample weight rises. At 1000 no weight in 45–1100 reaches Wanted's 318 shaft; the best is 301.5 at 1100. The sample weight is clamped at 1100, and arrows at 1000 are 5.2% lighter than Wanted's `→`. `CLAMPED_STROKES = {(ARROW, 1.0)}` lists the clamp, and a unit test asserts it.
- **Off-axis symbols (R29).** Pretendard draws `↩ ↪` (the hook rises above the head), `≤ ≥` (center 589), `∞` (616), and `⋯` (723) off its own axis (`+` at 566). The per-category transform keeps that offset, scaled. Measured centers at 400 / 1000: `↩↪` 835.5 / 800.0, `≤≥` 566.0 / 566.0, `∞` 596.5 / 571.0, `⋯` 718.0 / 685.0.

### H2 letters (Vietnamese and other decomposable Latin)

Each of the 228 letters is a composite of the Wanted base plus marks, in NFD order (`src/roofsans/rules/h2_compose.py`). Marks are Wanted's when it has them (19 marks), otherwise H4 marks: `uni0309` hook above (24 uses), `uni0311` inverted breve (12), and `uni031B` horn (24).

- **Offsets.** At each `COMPOSITE_LOCS` location: base anchor − mark anchor + Δ(t). Anchors come from Wanted's GPOS mark-to-base lookup 7 (lookup 9 for the ogonek `uni0328`). Δ(t) is the variation of the mark offset in an existing Wanted composite with the same base and mark class; for example, `ê`'s circumflex moves with weight. Every Wanted composite group with the same base and class has the same Δ, so the choice of source composite does not matter.
- **Pretendard anchors (R25).** Pretendard's anchors sit at a different height (lowercase top 1268, capital 1630) from Wanted's (1032, 1448). Every Pretendard anchor y is re-expressed through a reference letter both fonts anchor: y = Wanted reference anchor y + map(Pretendard anchor y) − map(Pretendard reference anchor y). The reference is `o` top for marks and lowercase bases and `O` top for capital bases; "map" is the H4 zone map at 400; x is unchanged. Results: `uni0309` (top, −596, 1005), `uni0311` (top, −620, 903).
- **Mark classes (R31).** An H4 mark is used only when Pretendard's class for it (top or bottom, from where Pretendard attaches it on `o`) agrees with the class its Unicode combining class gives. This drops `uni0305` and `uni0343`, which Pretendard anchors as bottom marks.
- **`ae`.** Wanted's lookup 7 has no anchor for `ae`, which `ǣ ǽ` need. Its top anchor is derived: x is the ink center (942), and y is `o`'s anchor height (1032).
- **Bases Wanted Sans lacks (R10).** `Ǯ ǯ ẛ` decompose to `Ʒ ʒ ſ`, which Wanted Sans does not have. They use the H4 glyphs. Their anchors come from Pretendard's base anchors through the rule above: `ʒ` top (612, 1032), `Ʒ` top (664, 1448).
- **`ẛ` (R31 amendment).** `ſ` has no Pretendard anchor. The dot (Wanted's `uni0307`) keeps Pretendard's own gap above the long s. At each H4 master, the dot's ink bottom = the Roof `ſ` ink top + Pretendard's dot gap at w′. Its ink center x = Pretendard's dot center x at w′. Placing the dot on the harmonized Pretendard dot instead made it touch the `ſ` at 1000, because harmonization lowers the dot by about δy. Clearance (dot bottom − `ſ` top) at 400 / 550 / 700 / 850 / 1000: 113 / 95.5 / 78 / 60.7 / 43.
- **Two marks on the same side (design decision 13, R25).** The plan left the stacking method open. The upper mark's ink bottom sits G(t) above the lower mark's ink top, where G(t) is the clearance between `e`'s top and the circumflex's ink bottom in Wanted's `ê` (G = 166 at 400). The upper mark's ink center x equals the lower mark's ink center x, so the stack is centered. A mark above plus a mark below follows Wanted's `ệ`. Example: `ầ` = `a` + circumflex at (634, 0) + grave at (739, 470).
- **Horn derivation.** The plan expected to find `uni031B` as a translated contour inside Pretendard's `ơ ư Ơ Ư`. None of them contains one: Pretendard draws each letter's horn separately. The build measures the horn's offset (rx = horn xMin − base xMax, ry = horn yMin, at Pretendard 400) on the one contour each horn letter has beyond its base. That gives o (−214, 816), u (−52, 808), O (−260, 1152), U (−92, 1108). At each t the horn's ink xMin = Wanted base xMax(t) + rx and its ink yMin = the zone-mapped ry. The horn itself is Pretendard's combining horn `uni031B`, harmonized per H4. The horn's mark anchor is its own ink (xMin, yMin) at 400. Tone marks on horn letters attach to the base's top anchor.
- **Horn-letter advance (R30 as amended).** With the base advance, the horn ran into the next letter (`ư` by 96 / 150 / 199 at 400 / 700 / 1000). The 24 horn letters take advance(t) = max(Wanted base advance(t), Roof horn ink xMax(t) + Pretendard's horn right side bearing at w′(t)). That bearing = Pretendard letter advance − Pretendard letter ink xMax. Widening over the base at t = 0 / 0.5 / `W_MID` / 1: `ơ` +0 / +32 / +42 / +94, `ư` +40 / +110 / +121 / +176, `Ơ` +0 / +4 / +14 / +61, `Ư` +129 / +175 / +182 / +216. Every other H2 letter keeps its base's advance.

### Mark anchors (final wave A)

The design first assumed that Wanted Sans's GPOS anchors are static. They are not: Wanted's letter base anchors (lookups 4 and 6–9) are AnchorFormat3 with variation devices on the (0, 1, 1) region, and Pretendard's mark and base anchors are AnchorFormat3 on (−1, −1, 0) and (0, 1, 1). Wanted's mark anchors are static (AnchorFormat1). With static anchors, the hook above on `ả ẻ ỏ ủ …` sat +70 units right of the base center at 400 and −69 left of it at 1000, and Wanted marks on bases without a Wanted composite drifted by up to 128 units (`ẋ ẍ`) at 1000 (final review I1).

- **H2 offsets (R35).** At each `COMPOSITE_LOCS` location, a mark's offset is base anchor(t) − mark anchor(t). Wanted anchors take their device deltas at t. Pretendard anchors take theirs at w′(t), extrapolated past 930 the way `PretendardSampler` extrapolates outlines. R25's y conversion uses each H4 master's zone map and is interpolated over `H4_LOCS`. No correction comes from Wanted composites any more; a unit test checks that the 252 Wanted composites the rule can reproduce match within 2 units (worst: `ę` 1.67 at `W_MID`).
- **Results.** Every I1 letter now matches Wanted's own GPOS placement at 400, 700, and 1000 (difference 0). The hook letters sit +68/+65/+59 from the base center at 400/700/1000, as in Pretendard. Seven H4-mark letters (`ả ȃ ȓ Ȓ Ȇ Ẻ ử`) differ from Pretendard's precomposed letters by up to 17.5 units, because R25 keeps Wanted's base anchors on Wanted letters and those sit differently relative to the ink.
- **Marks on H4 bases (R36).** The `mark` feature gets four lookups after Wanted's: H4 marks on Wanted letters (top, bottom), the horn, and one two-class lookup with 40 marks (Wanted's marks plus the 12 served H4 marks) on all 846 H4 letters. Before this, `а́` put the acute 678 units right of the letter's center; now Russian stress marks, Greek, and IPA marks attach. Pretendard has anchors for 501 top and 374 bottom positions; the other 344 top and 471 bottom anchors are derived from the ink (ink-center x; the `o`/`O` reference anchor y, moved out so taller or deeper letters keep `o`'s clearance). Only Pretendard's two-class top/bottom lookups supply base anchors.
- All new anchors vary with weight through new GDEF ItemVariationStore rows at `COMPOSITE_LOCS`. `buildMarkBasePosSubtable` replaces the deprecated `buildMarkBasePos`.
- **Not attached (known limitations):** the ogonek on H4 letters (Wanted's ogonek lookup anchors at the right edge, which does not fit the H4 bottom anchor), and marks on decomposed `ae`/`AE` (Wanted has no `ae` anchor). HarfBuzz composes the common sequences to precomposed glyphs, so only already-decomposed text is affected.
- **Tests.** `test_decomposed_marks` compares every H2 letter's mark offset at 400/700/1000 with Wanted's own GPOS (Wanted marks) or Pretendard's precomposed letter (H4 marks). Review Focus 5 covers the hook letters and the I1 letters. A new acceptance test, `test_a09_side_bearings.py`, compares the ink side bearings of every rebuilt glyph with its Pretendard source at 400 and 1000 and flags anything more than 40 units worse, with an allow-list (see section 11).

### OpenType features

Wanted's GSUB and GPOS lookups keep their order and contents, without the four lookups section 15 removes with the logo: GSUB 6–8 (`liga`) and GPOS 0 (the logo divider's kerning). Wanted's GSUB lookups 9–81 are therefore 6–78 in Roof Sans, and its GPOS lookups 1–14 are 0–13 (`src/roofsans/features/`). The numbers below are Roof Sans 1.3.0's. The Pretendard data is appended:

- **GSUB lookups 79–95:** 79 `locl` KOR (Pretendard 34, 537 hanja), 80 `fwid` (71), 81 `pwid` (72), 82–85 `jp78 jp83 jp90 nlck` (73–76), 86–94 the kana weight alternates (77–85), and 95 `locl` JAN (13 code points). New features: `fwid jp78 jp83 jp90 locl(KOR) locl(JAN) nlck pwid ss20`. `ss20` carries the same 537 Korean forms that Pretendard calls `ss05`, because Wanted Sans uses `ss05` for a Latin alternate.
- **Feature order (R38).** The OpenType spec requires the FeatureList to be sorted by tag, and OTS warned about the appended features. After the features are added, `sort_features` sorts the GSUB FeatureList by tag and remaps every feature index in the language systems and in FeatureVariations. Records with the same tag keep their order, so Wanted's `locl` records (6 since 1.3.0, which merged identical ones; 11 before) come before `locl` KOR and `locl` JAN. Wanted's feature indices therefore change (for example, `rlig` moves from 39 in the base without the logo to 49), but each language system turns on the same features, so shaping is unchanged (`test_wanted_behavior_unchanged`). GPOS needs no sort: its two records (`kern mark`; four before 1.3.0) are already in order, and the build adds lookups to them but no features.
- **`ss20` UI name (R39).** `ss20` has stylistic-set `FeatureParams` like Wanted's `ss01`–`ss16`. Its name is Pretendard's own `ss05` name, "Korean localization", written on Windows only, like Wanted's feature names. It takes the next free name ID, 308.
- Carried entries: KOR 537, `fwid` 103 of 154, `pwid` 103 of 154, `jp78` 586, `jp83` 386, `jp90` 160, `nlck` 214 of 215, kana 42, JAN 13. Entries are re-mapped by code point through the Roof cmap, so an entry drops when either end has no code point or no Roof glyph. In `fwid` and `pwid`, 51 entries each drop this way; their targets are Pretendard's unencoded `.full` glyphs. `nlck` drops `uni5349.001`, which is not copied.
- **Scripts and languages.** `hani` and `kana` are added; their default LangSys is the `DFLT` default list plus `ss20 jp78 jp83 jp90 nlck fwid pwid`. Those seven features are also added to the default LangSys of `DFLT`, `latn`, and `hang`, but not to Wanted's Latin language systems (AZE, TRK, …). `KOR` is added under `hani`.
- **`locl` JAN under `DFLT` and `latn` as well as `hani` and `kana` (design decision 12).** Script itemization gives brackets next to Latin text or digits the Latin or Common script. In `ID「abc」` a `hani`/`kana`-only lookup would leave narrow Korean brackets inside Japanese UI. `test_jan_brackets_after_latin` pins this. There is no `hang`/JAN language system.
- **`〈〉` under JAN (R13).** Pretendard JP's own glyphs for U+3008/3009 are 698 units wide; its only alternates (`.hang`) are also 698. The design's intent is Pretendard JP's Japanese forms, so `locl` JAN maps all 13 shared code points to their `.pj` copies, and the two angle brackets stay 698 wide. The other 11 are 1920.
- **Kana weight alternates (`rlig` FeatureVariations).** Pretendard's thresholds are converted from Pretendard's normalized axis to the Roof axis (wght = 400 + 530·s, or 400 + 355·s below 0), clamped to [0, 1], and rounded to F2Dot14. The result is merged with Wanted's own record (`rlig` → lookups 32 and 71 at t ≥ 0.41668701171875; Wanted Sans's 35 and 74) into one record per distinct threshold, in descending order. Pretendard's three negative thresholds all clamp to 0, so only the first is kept.

  | t ≥ | lookups |
  | --- | --- |
  | 0.61163330078125 | 32, 71, 86–94 |
  | 0.6099853515625 | 32, 71, 86–93 |
  | 0.41668701171875 | 32, 71, 86–92 |
  | 0.38836669921875 | 86–92 |
  | 0.38665771484375 | 86–91 |
  | 0.1666259765625 | 86–90 |
  | 0.16497802734375 | 86–89 |
  | 0.0 | 86–88 |

- **GPOS lookups 14–17.** 14 is a kern lookup with the 9 Pretendard pairs whose two glyphs are both copied (all between `.pj` quotes and `〈〉`, none weight-dependent). 15–17 are mark-to-base lookups for H4 marks: top (`uni0309 uni0311 uni0340 uni0341 uni0342 uni0344 uni20F0`) and bottom (`uni0319 uni031E uni032A uni0332 uni0347`) on the 530 bases of Wanted Sans's lookup 7 (6 in Roof Sans), and horn (`uni031B`) on `o u O U`. They are appended to Wanted's existing `kern` and `mark` features, so they apply in every language system. Since 1.3.0, GPOS `latn` has no language systems of Wanted's own: after identical records were merged, AZE, TRK, and the others listed the same features as the `latn` default, so the subsetter dropped them and those languages use the default.
- **13 of 164 H4 combining marks have mark-to-base positioning.** The other 151 have no usable Pretendard anchor or no top/bottom class. The build prints them to stderr. Precomposed H2 glyphs cover normal text.
- **Variable anchors.** Wanted's anchors vary with weight through device tables. The new base anchors take masters at `COMPOSITE_LOCS`, so decomposed input lands where the precomposed H2 glyph puts the mark (for example, `ơ`'s horn base anchor moves +164 in x at 1000). 46 rows are appended to Wanted's GDEF variation store, with three new regions. `test_decomposed_marks` compares decomposed shaping with the precomposed glyph within ±2 units, not with the base anchor x, because Pretendard's hook ink center sits 68 units right of its anchor by design (R26).
- **GDEF.** Class 3 (mark) for the 164 H4 combining marks; class 1 (base) for every other new glyph.
- **Script order.** OTS requires sorted script tags, so the ScriptList is DFLT, hang, hani, kana, latn. Nothing refers to scripts by index.

### Names, metrics, and licensing

- Name IDs below 256 are exactly 0–7, 13, 14, and 25 (R33). ID 10 (description) and every localized record are dropped. Wanted's platform layout is kept: 0–7, 13, and 14 on Mac (1, 0, 0) and Windows (3, 1, 0x409); 25 and IDs 256 and up on Windows only. Before 1.3.0, ID 7 was dropped too.
- Name ID 7 (since 1.3.0) lists every trademark notice of the inputs' name ID 7, one sentence each, joined with spaces, in input order without repeats: Wanted Sans Variable and the Wanted logo (Wanted Lab), Source (Adobe), Pretendard (Kil Hyung-jin), and Inter (rsms). Pretendard's semicolon-separated notices are split into sentences and get a final period.
- Records 256 and up (the axis, instance, and feature names) replace `WantedSansVariable` with `RoofSans` and `Wanted Sans` with `Roof Sans`. Instance PostScript names are `RoofSans-<Style>`.
- Name ID 0 lists, per source in license order, the input font's own name ID 0 when its license header does not state the same years and holder, then the header's `Copyright` lines without the Reserved Font Name clauses and their commas, all joined with spaces; LiveAnywhere's line `Copyright 2026 LiveAnywhere Inc. (https://github.com/live-anywhere/roof-sans)` (`ROOF_COPYRIGHT`) comes last. Two font notices are added this way: Wanted Sans's "Copyright © 2024 Wanted Lab, Inc." and, since 1.3.0, Pretendard JP's "Copyright © 2023 Kil Hyung-jin" (its `LICENSE` says 2021). Source Han Sans CN's name ID 0 matches its license header. `finalize.states` compares the years and holder, ignoring "Copyright", "©", "(c)", line breaks, and the Reserved Font Name clause.
- `OFL.txt` has, per source, the font notice name ID 0 adds (above) followed by the source's license header verbatim: Wanted's `OFL.txt`, then Pretendard's `LICENSE` (every copyright line, every Reserved Font Name line, and Adobe's sentence "Source is a trademark of Adobe…"), then LiveAnywhere's copyright line, then each trademark notice of name ID 7 that those headers do not already state (all but Adobe's), one per line, then Wanted's OFL 1.1 text. The file is written as UTF-8 with `\n` line ends.
- The plan kept Pretendard's Inter line ("Copyright (c) 2016 The Inter Project Authors") in both places: Pretendard's Latin, Greek, and Cyrillic come from Inter, and H4 copies those drawings.
- `head.fontRevision` 1.300 (1.000 until section 14, 1.200 until section 15); `created` and `modified` are fixed at 2026-10-31T00:00:00Z so the build is deterministic. `OS/2.achVendID` is `ROOF`. Unicode ranges are recalculated (bits 7, 9, 24, 30, 39, 40, 49, 50, 55, 59, 61, 64, 67, 68, and 116 are added); code page bit 17 (Japanese) is added. `OS/2.xAvgCharWidth` is recalculated from every nonzero advance (R39): 1770, where Wanted's value is 1714.
- Metrics are Wanted's, unchanged: `hhea` 1950 / −494 / 0, `OS/2` typo 1752 / −296 / 0 with `USE_TYPO_METRICS` off, win 1950 / 494, x-height 1032, cap height 1448.
- The build writes `OFL.txt` next to the font. A default-path build also copies it to the repository root.

## 7. Tolerances used by the tests

| Check | Tolerance | Why |
| --- | --- | --- |
| Wanted Sans glyphs (`test_a01`) | exact, at 400 / 750 / 1000, plus equal variable `glyf` and `gvar` entries | the design forbids any change to them |
| Pretendard copies and variation-sequence targets (`test_a02`, `test_a04`) | 0 at 400 and 930; 1 unit at 700 | exact at Pretendard's masters; 700 is between masters, where instance rounding differs by up to 1 |
| Copies at 1000 | equal to 930 | the plateau |
| Fullwidth outlines (`test_a03`) | 0.001 per point | unrounded instances carry float noise of about 1e-5 |
| Fullwidth side gaps; fullwidth sign ink center (`test_a03`) | 1 unit | each offset is rounded to the nearest unit (≤ 0.5 per side, measured 0.996 for the two gaps together) |
| H4 zone heights (`test_a05_h4`) | ±2 units | design Acceptance 5 |
| H4 `l` stem; stroke median; each stroke | ±3%; ±3%; ±10% | design Acceptance 5 |
| H4 `н п` stem ratio | ±3% of Pretendard's own ratio | R19 |
| H5 axes (`test_a05_h5`) | 725 ±5, 540 ±5; off-axis offsets ±5 | design Acceptance 5 |
| H5 scaled stroke (unit) | 1% | three solver iterations; ARROW at 850 lands 0.47% low |
| Enclosed ring (`test_a05_h3_enclosed`) | exact | the ring is `①`'s own deltas |
| Enclosed pair reach | ≤ limit + 2 units | the limit is measured on rounded instances |
| Ink inside disc figures | ≤ 1 unit², rasterized at 4 px per unit | catches the knockout slivers of R27 |
| Sup/sub sign-to-figure ratio (unit) | 2% | R18 |
| Mark positions: decomposed vs. precomposed (`test_a07`) | ±2 units | R26 |
| Mark alignment between masters (Review Focus 5) | 1 unit | composite offsets reconstruct within 0.5 |
| `tuples_from_masters` round trip (unit) | 1 unit (0.5 for the brief's `A` case) | delta rounding plus IUP tolerance |
| Composite offsets (unit) | 0.5 | R20 |
| Sampler vs. fontTools instancer (unit) | 1 unit | rounding of the instancer output |
| H4 δy solve (unit) | F ≤ 1 at each master | R17 |
| Outline sanity (`test_a06`) | see section 8 | |
| Flutter line metrics (`verify/flutter_specimen`) | 0.01 logical px | design Acceptance 10 |

## 8. Outline sanity (Acceptance 6)

`check_outline` (`src/roofsans/sanity.py`) compares a glyph with a reference outline:

- the contour count must match;
- each contour keeps the sign of its area;
- an inner contour (a counter) must keep an area above 1 unit²;
- a new self-intersection is reported.

Messages for an inner contour contain the word `collapsed` (for example `contour 1 collapsed: orientation reversed` or `contour 1 collapsed: self-intersects`); outer contours use messages without it (R7). An emboldened counter can fold over itself and keep its area sign (Pretendard `o` with a y strength of 900), so a new self-intersection on an inner contour also counts as collapsed.

For harmonized glyphs (`H4_LETTER`, `H5_SYMBOL`, `H3_SUPSUB`), `test_a06_outline_sanity.py` runs at 400, 550, 700, 750, 850, 930, and 1000. Thickening by δy makes the edge below a sharp notch rise past the edge above it at 700–1000, and makes a thickened stroke touch a neighboring stroke of the same contour. These crossings are same-sign overlaps: the filled shape equals the union of the strokes, with no hole and no twist. The rule (R24 and its clarification, in `tests/acceptance/sectors.py`):

- A new crossing fails when the crossing contour's own winding forms a twist (an opposite pair of sectors at 0, as in (0, −1, 0, 1)), or when the total winding around it has opposite signs (ink in a hole, or a hole in ink).
- A same-sign overlap passes, and the source's overlap flag stays set.
- One twist passes and is listed separately: a counter whose reversed area is above 0 and at most 1 unit² (`FOLD_ALLOWANCE`) while the counter keeps a positive area.
- "New" is judged against the source sampled at the weight the build used (w′ for H4, the sample weight for H5, Wanted at the same weight for sup/sub), and also against the source at 400. A crossing the source already has (for example Pretendard `ɕ` U+0255 at 900–954) is excused. Source crossings are matched one to one by flattened edge indices (within 32 edges, one flattened quadratic segment), because H4 moves a source crossing by 5–60 units. Matching falls back to location within 4 units when the point counts differ.

Results on the built font:

| wght | source crossings matched | new same-sign overlaps (glyphs) | counter folds allowed | failures |
| --- | --- | --- | --- | --- |
| 400 | 358 | 0 (0) | 0 | 0 |
| 550 | 358 | 85 (52) | 0 | 0 |
| 700 | 361 | 108 (59) | 0 | 0 |
| 750 | 361 | 110 (60) | 0 | 0 |
| 850 | 363 | 124 (65) | 0 | 0 |
| 930 | 362 | 133 (67) | 0 | 0 |
| 1000 | 357 | 165 (90) | 1: `д` U+0434, reversed area 0.22 unit² | 0 |

Every new same-sign overlap is in an H4 letter (Greek, Cyrillic, IPA and Latin Extended, combining marks; for example `ѕ ʤ Ω ᷔ ɕ`). No H5 symbol or sup/sub sign has one. The enclosed numbers and their helpers have no crossing.

## 9. Verification

- `uv run pytest` runs every unit and acceptance test. On 2026-10-31: 194 passed in 3 minutes 44 seconds, most of it spent instancing the 22,923-glyph font.
- `test_a08_ots_roundtrip.py` runs `ots-sanitize` (exit code 0) and checks that fontTools round-trips the binary and the XML.
- The fresh-copy check replaces the plan's `git clone`, because the repository had no commits yet (R8). The non-ignored working tree is copied into an empty directory (`git ls-files --others --cached --exclude-standard -z | rsync --from0 --files-from=- …`). Then `uv sync`, `uv run roofsans-fetch` (network download), and `uv run roofsans-build` run there. On 2026-10-31 the copy downloaded the four inputs in 2 seconds and built the font in 14 seconds. Its SHA-256 (`9927013a…8defe`) equaled that of `fonts/RoofSansVariable.ttf` in the repository, and `uv run pytest` in the copy passed (194 tests).
- **Language support** (stated on the specimen page, `site/`). Hyperglot 0.8.2 (`--validity preliminary`, base characters, living and constructed languages, primary orthographies) finds 483 Latin-script, 77 Cyrillic-script, and 2 Greek-script languages, plus Korean. Hyperglot has no data for Japanese, so CJK coverage is measured against national character sets decoded with Python's codecs: Hangul syllables 11,172 of 11,172; KS X 1001 hanja 4,888 of 4,888; JIS X 0208 level 1 and 2 kanji 2,965 and 3,390, all present; before the Simplified Chinese extension, GB 2312 level 1 hanzi 2,420 of 3,755 (64%) and Big5 frequent hanzi 4,611 of 5,401 (85%), so Chinese was listed as not supported. With it, GB 2312 levels 1 and 2 are 3,755 of 3,755 and 3,008 of 3,008, Big5 frequent hanzi 5,034 of 5,401, and the page lists Simplified Chinese (GB 2312) as supported; Traditional Chinese is not. The missing kana `ゕ ゖ`, JIS logic and set symbols, box drawing, and parenthesized numbers such as `⑴` are absent from both inputs too; no non-PUA input code point is missing from Roof Sans. `site/build_site.py` re-measures these numbers on every page build.
- The visual review (Acceptance 9) uses the specimen sheet from `verify/specimen.py` and `verify/specimen_lines.json`. Besides the design's seven lines, it has two lines for the decisions above (R32): stacked capitals, horn letters, Greek and Cyrillic accents (line 8); notch and aperture glyphs, two-digit enclosed numbers, off-axis symbols, fractions, and unit squares (line 9).
- The Flutter check (Acceptance 10) is the app in `verify/flutter_specimen/` (Flutter 3.44.9 through FVM). It draws w300–w900 through `fontWeight` and through the `wght` axis, and it compares line metrics with PretendardJP.
- **Acceptance 10 on an Android emulator is outstanding.** The AVD `Medium_Phone_API_36.1` does not boot: its system image folder lacks `system.img` and `vendor.img` ("No initial system image"), and the disk is 99% full (8 GB free). Reinstalling the image is the owner's call.
- **Flutter web proxy (CanvasKit).** As substitute evidence, the specimen app ran on Flutter web (Flutter 3.44.9, font `9927013a…8defe`). CanvasKit uses the same FreeType-based Skia and SkParagraph as Android, but this is not the Android check. Results:
  - The `fontWeight` lines match the `wght` lines at w300–w900, so the weights are real (w300 renders as 400).
  - No glyph is hollow, including the lines where SkParagraph applies fake bold (bold-text setting on, the wght 500 line).
  - Line heights equal PretendardJP's at 12, 16, and 24 px. The ascent differs by 1 font unit (Roof `hhea` 1950; the static PretendardJP's typo ascender 1949 with `USE_TYPO_METRICS`), which is 0.012 px at 24 px.
  - `locl` JAN applies through `TextStyle(locale:)` (the `ja` line is 71 px wider) but not through `Text.locale` or `Localizations` on Flutter web (that line is unchanged). On native Android, Flutter's `ParagraphBuilder` passes the paragraph locale down to text styles; that path is unverified without an emulator. README recommends `TextStyle(locale:)`.

## 10. Known warnings

- The build prints "features: 151 H4 marks have no anchor and no mark-to-base: …" to stderr (see section 6, OpenType features).

## 11. Open for review

These need the owner's visual judgment in the specimen sheet or on a device. All tests pass for each of them.

- **Simplified Chinese assumes the app's Chinese strings are Simplified.** Traditional strings would use different code points, many of them still missing. Chinese forms need `TextStyle(locale: Locale('zh', 'CN'))` (or plain `zh`) in the app; untagged Chinese text shows every hanzi in Roof Sans but with Japanese forms for 2,212 of them (section 12).
- **The font grew to 16.2 MB** with the Chinese extension (from 11.8 MB). Splitting the Chinese part into its own file later is possible from the same rules (`--without-chinese` is the first half); see the Chinese design's "Splitting later".
- **Acceptance 10 on Android is not done.** Only the Flutter web proxy ran (section 9). The Android emulator check, including whether the app locale reaches `locl` JAN there, waits for the owner to reinstall the AVD system image.
- **`⅟` U+215F overhangs the next glyph (R37).** Its advance is 734 / 908 at 400 / 1000 while its ink reaches 1160 / 1354 (right side bearing −426 / −446). This is kept on purpose: the slash ends where `½` puts its `.dnom`, so `⅟` followed by a denominator sets like `½`. Pretendard JP's own `⅟` overhangs too (−322 at 400, −362 at 930). Judge `⅟x` in specimen line 7. If the overlap is too much, cap it at Pretendard's ratio rather than removing it.
- **`ǫ ǭ` ogonek overhangs the next glyph.** The right side bearing is −44 / −288 at 400 / 1000, against Pretendard's +88 / +58. The placement equals Wanted's own GPOS for `o` + U+0328 (lookup 9), so it follows the rule, but Wanted's `ą ę ų` right-align the ogonek with the letter instead. A fix would align the ogonek's ink right edge with the base's, as in `ą`.

- **Two marks on one side, and tall stacked capitals.** Wanted Sans has no precedent for two marks above one letter. Some stacked capitals rise above the `hhea` ascender 1950: `Ắ` reaches 2382 (Pretendard 1992), and `Ǖ` reaches 2188 (Pretendard 2172). Wanted Sans has no `.case` marks for capitals except the ogonek.
- **Scaled-only figures in `⑩`–`⑳` and `⓫`–`⓴`.** The figure pairs are scaled to 0.63–0.83 with no stroke restoration, so their strokes are lighter than `①`'s and `❶`'s by the same factor.
- **Narrowed apertures and filled notches at 1000.** H4's δy thickening narrows apertures in `ѕ ʂ ʤ` and fills sharp notches in `В З Ω` (and `δ`). The outlines are same-sign overlaps (section 8).
- **`〈〉` stay 698 wide under `ja`.** The other 11 shared CJK code points become 1920 wide. The alternative is to map them to a fullwidth form; Pretendard JP has none.
- **`⋯` sits at cap-height middle,** as Pretendard draws it, not on the math axis.
- **Arrows are 5.2% light at 1000** (the 1100 clamp in H5).
- **`ẛ` dot x.** The dot uses Pretendard's absolute dot x, but Pretendard draws `ẛ`'s body 73 units right of its `ſ`, so relative to the body the Roof dot sits 52–71 units further right than in Pretendard's `ẛ`. A fix would measure the dot x relative to the body.
- **Seven H4-mark letters follow Wanted's base anchors** (`ả ȃ ȓ Ȓ Ȇ Ẻ ử`) and differ from Pretendard's precomposed letters by up to 17.5 units (section 6, Mark anchors).
- **Side-bearing allow-list (`test_a09_side_bearings.py`).** Besides `⅟` and the ogonek letters: `Ȅ ȅ ȍ Ȉ ȉ ȑ Ḭ ḭ Ḯ ḯ` overhang more than Pretendard's because Wanted's double grave, tilde below, and diaeresis-acute are wider than `I i r` (they match Wanted's own GPOS placement); fullwidth `Ｗ` and `％` overhang their 1920 cell at 1000 (`Ｗ` −144, `％` −85) because Wanted's `W` and `%` are centered without scaling (rule 3).
- **Capital ogonek without `.case`.** `Ǫ Ǭ` use `uni0328`, the glyph the cmap gives U+0328, not Wanted's `uni0328.case`.

Also noted during the build:

- The horn on `ơ ư Ơ Ư` is Pretendard's combining horn, harmonized per H4. It grows from 452 to 716 units tall between 400 and 1000, as Pretendard's `uni031B` does.
- At 1000, H4's lowercase zone map has a slope of 1.115 above the x-height and 0.885 below it, so horizontal strokes of marks and in the ascender band come out about 26% heavier relative to the letter body.
- Decomposed `i` or `j` followed by an H4 top mark (for example `i` + U+0311) keeps the dot. Wanted's `ccmp` lookup 31 swaps in `dotlessi` only before Wanted's own 14 top marks. Fixing it would change a Wanted lookup. HarfBuzz composes these sequences to the precomposed H2 glyph anyway, because the font maps it.
- 22 Greek and Cyrillic non-letters (spacing accents, `;`, `·`) are harmonized with the lowercase zone map, and `〈 〉` U+2329/232A follow H5 (section 6, Selection).

## 12. Simplified Chinese (rules C1–C3)

The design is `docs/ROOF_SANS_SIMPLIFIED_CHINESE_DESIGN.md`; the plan is `docs/ROOF_SANS_SIMPLIFIED_CHINESE_PLAN.md`. Built on 2026-11-01.

### Code

- `src/roofsans/chinese.py` decodes GB 2312 (levels 1 and 2) with Python's `gb2312` codec; `site/build_site.py` uses the same decoder.
- `selection.py` assigns `C1_HANZI` to the GB 2312 hanzi neither Wanted Sans nor Pretendard JP maps. `Rule.C2_FORM` and `Rule.C3_PUNCT` label the unencoded alternates; no code point gets them.
- `sampling.ShsSampler` reads Source Han Sans with its `avar` (weights 250–900, no extrapolation). The CN and JP subsets have identical `fvar` and `avar`, so a weight calibrated on JP means the same on CN.
- `rules/c_hanzi.py` calibrates and builds C1 and C2; `rules/c_punct.py` builds C3. `build.py` runs them after `h3_enclosed`.
- `features/gsub.py` appends lookups for ZHS (section "OpenType" below).
- `roofsans-build --without-chinese` skips C1–C3, the ZHS lookups, the Source Han Sans license lines, and code page 936. It reproduces the pre-extension font byte for byte (`6a01839d…272325`). The acceptance fixture `baseline_path` builds it (or reads `$ROOF_BASELINE`) as the "before" font for A11 and A14, and `test_a16_baseline.py` pins its SHA-256. Update that value only when a change to the non-Chinese rules is intended, and record it here.

### Counts

| Item | Count |
| --- | --- |
| GB 2312 hanzi | 6,763 (level 1: 3,755; level 2: 3,008) |
| Present before the extension | 3,503 (Pretendard JP's Japanese forms) |
| C1, added | 3,260 (level 1: 1,335; level 2: 1,925) |
| C2, `.zhs` alternates | 2,212: 2,210 whose CN outline differs from JP, plus `唾 毁` (not in the JP subset) |
| Calibration set (CN and JP outlines identical) | 1,291 |
| C3, `.zhs` punctuation | 9 (`！：；？‘’“”·`) |
| Non-GB 2312 code points switched through shared glyphs | 199 (U+2Exx 6, U+2Fxx 81, U+F9xx 79, U+FAxx 33) |

The font had 24,978 code points and 28,404 glyphs (22,923 + 3,260 + 2,212 + 9); since 1.3.0 it has 24,974 and 28,400, without the logo (section 15). Both format 4 cmap subtables compile to 51,206 bytes (5,045 segments), 14,329 bytes under the 65,535-byte limit; a test asserts the limit. GSUB has 100 lookups (103 before 1.3.0).

### Calibration

One set of values for every glyph, solved at build time and cached on the context:

| Value | Result | How |
| --- | --- | --- |
| scale | 1.92 | fixed: Source Han Sans's 1000-unit advance becomes 1920 |
| `w400` | 381.5 | Source Han Sans weight in [350, 420] where the median ink-area ratio (Pretendard 400 / scaled Source Han Sans) is 1; bisected, rounded to 0.25 |
| `w930` | 900 | the same at Pretendard 930 in [850, 900]; the answer is the upper bound, because Pretendard's 930 kanji are about 0.6% heavier than Source Han Sans's maximum |
| dx400, dy400 | −0.020, +21.649 | median of Pretendard ink-box edge − 1.92 × Source Han Sans edge |
| dx930, dy930 | −0.160, +21.440 | the same at 930 |

- Ink boxes in the C rules are true curve bounds (a helper in `c_hanzi.py`), not `Outline.bounds()`, which includes off-curve points. With control boxes, `戊 戍` missed by 15.6 units at 930.
- The calibration raises an error if `w400` lands on either search bound or `w930` on its lower bound.
- New glyphs have two masters (400 and 930) and the copied Han regions `(0, PJ_PEAK, 1)` and `(PJ_PEAK, 1, 1)`: linear to 930, held to 1000.

Acceptance 13 on the 1,291 calibration hanzi, built from the JP subset with these values (edge = worst ink-box edge error per glyph, in units):

| wght | edge median / p99 / max | within the 99% limit | ink-area ratio median (min–max) | over the 99% limit |
| --- | --- | --- | --- | --- |
| 400 | 1.42 / 2.91 / 19.06 | 1,283 of 1,291 within 3 | 1.0002 (0.989–1.018) | `忤 忱 摹 漫 熙 相 荻 蔓` (`熙` 19.1, `摹` 9.3, `蔓` 7.7, `荻` 5.5, the rest ≤ 3.13) |
| 700 | 1.78 / 3.60 / 6.19 | 1,290 within 5 | 1.0042 (0.994–1.025) | `熙` 6.19 |
| 930 | 2.56 / 4.96 / 6.72 | 1,280 within 5 | 1.0056 (0.992–1.028) | `卩 叱 史 尾 想 椅 洗 熙 狂 玩 相` (≤ 6.72) |

The outliers at 400 come from small shape differences between Pretendard's Source Han Sans and version 2.005. At 700 the check uses the linear interpolation of the two transformed masters, which is what the font contains. Sampling Source Han Sans directly at an interpolated weight gives an ink-area median of 0.978, because its own interpolation is not linear; that is why the masters are interpolated linearly, like Pretendard's.

### Punctuation (C3)

- `！：；？` use the same Wanted Sans component as Roof's default fullwidth glyph (R3_SIGN). `‘’“”·` use Wanted Sans's `quoteleft quoteright quotedblleft quotedblright periodcentered`. Advance 1920; only x moves.
- Target ink center x = 1.92 × Source Han Sans CN's ink center at the calibrated weight + dx, linear between the 400 and 930 targets. Source centers at `w400`, in 1000 units: `！` 250, `：` 250, `；` 243.4, `？` 247.0, `‘` 879.3, `’` 120.7, `“` 793.9, `”` 206.1, `·` 500.

### OpenType

- GSUB lookups 96 (`zhs_hanzi`, 2,212 entries), 97 (`zhs_punct`, 17: the 13 JAN mappings and `！：；？`), and a chained-context quotes lookup with a referenced single substitution. Language system `ZHS ` under `hani` (all three) and under `latn` and `DFLT` (punctuation and quotes).
- The quotes lookup skips `’` and `·` between two "alnum" glyphs: every glyph the Roof cmap maps from a code point below U+3000 with Unicode category L* or Nd. `It’s`, `McDonald’s`, `l·l`, and `2’30` keep Wanted Sans's glyphs; `他说“OK”。`, `“abc”`, `列奥纳多·达·芬奇` switch.
- The quotes lookup applies in every ZHS script, not only `hani`: with `hani` only, `他说“OK”。` gave a 1920-wide `“` (Han run) and a 796-wide `”` (Latin run).
- HarfBuzz (uharfbuzz 0.57.0) selects ZHS for `zh`, `zh-CN`, `zh-Hans`, `zh-SG`, `zh-Hans-CN`, `zh-Hans-HK`, `cmn`, and `wuu`; not for `zh-TW`, `zh-HK`, `zh-Hant`, `zh-MO`, or `yue`.
- With `ss20` on under `zh-CN`, a hanzi in both sets (258, for example `乳`) takes the Korean form, because lookup 79 runs before 96. A test pins it.
- Every `.zhs` glyph and every C1 glyph is GDEF class 1.

### Licensing and OS/2

- `OFL.txt` adds Source Han Sans's `LICENSE.txt` header verbatim after Pretendard's. Name ID 0 adds `Copyright 2014-2025 Adobe (http://www.adobe.com/)`; Pretendard's `2014-2021 Adobe` line stays.
- OS/2 code page bit 18 (936) is set. Unicode ranges do not change. `xAvgCharWidth` goes from 1770 to 1799.

### Output and verification

- Output: 16,230,096 bytes, SHA-256 `da7a7fe8197d2b5209cac0a9b6a313e42a975762f2015ab26b5be3dc7e75b87d`, about 20 seconds to build. The pre-extension font was 11,798,960 bytes; the estimate was 15.9 MB.
- The specimen page is 7.7 MB (WOFF2 inside).
- Tests: `uv run pytest` passed 302 tests in 5 minutes 5 seconds on 2026-11-01. It built `build/test/` (`da7a7fe8…`, equal to the default-path build) and `build/test-baseline/` (`6a01839d…`).
- These hashes are Roof Sans 1.000's. Version 1.200 changed only `head` and `name` (section 14; SHA-256 `13c1e443…eb8c9af`). Version 1.300 is in section 15.
- Reviews: a Codex builder check of the design; a Claude review of the implementation (no blocker; its findings are fixed or recorded above).
- Visual review (Acceptance 17): the specimen sheets at 400, 700, and 1000 show no jump in size, position, or weight between C1 hanzi and present hanzi under `zh-CN`.
- Flutter web (Acceptance 18, Flutter 3.44.9, CanvasKit): `TextStyle(locale: Locale('zh', 'CN'))` applies the C2 forms and the Chinese punctuation; untagged Chinese text draws every hanzi from Roof Sans with the Japanese forms; line metrics still match PretendardJP. Android is still outstanding (section 11).

## 13. Web distribution

`roofsans-web` (`src/roofsans/web.py`) writes `dist/web/`: the whole font as WOFF2, a dynamic subset of 245 WOFF2 files, and a CSS file for each. The design, the split, the measured download sizes, and the known cross-file limits are in `docs/ROOF_SANS_WEB_DISTRIBUTION.md`. Facts the tests rely on:

- The split reads only the built font, the `OFL.txt` that `roofsans-build` writes next to it, and the three `slices_*` inputs. It does not change the font. Since 1.3.0, `dist/web/OFL.txt` is a copy of that license file, and both CSS headers point to it; the build stops if the file is missing.
- The output is deterministic: two runs give byte-identical files. `test_committed_dist_matches_a_fresh_build` compares a fresh build of the committed font with the committed `dist/web/`, so a font change without a new `roofsans-web` run fails the tests.
- Each subset file's cmap is its `unicode-range` plus the bidi mirror of any bracket in it (fontTools' default `bidi_closure`), so a mirrored bracket in right-to-left text comes from the same file.
- Each subset file also holds the variation sequences (format 14 cmap) of its base characters. Requesting only the bases dropped all 524 sequences; `subset_request` adds the selectors.

## 14. Weights below 400: added in 1.1.0, removed in 1.2.0

Roof Sans 1.1.0 (font version 1.100, tag `v1.1.0`) extended the axis to 100–1000. Each Wanted Sans glyph continued its own 400 → 550 movement below 400, Pretendard copies kept their light tuples, and Thin, ExtraLight, and Light became named instances. That design (rules L1–L5, Acceptance 21–29) is `docs/ROOF_SANS_LIGHT_WEIGHTS_DESIGN.md` at that tag.

On 2026-11-01 the owner decided to remove them in 1.2.0. In use, only 400 and above is needed, and the light weights made every file about a third larger:

| File | 1.0.0 | 1.1.0 | 1.2.0 |
| --- | --- | --- | --- |
| `fonts/RoofSansVariable.ttf` | 16,230,096 | 21,013,072 | 16,230,096 |
| `dist/web/woff2/RoofSansVariable.woff2` | 5,740,256 | 8,154,880 | 5,740,140 |
| `dist/web/woff2-dynamic-subset/` (245 files) | 7,798,008 | 10,745,224 | 7,799,040 |

How it was removed:

- The code and test changes of the light weights (commit `cac7059`) and their documentation (`d2ab2bd`) were reversed. `src/`, `tests/`, and `verify/` are again those of 1.0.0, except the version in `finalize.py` and its tests, the hash in `test_a16_baseline.py`, and `test_site.py` from the later site restyle. `roofsans-build --without-light` no longer exists.
- The specimen page restyle and the GitHub Pages workflow, which came after the light weights, stay. Their light-weight content was removed by hand. The page facts still check the axis range and the named-weight count, now 400–1000 and 7.
- The version is 1.200, not 1.000 again, so that a 1.2.0 file is newer than a 1.1.0 file wherever versions are compared. Under strict semantic versioning, removing weights is a breaking change; the owner chose 1.2.0. 1.1.0 had been out for only a few hours.

Result, compared table by table with fontTools against the committed Roof Sans 1.000 (`da7a7fe8…e75b87d`):

- Every table except `head` and `name` is byte-identical.
- `head` differs only in `fontRevision` (1.200) and `checkSumAdjustment`.
- `name` differs only in IDs 3 (`1.200;ROOF;RoofSans-Regular`) and 5 (`Version 1.200`), on both platforms.
- The font is 16,230,096 bytes, SHA-256 `13c1e443cd08c6d88bf9d6e4ee64f04230d1df09473cea265873e5aaeeb8c9af`.
- `--without-chinese` gives the committed pre-Chinese font (`6a01839d…272325`) with the same three differences: SHA-256 `4b4791d6…8ad0606` (section 2).
- In `dist/web/`, only the version comment in the two CSS files changes. Each WOFF2 file differs from 1.0.0's by −172 to +240 bytes, because WOFF2 compression varies with the changed bytes. The download sizes in `docs/ROOF_SANS_WEB_DISTRIBUTION.md` are re-measured on 1.2.0.
- Tests: `uv run pytest` passed 349 tests in 5 minutes 39 seconds on 2026-11-01. `build/test/` equals the default-path build (`13c1e443…`), and `build/test-baseline/` is `4b4791d6…`.
- In Chrome, the specimen page's weights tab, sliders, and named-weight list show 400–1000 and seven weights.

To bring the light weights back, start from tag `v1.1.0` or the `feature/light-weights` branch, and re-measure every value in this section.

## 15. Licensing changes in 1.3.0

On 2026-11-02 a license review found that LiveAnywhere's use of Roof Sans fits the SIL OFL 1.1 of all three inputs, with two gaps. The owner decided on 1.3.0 with these changes:

1. **Remove Wanted Sans's logo.** Wanted Sans maps its logo to U+F0000–F0003: the logo lockup, the symbol, the wordmark "wanted", and a divider. Its `liga`, on by default, turned the text `wanted_logo` into U+F0000 and " × ", " X ", or " | " after the logo into the divider. Wanted Sans's name ID 7 says "Wanted Logo is a trademark of Wanted Lab, Inc.", and the OFL grants no trademark rights (OFL FAQ 3.7). A LiveAnywhere font has no use for another company's logo, and user text could draw it.
2. **Keep the upstream trademark notices.** OFL FAQ 3.7 asks derivative fonts to keep them. Roof Sans 1.0.0–1.2.0 dropped name ID 7, so only Adobe's sentence, which the license headers repeat, was left.
3. **Add LiveAnywhere's copyright line** for its changes, in name ID 0 and `OFL.txt`. No Reserved Font Name is added; OFL FAQ 5.10 allows adding one in a later version. The independent review of these changes also found that Pretendard JP's own notice, "Copyright © 2023 Kil Hyung-jin" in its name ID 0, was missing (its `LICENSE` says 2021); 1.3.0 keeps every input font's own notice the way it already kept Wanted Sans's (section 6).
4. **Ship `OFL.txt` with the web files**, so the release's web zip carries the license text and not only the link in the font's name table (OFL FAQ 1.10).
5. **State the Octicons license** on the specimen page in full.
6. **License the build code under MIT** (`LICENSE`). The fonts stay under the OFL.

### Removing the logo

- `selection.WANTED_LOGO` lists U+F0000–F0003 and `Rule.EXCLUDED_LOGO` claims them before `WANTED`; `planned_cmap` leaves them out.
- `assemble.drop_wanted_logo` runs the fontTools subsetter on the Wanted Sans binary before any glyph is inserted. Its options keep every table, name record, glyph name, and feature except `liga`; the glyph set is every glyph but the four logo glyphs (`uF0000` is a composite of `uF0001` and `uF0002`; no other glyph uses them). The function fails if a logo glyph survives.
- Compared table by table with the input, the subset made these glyph and layout changes, plus the counts and maxima derived from them (`maxp.numGlyphs` 12,663 → 12,659, `maxPoints` 163 → 141, `maxCompositePoints` 229 → 116, `maxCompositeContours` 11 → 8):
  - `glyf`, `gvar`, `hmtx`, `post`, and `cmap` lose the four glyphs and code points. The order of the other glyphs is unchanged.
  - GSUB loses `liga` and its lookups 6–8 (lookup 6 is reached only from 8). The subsetter also merges feature records with the same tag and lookups: `ccmp` 2 → 1 and `locl` 11 → 6, so 69 records become 62. Every language system and the `rlig` FeatureVariations record list the same features and lookups as before.
  - GPOS loses lookup 0, whose only first glyph was the divider (one pair class, −90), and the logo glyphs' pairs in lookups 2 and 3. `kern` and `mark` records merge 4 → 2; Wanted's 10 `latn` language systems then equal the `latn` default and are removed, so those languages fall back to the default with the same features.
  - GDEF loses the two logo glyph classes, and its VarStore's `NumShorts` is recomputed (1 → 0) with every row unchanged.
  - `head.xMax`, `hhea.xMaxExtent`, and `hhea.advanceWidthMax` drop, because the logo lockup (advance 9436) was the widest glyph: Roof Sans has `xMax` 5381 and `advanceWidthMax` 5817 instead of 9346 and 9436. `OS/2` (`usMaxContext` 14, `xAvgCharWidth` 1799, ranges) is unchanged.
- Shaping check, run while building 1.3.0: HarfBuzz shaped every Wanted Sans code point but the logo (12,027, in runs of 150) and some sample words with the input and with the base without the logo, at `wght` 400, 700, and 1000, under 12 languages (none, `ko`, and the 10 Latin language systems) with default features, and with each of Wanted's 59 other feature tags on alone (no language and `tr`). All 35,880 results were identical. `wanted_logo` shapes like the input with `liga` off.
- Tests: Acceptance 1 skips the logo code points; `test_no_wanted_logo` (A4) and `test_no_logo_ligature` (A7) pin the removal.

### Notices

- Name ID 0, name ID 7, and `OFL.txt` are described in section 6, "Names, metrics, and licensing".
- Every web subset file carries the name table, which grows 1,146 bytes before compression. The 245 subset files grow 59,620 bytes in total, about 243 bytes each.
- `dist/web/OFL.txt` is a byte copy of the `OFL.txt` next to the font (section 13).
- The specimen page footer states LiveAnywhere's copyright, the upstream trademarks, and that the font is OFL 1.1 and the build code and page MIT. The Octicons MIT license (`Copyright (c) 2026 GitHub Inc.`) is in an HTML comment before the icon symbols, and the footer names it. The `liga` row of the features tab is gone: the page now counts 66 features, 7 of them on by default.
- `LICENSE` is the MIT license, `Copyright (c) 2026 LiveAnywhere Inc.`, for the build code, tests, specimen page, and documentation. `OFL.txt`, `fonts/OFL.txt`, and `dist/web/OFL.txt` cover the fonts.

### Results

| File | 1.2.0 | 1.3.0 |
| --- | --- | --- |
| `fonts/RoofSansVariable.ttf` | 16,230,096 | 16,228,900 |
| `dist/web/woff2/RoofSansVariable.woff2` | 5,740,140 | 5,739,928 |
| `dist/web/woff2-dynamic-subset/` (245 files) | 7,799,040 | 7,858,660 |

- The font is SHA-256 `4543b9dc2c157aed7a4bea8542d93e1a729b0168da3f93079a0b554fdd06d7fc`: 24,974 code points, 28,400 glyphs, 66 feature tags.
- `--without-chinese` gives 11,797,900 bytes, SHA-256 `93cd005f51f97c7d8f514ed8631e749a0f0e2331bf38cd4ab4d599d75cd0835f` (section 2).
- Tests: `ROOF_FONT=fonts/RoofSansVariable.ttf ROOF_BASELINE=<the --without-chinese build> uv run pytest` passed 360 tests in 5 minutes 44 seconds on 2026-11-02, including the determinism check and the comparison of `dist/web/` with a fresh web build.
- Review: a fresh Codex worker (gpt-6.1-sol, high) reviewed the changes and rebuilt the font and web files independently, byte for byte. It found the missing Pretendard notice (fixed above) and two stale passages in the docs (fixed).

## 16. Roof Rounded (2026-12-02, revised 2026-12-03)

The owner asked for a rounded sibling of Roof Sans. The first builds took Allo's Latin and rounded everything else the way Allo rounds its own corners; on 2026-12-03 the owner chose Roof Sans's own Latin with only the rounding added (design decision 6). The current build is Roof Sans with rounded corners and a `ROND` axis. `docs/ROOF_ROUNDED_DESIGN.md` has the decisions and the method; this section records the shared code, the measured results, and what the earlier builds and their reviews established.

### Shared code

- `WantedSampler.outline_at` samples at a normalized location. `variations.tuples_from_grid` builds `gvar` tuples on several axes, and `tuples_from_masters` now calls it.
- `pyproject.toml` adds the `roofsans-rounded` script; `tests/conftest.py` adds the `rounded` and `rounded_path` fixtures (`ROOF_ROUNDED` names a built file).
- No input or dependency is added. The Allo builds pinned Allo 1.2.1 in `inputs.lock.json` and changed `inputs.py`, `finalize.py`, `assemble.py` and `features/gdef.py` to read it; decision 6 removed all of that.
- Roof Sans is unchanged: a rebuild gives SHA-256 `4543b9dc2c157aed7a4bea8542d93e1a729b0168da3f93079a0b554fdd06d7fc` and the same `OFL.txt`.

### Results

| File | Roof Sans 1.300 | Roof Rounded 1.000 |
| --- | --- | --- |
| TTF | 16,228,900 | 50,404,372 (`fonts/rounded/RoofRoundedVariable.ttf`) |
| WOFF2 (fontTools, Brotli) | 5,739,928 | 13,853,652 |
| `gvar` | | 38,922,552 |
| Glyphs | 28,400 | 28,400 |
| Outline points | 2,120,688 | 3,566,595 |

- SHA-256 `24dcea1a3ee0f5c2b23b5426254799d09957adf4616980bfce755e46cc870b5c`. The glyph order, cmap, metrics and `GSUB`/`GPOS` are Roof Sans's; `GDEF`'s variation regions gain a `ROND` entry that is always 0. Axes `wght` 400–1000 and `ROND` 0–100 (default 50).
- The build takes about 20 minutes (1,222 s and 1,233 s in the full test run, with no other jobs) and is deterministic. The exposure probes along each cut, at most 25 weight units apart (call 3), take most of it.
- The rounding adds two points per corner, and one more where a written-out curve end is needed. The spike with Allo-like two-control corners (+3 points) gave 34.2 MB at a fixed roundness; one control point gives the same corner depth. The `ROND` axis more than doubles `gvar`: the radius grows with the weight, so each glyph needs `ROND` tuples and `wght` × `ROND` tuples. Interpolating the `ROND` change linearly between 400 and 1000 would drop about half of the interaction data, but at `ROND` 0 Han corners would then miss Roof Sans's by about 7 units at 930, so the build keeps the full grid. Cutting curves along the curve (instead of moving only their end points) moves control points by fractions of a unit, so the WOFF2 compresses less well than the first Roof Sans-Latin build's (12,164,552); probing only as far as the cut reaches (second review) rounds more corners of dense Hangul and Han, 93,137 more points than the build before it, and judging the inside of a cut by the ink it uncovers ("Ink the cut leaves covered" below) 20,612 more.
- Web files (2026-12-04, for the 1.0.0 release): `roofsans-web --font fonts/rounded/RoofRoundedVariable.ttf` writes `dist/rounded/`, split like `dist/web/` (`docs/ROOF_SANS_WEB_DISTRIBUTION.md`, "Roof Rounded"). Its 245 subset files are 18,148,656 bytes, 2.3 times Roof Sans's 7,858,660. `web.py` takes the family name and the file names from the font's name ID 1 (`web.FAMILIES`), so `dist/web/` is unchanged byte for byte, and `test_web_dist.py` runs every test for both fonts. Releases are tagged `rounded-vX.Y.Z`, apart from Roof Sans's `vX.Y.Z`. The first release committed `fonts/rounded/` and `dist/rounded/`, which took the tree at `rounded-v1.0.0` to 113.5 MB; jsDelivr's limit for a GitHub repository is 50 MB, not the 150 MB this document and the web distribution doc had assumed, and it refused the tag (30 of 249 web files returned 403). The owner chose to publish the web files from a separate repository, live-anywhere/roof-rounded (`dist/web/`, about 32 MB, tag `v1.0.0`), and both outputs are git-ignored here again, so later Roof Sans tags stay near 31 MB.
- Tests: `ROOF_FONT=fonts/RoofSansVariable.ttf ROOF_ROUNDED=fonts/rounded/RoofRoundedVariable.ttf uv run pytest tests/acceptance/test_rounded.py tests/unit/test_rounded_corners.py` runs 60 tests: the determinism check builds the font twice (about 41 minutes), the rest take about 3 minutes. The corner and topology tests sample 362 simple glyphs from 383 mapped code points: Hangul, Han, kana, printable ASCII, accented letters (through their components, or whole where the build decomposed them), digits, fractions, Greek, Cyrillic, symbols, and the glyphs earlier reviews found.

### What the earlier builds established

These findings came from the Allo-Latin builds and two independent Codex reviews of them; the rounding code they shaped is the code the current build runs.

- Corners hidden in stroke joins were rounded and cut notches into straight outer edges (`ㄷ`'s left side). Corners are rounded only where the filled glyph has no ink just past them (`test_flush_joins_keep_straight_edges`).
- Rounding opened holes in heavy Hangul joins (`쫑` at 930/90: a 64 × 15 unit hole) because corners were picked at 400 only and later ran into other strokes. A corner must be exposed at every master and at the quarter points between masters (`test_rounding_opens_no_join`).
- Glyphs drawn counterclockwise were read inside out, so their counters were rounded. Corners are read against each glyph's own winding (unit test). This is also why composites are tested through their components: Wanted Sans's `acutecomb` runs the other way from `dotlessi`, so the decomposed `í` reads the accent's corners inside out, while the build rounds each component by itself.
- Every master was rounded to integers, which moved sampled advances between masters; only the default is stored rounded.
- Two fillets could meet on a short edge; each radius is at most 45% of each edge next to the corner.
- `ゼ` (U+30BC) has an edge that is 17 units long at 400 and 0 from 930 on; its collapsed fillet folded over by 0.3 units at `ROND` 100. `corners.pick_corners` skips a corner when one of its edges is shorter than 1 unit at some master. Points that coincide in Roof Sans can still sit up to 0.5 unit apart between masters (the IUP tolerance), so the outline sanity test judges integer coordinates, as an instance stores them; Skia found two folds under 0.3 unit (`ゼ` at 930/90, `ʵ` at 975/10), documented, not fixed.
- Accepted: between masters a fillet can be smaller than the 45% edge cap allows at that weight (`ㅆ` at 625/75: 37 units instead of 72), because the cap holds at one master and not the next. No point passes its corner. (The first Roof Sans-Latin review found that a fillet can also come out larger, by up to 1.92 units; see below.)

### Review of the Roof Sans-Latin build (2026-12-03)

A Codex review of the first build with Roof Sans's Latin (SHA-256 `c4c99d6c…`) found seven problems. All of them are fixed or recorded:

| Finding | Disposition |
| --- | --- |
| Rounding each part of a composite by itself parted the cedilla of `ḩ` from the stem (58.6 units apart at 1000/50). | Fixed: a composite whose rounding differs from its parts' is decomposed and rounded whole, each part read by its own winding (72 composites). |
| Moving only the end point of a curved edge bulged the curve outward (11,027 glyphs by more than 2 units at 1000/100) and joined strokes of `好` and `佛`. | Fixed: curved edges are split along the curve (call 3). |
| Rounding a stem corner parted the touching stroke of `賴` at 1000. | Fixed: no other contour may lie within 2 units outside either edge as far as the cut reaches. |
| The join test used the rule that picks the corners, so it skipped 26,909 of 26,910 corner and location pairs and never looked at the rounded ink. | Replaced: raster topology on exact coordinates at every master (Acceptance 5). |
| Name IDs 0 and 7 and `OFL.txt` were rebuilt from the pinned inputs, not taken from the font the build reads. | Fixed: they are the source font's. |
| A fillet passed the 45% cap by 3.35 units between masters (U+1DEF). | Accepted (call 3); 1.92 units (U+1DEB) on the final build. |
| The shaping test listed only the features the rounded font still has, so a dropped feature would pass. | Added: `GSUB`, `GPOS`, `cmap`, `hhea` and `OS/2` must equal Roof Sans's byte for byte. |

The scans made for the fixes found more:

- With the outside probe alone, the right leg's top corner of `A` was uncovered at 750 and stuck out of the rounded left leg. The probe then looked inside the edges too (replaced later; see "Ink the cut leaves covered" below).
- A probe line 1 unit off the edge grazed a stroke of `턢` and `헻`, and rounding opened a slit at 1000; the probe lines now sit 2 units off the edges, and the triangle the cut removes, grown by 2 units, had to hold no other ink (also replaced below).
- `skia.FontArguments.VariationPosition.Coordinates` must stay referenced until `makeClone` returns; a temporary is freed first and Skia then draws the default instance without a warning. Every scan made before this was found had drawn only the default.
- Skia's `Simplify` miscounted loops in overlapping outlines (`w` came out as 4 pieces), and stroke-and-fill drops contours that run the other way. The tests rasterize instead: 4-connected pieces and holes of at least 25 pixels at 1 unit per pixel.
- At `ROND` 0, `骧` is 1.83 units from Roof Sans (a written-out curve end on a half unit), so the `ROND` 0 test allows 2 units.
- A full scan of all 28,383 glyphs at every master leaves 8 glyphs whose raster pieces or holes change, none of them a rounding defect (call 3).

### Second review (2026-12-03)

A fresh Codex review of that build (SHA-256 `b08a700b…`) confirmed the seven fixes and found more:

| Finding | Disposition |
| --- | --- |
| Joins opened between the quarter points: `뗬` lost its counter at 625/50 (47 units), `喾` parted at 575/100 (37), and 9 more Hangul syllables at 575–650. Their strokes meet for 52 to 112 weight units only. | Fixed: exposure is checked every 25 weight units between masters (`corners.BETWEEN`). `test_the_font_keeps_strokes_apart_and_together` draws these glyphs from the built font at those locations. |
| `d` or `q` + U+0328 and `P` + U+0327, placed by `GPOS`, stand off their base (17 units at 400/50, up to 58 at 1000/100). | Accepted (design call 3): keeping them joined would leave the base's corner sharp in every use of the letter. |
| The probes along each edge reached as far as that edge allowed, while the cut stops at 45% of the shorter edge: the left ends of the crossbars of `f` and `t` (and `$`) stayed square. | Fixed: both probes and the triangle use the cut's own length. This also rounds more corners of dense Hangul and Han. |
| Decomposed composites got their advance from the union of their parts' masters, with deltas rounded at extra masters: 24 glyphs (`Ơ ơ Ư ư` and tone-marked forms) were a unit wider than Roof Sans at some weights. | Fixed: a decomposed glyph keeps its own advance tuples. |
| The topology test read the rounding code, not the font: putting Roof Sans's `ḩ` back into the font still passed. The corner test passed with one corner of `H` left sharp. | Fixed: the new built-font test covers `ḩ ą ç ş ę ǫ`; at 400 and 1000 every point must lie within 2 units of where the rounding puts it. |
| HarfBuzz derives vertical origins from extents (no `vmtx`), so vertical runs move by up to 4 units. | Documented (design call 4). |
| The build wrote the font before reading the source `OFL.txt`, so a missing license left a font without one. | Fixed: the license is read first. |
| The build notes miscounted the tests and samples, and called a fillet never larger than its cap. | Fixed. |
| Wrappers that only place a decomposed composite (the `.case` and `.loclhang` dashes) were decomposed too. | Fixed: components are decided first. |

The first try checked every 12.5 weight units and took the build from 7 to 38 minutes (with other jobs running). The probes now test each flattened contour in numpy, the samples between masters are interpolated from the flattened masters instead of flattened again, and the check runs every 25 units (up to 6 times as often as the quarter points): the build then took about 12 minutes. In a sample of 452 glyphs, picking the corners took 3.7 s at the quarter points only and 12 s every 25 units, which keeps 2 of 10,152 corners sharp; most corners never meet another stroke.

### Ink the cut leaves covered (2026-12-03)

The owner found the bottom-left corner of `ㄷ` in `닫` square. Both `ㄷ` in that syllable stand their stem on the bottom bar, flush with the bar's left edge. At 400 the stem ends 54 units above the bar's bottom-left corner, and the largest cut there reaches 59.4 units (45% of the bar's height); at 1000 the final `ㄷ`'s stem ends 122 units above its corner, where the cut reaches 126.9. The probe line 2 units inside the edge, and the cut triangle grown by 2 units, met the stem, so the corner stayed square at every weight. Rounded, the stem's corner sticks out of the new curve by 0.13 unit at 400 and 0.05 at 1000.

Those two tests looked for any other ink near the cut, where only ink that ends up outside the rounded corner matters. They are replaced by one (design call 3): after the largest cut, no other ink the sharp stroke covered may lie more than 0.5 unit outside the new outline (`corners.POKE`), and ink within 2 units outside the removed edges may not end up more than 0.5 unit farther from it. The outside probes stay as they were.

- The cut is measured as `round_corners` makes it (`corners._cut`, shared by both): along a curved edge as drawn, cut into lines, and closed by the new curve. Each candidate point of other ink (its points near the cut, where its edges cross the removed edges, and the point of each of its edges nearest to them) is read as inside or outside the sharp and the new outline by the side of the nearest segment; where the nearest point is a joint of two segments, against both normals added.
- A Codex review of the first version, which read curved edges as their tangents, found four problems; three are fixed with unit tests built from its probes. A stroke inside a curved edge's cut part was cut loose (the tangent missed it). A stroke whose end face passed 1.8 units outside the corner's tip, between the two probe lines, was left 33 units away (the earlier rule missed it too). An edge that turns back on itself made the corner basis singular and stopped the build. Accepted: a covered piece thinner than 0.5 unit inside the cut can be cut loose (0.5 square unit in the probe; nothing that thin is a stroke). Its follow-up found that the new curve, where it passes outside an edge that curves away, covers ink that the first fix still counted; ink the new outline covers now does not count. Reading a point straight past the corner on the line of one edge against that edge alone called it inside and kept 336 more corners sharp; the joint rule fixed that. A third look confirmed both and found that cutting a curved edge into 16 lines per part can read a 1.992-unit gap as 2.002, just past the 2-unit contact distance, so that corner rounds; accepted, since any flattening moves that boundary by a hundredth of a unit.
- Against the earlier rule, 7,104 glyphs gain 9,719 rounded corners (3,593 Han, 3,379 Hangul and 132 others, among them `Q`, `ð`, `ㄹ`, `ㅍ` and `₩`), and 54 corners in 54 glyphs become square: the top-right corner of a final `ㄹ`'s bottom bar at 1000 (`꿣`, `눯`, `뒗` and others), where the stroke above sits within 2 units of the curved edge, and Han corners whose tip touches the next stroke at 937 (`娜`, `椭`, `阱`). Rounding them had parted the strokes. The apex of `A` stays square.
- Picking the corners takes about 1.4 times as long as with the earlier rule in a sample (10.8 s against 7.8 s for 268 glyphs), but the whole build went from about 12 to about 20 minutes, more than the sample suggests.
- Raster topology of every glyph that gains corners (7,109 under the first version, and 28 more that gain a corner under the final rule) at every master and every 12.5 weight units between, at `ROND` 50, 75 and 100, changes in 5 glyphs (`uni6421` at 782, `uni7DAC` at 449, `uni7E54` at 511, `uni9528` at 696, `uni9AD3.zhs` at 437), each at a single weight. None is a rounding defect: the change does not survive a half-pixel shift of the grid, and at 2 and 4 pixels per unit the rounded glyph has the sharp one's pieces and holes. In the two where one corner alone causes it (`uni7E54`, `uni9AD3.zhs`), the nearest other ink is 39 units or more from its new curve, and the pixels that flip lie along the kept edges, where a shorter curve is flattened differently (call 3).
- Drawn from the built font against Roof Sans, no glyph sticks out by more than 2 units at 400/100 or 1000/100; at 625/75 one more glyph sticks out by 2 to 4 units (372, from 371; call 3). The largest cut past the 45% cap stays 1.92 units (U+1DEB).

### Allo's Latin (2026-12-02 to 2026-12-03, replaced)

The earlier builds replaced 637 code points with Allo's glyphs (at 97% and then 107% of Roof Sans's cap height, stems matched by weight), composed 191 more from Allo's parts, merged Allo's OpenType features, and from 2026-12-03 scaled Roof Sans's digits to the Latin's cap height with 7,984 kerning pairs to Allo's signs. That font was 52.5 MB (WOFF2 13.7 MB). After comparing it, the owner chose Roof Sans's Latin. The Allo code was never committed.
