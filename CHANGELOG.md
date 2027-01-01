# Changelog

All notable changes to chitra are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.6.0] - 2027-01-01 — ICO and CUR

**ICO and CUR.** Windows icons and cursors, and the web's `favicon.ico`: every picture in the file, each
on its own. Asked for by voyager, the browser. **No output of any existing entry changed for a PNG, a
JPEG, a BMP or a GIF**, but `chitra_image_decode` and its budgeted forms now decode files that they
refused: see *For consumers*.

### Added

- **`chitra_ico_count(src, len)`** — how many pictures an ICO or a CUR holds, and 0 for anything else, so
  it is the format's signature check as well.
- **`chitra_ico_entry(src, len, i, w_out, h_out, bpp_out, x_out, y_out)`** — what picture `i` is: 1 for an
  icon's, 2 for a cursor's, 0 when it cannot be read or is cut off; its size and bits per pixel, and a
  cursor's hotspot.
  Nothing is decoded and nothing allocated. Any of the outs may be 0.
- **`chitra_ico_decode_at(a, src, len, i, max_bytes, err_out)`** — picture `i`, from the caller's `Allocator`
  and under a budget on `w * h * 4`, as `chitra_image_decode_budget_via` has them.
- **The router takes a fifth format**, and of its pictures the largest; of two that size the deeper one.
  The magic is weak (`00 00 01 00`, `00 00 02 00`), so it is asked last, and by the directory.
- **`CHITRA_ERR_ICO_ENTRY`** (36) — no such picture, or its entry points into the directory or to the picture
  of an earlier entry.
- The frozen surface has **35 names** (32 since 1.5.0): additive, so a minor. No record or signature changed.
- The pictures: PNG, and BMP without its file header at 1, 4, 8, 16, 24 and 32 bpp. What an icon's BMP has
  that a file's has not — the doubled height, the 1-bit mask, alpha at 32 bpp — is in
  [ADR 0017](docs/adr/0017-ico-and-cur.md), and so is what is refused. One level, never more: an icon in an
  icon is refused, and so is a PNG inside a BMP, as before.
- Nothing is read from the directory that the picture says too: not its width, height or depth (LLVM's
  `bugcatcher.ico` says 0 bits per pixel there and has 4), and not its size in bytes. A picture ends where the
  next one begins, or with the file, so a size that is too long, too short or 0 loses nothing, as in Chromium.
- An entry that is refused takes nothing from the others. A file that is cut off gives the largest picture that
  is whole.
- A picture whose mask ends early decodes, opaque where the mask does not reach, with
  `chitra_image_seen_iend` 0. ffmpeg writes such files.
- `tests/tcyr/ico.tcyr`, `fuzz/fuzz_ico.fcyr`, two benchmark rows.

### Changed

- **A suite or a fuzz harness with 256 failures, or any multiple, counted as passed**: the number of failures was
  the exit status, which is one byte. All 20 suites and five harnesses now end with 0 or 1. None had been
  failing unseen.
- A BMP decode takes 112 bytes less memory: the parsed header lies on the stack. The refusal of a BMP
  *file* by a budget still costs 128 bytes, as documented; an icon's costs 16.

### For consumers

What each meets when it moves to this version, from reading its source, and for kii, selah and hada from
running a copy of them with it:

- **voyager** (on 1.5.0) — nothing at first: `vg_foreign` in `src/page.cyr` takes files that begin
  `00 00 01 00` out before chitra sees them. With that line gone they decode, at their largest. Cursors
  (`00 00 02 00`) are not held back there and decode at once. For a site icon of one size:
  `chitra_ico_count`, `chitra_ico_entry`, `chitra_ico_decode_at`.
- **kii** (1.4.2) — an icon is shown, at its largest, where it was "unrecognized". Its format tag stays
  *unknown*, because none of the four signature checks knows it; `chitra_ico_count(src, n) > 0` is the
  fifth. Without that arm the texts for a failure and for an early end are the general ones. ⚠ One of its
  tests fails on purpose: `tests/decode.tcyr` holds codes 36 to 98 to have no name, and 36 has one now. Until
  it has a row of its own it is "malformed", which is right.
- **crab** (1.4.2) — nothing for `.ico` and `.cur` files: `crab_is_image` goes by the name and does not have
  them. Adding them there is enough. A file named `.png` that holds an icon now has a thumbnail.
- **selah** (1.4.2) — nothing. It sniffs the format itself, and an icon is "could not be determined" before
  chitra is asked. It keeps refusing what it refused.
- ⚠ **hada** (1.5.0) — `hada_decode` and `hada_decode_normals` now take an icon as a texture, where it was
  `HADA_ERR_FORMAT`: they pass every file on. To keep refusing it, ask `chitra_ico_count(bytes, len) > 0` first.
- ⚠ **kiran**, **soorat** (and katachi through it) — the same: an icon file is now a picture. kiran had
  it as *unknown*.
- ⚠ **jalwa** (1.4.2) — a cover that is an icon now shows; it had none.
- **aethersafha**, **mabda** (1.4.2) — nothing. Both ask for a PNG or a JPEG by signature first.

A cursor's hotspot is the file's word and may lie outside the picture: hold it to the picture's size.

### Verified

- 963 generated pictures (every depth, short palettes, declared channels, longer headers, rows from the
  top, masks and alphas of every kind, PNG, files of 2 to 8) against pixels worked out in Python from the
  format: identical. ImageMagick agrees on the 441 that it reads as the format has them; it does not on
  16 bpp, on longer headers, on rows from the top and on 32 bpp without alpha, and ADR 0017 has the bytes
  that show it. Headless Chromium agrees on those too: on 696 of 760 pictures asked; on 56 it differs by one
  reading of a V3 to V5 header, and 8 are larger than a directory can say.
- The 35 pictures of 12 icons and cursors that came with other programs (LLVM, CMake, git-gui, Python's IDLE,
  Neovim, VLC, Tauri and pdf.js among them), identical to ImageMagick; 30 that ffmpeg wrote and 18 whose
  masks are cut, identical to Chromium.
- 1,100 icons whose directories say wrong sizes, leave gaps, or have one or two entries that point anywhere:
  Chromium refuses 69, each for an entry that points into the directory, and the other 1,031 are pixel for
  pixel the same. The 72 pictures of 18 icons and cursors that were found on the machine, and 2,900 generated
  files with right sizes, decode as they did while the size field was still believed; the checks above
  were made then.
- No change for the other formats: the decodes that the 19 suites and the four fuzz harnesses of 1.5.0 make,
  2,743 and 5.3 million, were traced in both versions, and the pixels, the image's fields and the codes are
  the same. A BMP decode executes 0.002 to 0.006 % fewer instructions than in 1.5.0 at 256×256, and a 2×2
  one 7 % fewer; the times are the same within the noise of a busy machine.
- 20 suites, 5,495 assertions, the same again in the stdlib-`sankoch` consumer shape; 29,447,128 fuzz
  assertions under `--poison`. Of 67 planted faults in the new code 65 fail the new suite; the other two weaken
  one guard, against an entry that points past the end of the file, whose answer the decoders repeat.
- Copies of kii (10 suites), selah (3), hada (3) and mabda (2) with this bundle, before the size field was given
  up and not run again since: all their decode suites pass but for kii's tripwire above. kii draws an icon, selah refuses one in its own words, hada takes one.
- Nothing here has run on AGNOS or on hardware: everything above is x86_64 Linux.

## [1.5.0] - 2026-12-29 — a PNG at 16 bits per channel

One new entry point, asked for by hada, which reads height maps for games: 256 heights make a
staircase of a gentle slope, and the file had 65,536. **No output of any existing entry changed.**

### Added

- **`chitra_png_decode_rgba16(a, src, len, max_bytes, err_out)`** — a PNG with every sample at 16 bits:
  eight bytes per pixel, R G B A as little-endian u16. Depth 16 arrives unrounded; every other depth
  and a palette are scaled by § 13.12's exact factor, so a caller needs one path. It takes the caller's
  `Allocator` and a budget on `w * h * 8`, as `chitra_jpeg_decode_cmyk` does, and refuses what the
  8-bit entry refuses, with the same code. Anything but a PNG is `CHITRA_ERR_SIGNATURE`
  ([ADR 0016](docs/adr/0016-a-png-at-sixteen-bits.md)).
- The frozen surface has **32 names** (31 since 1.4.0): additive, so a minor. No record, code or
  signature changed.
- `tests/tcyr/png_rgba16.tcyr`; a fuzz mode that holds the new entry to the 8-bit one — both decode or
  both refuse with one code, and each sample rounds to the 8-bit byte; three benchmark rows.

### Measured

| 256×256, fastest of 20 rounds | |
|---|---:|
| 16-bit RGBA to 8 bits (`chitra_png_decode`) | 1.52 ms |
| 16-bit RGBA to 16 bits | 0.75 ms |
| 16-bit gray to 16 bits | 0.69 ms |
| 8-bit RGBA to 16 bits | 0.97 ms |

Keeping the bits is faster than § 13.13's rounding, which divides for each sample. The working set is at
most ~3× the output plus the compressed size: 500 MB at the peak for a 97.4 MB 4096×4096 RGBA16 Adam7
file, whose output is 134 MB.

### Verified

- 1,300 generated PNGs — all 15 depth × color-type cells, random filters, Adam7, keys and palettes —
  against samples worked out in Python from the specification, and those and 12 more against
  ImageMagick: identical, every bit.
- 1,444 files (1,312 PNG, 84 JPEG, 36 BMP, 12 GIF) decode through the existing entries to the same
  pixels and codes as 1.4.2.
- 19 suites, 4,621 assertions, the same again in the stdlib-`sankoch` consumer shape; 12,362,108
  fuzz assertions under `--poison`.

## [1.4.2] - 2026-12-22 — builds on cyrius 6.7.19 and later

A repair, found moving aethersafha to cyrius 6.7.24: chitra did not compile there. **No output
changed.**

### Fixed

- **`undefined variable 'ERR_OOM'` with sankoch 2.9.0 or later.** sankoch 2.9.0 renamed its error
  codes (`ERR_<NAME>` → `SANKOCH_ERR_<NAME>`), and the stdlib carries that sankoch from cyrius
  6.7.19. The PNG inflate's out-of-memory check used the old name; it uses the new one.

### Changed

- ⚠ **chitra now needs sankoch 2.9.0 or later.** A consumer that takes sankoch from the stdlib needs
  cyrius 6.7.19 or later; one with its own `[deps.sankoch]` needs tag 2.9.0 or later. chitra 1.4.1
  is the last release for older ones.
- `[deps.sankoch]` 2.8.9 → **2.10.2**; the cyrius pin 6.7.18 → **6.7.24**. `"sync"`, which sankoch's
  zlib profile includes, is listed in `[deps] stdlib`, so `cyrius.lock` covers it.
- **`dist/chitra.deps` is gone, by distlib's design.** Its one leaf, `string`, now counts as
  sankoch's, and distlib removes a sidecar left empty. Consumers change nothing: four shapes (no
  stdlib at all, `alloc` alone, the stdlib `"sankoch"` leaf, an own `[deps.sankoch]`) resolve, build
  and run. CI's dist check now asks git about the whole of `dist/`, so a removed or a new sidecar
  is caught as well as a changed one.

### Measured — interleaved A/B against 1.4.1 on its own pin, minimum of 5 rounds

| 256×256 | 1.4.1 | 1.4.2 | |
|---|---:|---:|---|
| PNG RGBA8 | 3.76 ms | 0.51 ms | 7.4× faster |
| PNG RGB8 | 3.58 ms | 0.59 ms | 6.0× |
| PNG palette | 2.92 ms | 0.58 ms | 5.0× |
| PNG RGBA8, Adam7 | 7.49 ms | 2.20 ms | 3.4× |
| JPEG, BMP, GIF | | | 1.3–1.5× |

PNG's gain is sankoch's new inflate. JPEG, BMP and GIF use no sankoch, so theirs is the compiler's.

### Verified

- 300 generated files (PNG, JPEG, BMP, GIF; sound, damaged and cut) decode to the same pixels and
  the same error codes as 1.4.1. 12,000 PNGs with damaged zlib streams behind sound CRCs get the
  same verdict from 1.4.1, 1.4.2 and zlib itself.
- 18 suites, 4,463 assertions, the same again in the stdlib-`sankoch` consumer shape, which fails to
  compile without the fix; 12,130,640 fuzz assertions under `--poison`. That is 53 fewer than 1.4.1:
  `fuzz_png`'s fixtures are compressed by sankoch, whose output changed, so its mutations land
  elsewhere.

## [1.4.1] - 2026-11-14 — PNG and JPEG decode speed, the part that is chitra's

A patch: faster, and **no output changed** — every file in every reference corpus decodes to
the same bytes as 1.4.0. Continues the decode-throughput issue (selah), which stays open for
PNG: what is left of a large PNG decode is mostly sankoch's inflate.

### Changed — PNG

- **The unfilter goes a word at a time.** None and Up move 8 bytes per step for any bpp (Up as
  a SWAR byte-wise add); Sub and Average take one pixel per step at 3 and 4 bytes per pixel
  (RGB8, RGBA8); Paeth does too on rows whose row above looks flat, through two exact
  whole-pixel shortcuts (`up == up-left` → left; `left == up-left` → up), and stays a byte per
  step elsewhere, where the pixel path measured ~10 % slower. A branch-free Paeth select was
  tried and measured 1.8× **slower**. The in-place alias holds word by word: a group is loaded
  in full before it is stored, and every word access stays inside its row, so Adam7's
  exact-size row buffers are never overread (`--poison=ab` and `--bounds` fuzz runs agree).
- **The colour pass**: a palette is expanded once into 256 RGBA words (one compare, one load,
  one store per pixel); 8-bit RGB without a colour key is one 32-bit store per pixel; 8-bit
  RGBA copies two pixels per step.
- ⚠ **Each predictor is its own function.** The same per-byte Paeth loop ran ~40 % slower as
  the fifth branch of one large function than as the body of its own — Cyrius does not align
  loops — which first made the issue's own benchmark file 19 % *slower*. Measured, bisected
  and fixed before release; CLAUDE.md now carries the rule.

### Changed — JPEG

- **A block with no AC coefficient skips the IDCT**: all 64 samples are
  `DESCALE(4·dc, 5) + 128`, exactly what libjpeg's two all-zero shortcuts produce, written as
  eight 8-byte stores. Most of a screenshot's blocks are such blocks.
- **Colour conversion through `jdcolor.c`'s own tables**, built once per decode on the stack
  (no binary growth, nothing to dangle across an `alloc_reset`), with a clamp table; the
  fancy upsampler runs bounds-free except on its last column and writes output pairs with one
  16-bit store. Both loops now sit in their own functions.

### Measured — interleaved A/B against 1.4.0, same host, minimum of 5 rounds

| file | 1.4.0 | 1.4.1 | |
|---|---:|---:|---|
| PNG 512×512 RGBA8 (the issue's file; Paeth) | 14.20 ms | 13.74 ms | 0.97× |
| PNG 1920×1080 screenshot, palette | 27.61 ms | 17.20 ms | 0.62× |
| PNG 1920×1080 screenshot, RGB8 | 61.30 ms | 40.29 ms | 0.66× |
| PNG 1920×1080 screenshot, RGBA8 | 65.60 ms | 46.64 ms | 0.71× |
| PNG 1920×1080 screenshot, RGBA8 all-Paeth | 102.39 ms | 51.30 ms | 0.50× |
| PNG 1920×1080 photo, RGBA8 all-Paeth | 468.52 ms | 468.93 ms | 1.00× (inflate-bound) |
| JPEG 512×512 4:4:4 (the issue's file) | 14.97 ms | 13.92 ms | 0.93× |
| JPEG 1920×1080 screenshot 4:2:0 | 62.01 ms | 36.37 ms | 0.59× |
| JPEG 1920×1080 screenshot 4:4:4 | 59.29 ms | 29.09 ms | 0.49× |
| JPEG 1920×1080 photo 4:2:0 | 98.29 ms | 84.02 ms | 0.85× |
| JPEG 1920×1080 photo, progressive | 145.51 ms | 134.04 ms | 0.92× |
| JPEG 3840×2160 photo 4:2:0 | 389.44 ms | 332.47 ms | 0.85× |

Against Rust's `image`, the issue's JPEG is ~5.5× (inside the 2.5–7× range selah measured for
its other paths) and its PNG ~10.5×: of a
1080p RGBA screenshot's 46.6 ms, 39 ms is sankoch's inflate, which copies matches a byte per
iteration and decodes each literal through a call.

### Verification

- **Byte-identical** to 1.4.0 and to the oracles: 180 baseline + 93 progressive JPEGs to
  `djpeg`, 124 CMYK / YCCK files to libjpeg's `JCS_CMYK`, and 1,415 PNGs to ImageMagick —
  a generated corpus of every filter × 1 / 2 / 3 / 4 / 6 / 8 bytes per pixel × widths 1–33 ×
  noise / flat / ramp rows (1,152), their Adam7 versions (192), the 58-file corpus and the
  13 benchmark files.
- Two new cells, each mutation-checked: `png.tcyr` holds `_chitra_unfilter_row` to a
  byte-at-a-time PNG § 9 reference written in the test (every filter, every bpp, widths 1–17,
  own buffer and the in-place layout — 4,080 cases); `jpeg.tcyr` holds `_chitra_jpeg_dc_fill`
  to the full IDCT for every DC from −8192 to 8191. The fill's rounding mutant had survived
  every fixture-based suite. **4,463 assertions across 18 suites**; fuzzing unchanged and
  green (12,130,693), also under `--poison=ab` and `--bounds` for PNG and JPEG.

## [1.4.0] - 2026-11-14 — eight consumer issues, closed

A minor, not a patch: two decode entry points join the frozen surface (29 → 31
names), `ChitraImage` grows by one appended field (56 → 64 bytes), progressive
JPEG decodes, and the fixed 16.7 MP cap yields to a caller's budget. ⛔ **Nothing
frozen was renamed, removed or re-laid-out.** Output changed for subsampled
JPEGs, 16-bpp BMPs and 32-bpp `BI_RGB` BMPs — the first toward `djpeg`, the
other two toward the format's own definition (ADRs 0011 and 0012 say why that
is a repair, not a break). Every issue was filed by **selah**, the AGNOS
screenshot / annotation library, measuring its Rust → Cyrius port against Rust's
`image`; each report now records its fix — seven in `docs/development/issues/archived/`, and the throughput
one, which stays open for PNG, in `docs/development/issues/`.

### Added — progressive JPEG (SOF2) — [ADR 0013](docs/adr/0013-progressive-jpeg.md)

- Spectral selection and successive approximation, all four scan kinds (DC
  first / refine, AC first / refine with EOBRUN), restart intervals, and 16-bit
  quantization tables under SOF2 (libjpeg writes them at low quality; still
  refused under SOF0). A per-component 16-bit coefficient buffer, quantization
  tables latched at a component's first scan, one IDCT at the end, then the
  baseline upsampling and colour pass. New module `src/jpeg_prog.cyr`.
- **Byte-identical to `djpeg` on 93 files**: cjpeg's default script at every
  sampling and odd / 1-pixel sizes, restart intervals, quality 1 and 5,
  `jpegtran -progressive [-optimize]`, ImageMagick's progressive writer, and
  hand-written scripts down to four levels of successive approximation.
- **The work bound is the progression, enforced** (libjpeg only warns): each
  coefficient's first scan is `Ah = 0` on a coefficient never coded, every
  refinement steps `Ah → Ah − 1` from where the last one stopped, `Al ≤ 13`,
  AC scans name one component after its DC — so a coefficient sees at most 14
  scans. And **at most 256 scans per file** (real encoders write 6–20), counted
  by the allocation-free pre-pass and refused as `CHITRA_ERR_DIMENSIONS` before
  any buffer. Each rule has a synthetic file only it refuses, mutation-checked.
- A file that ends early — between scans or inside a scan header — decodes with
  `seen_iend = 0` if every component had its DC scan; one with a component that
  never did is refused (`CHITRA_ERR_JPEG_SOS`).
- `CHITRA_ERR_JPEG_PROGRESSIVE` (19) is now unreachable and stays defined (the
  enum is frozen). The budget probe reads SOF2 dimensions, so an over-budget
  progressive file is `CHITRA_ERR_BUDGET` for 16 bytes.

### Added — `chitra_jpeg_decode_cmyk(a, src, len, max_bytes, err_out)` — [ADR 0014](docs/adr/0014-cmyk-samples-not-colours.md)

- A 4-component JPEG's **C, M, Y, K samples**: as stored for no APP14 or Adobe
  transform 0, and YCCK (transform 2) converted to CMYK exactly as libjpeg's
  `ycck_cmyk_convert`; any other transform is `CHITRA_ERR_UNSUPPORTED`.
  `source_color_type` is `0x104` (no Adobe marker), `0x144` (Adobe CMYK — the
  inverted-ink convention applies) or `0x164` (Adobe YCCK, converted).
  Baseline and progressive, every sampling. **Byte-identical to libjpeg's own
  `JCS_CMYK` output on 124 files.**
- Born with the long-running shape: the caller's `Allocator` (0 = global) and a
  budget, with `chitra_image_decode_budget_via`'s contract.
- **Every RGBA entry still refuses a 4-component file**
  (`CHITRA_ERR_JPEG_COMPONENTS`): RGB from CMYK is the colour guess ADR 0009
  forbids, and it stays the consumer's.

### Added — `chitra_image_decode_budget_via(a, src, len, max_bytes, err_out)` — [ADR 0015](docs/adr/0015-the-decode-context.md)

- Every allocation of the decode comes from the caller's stdlib `Allocator`
  (zeroed, as the global allocator's always are), every working buffer goes
  back to it before the call returns — all of them on a refusal — and
  **`chitra_image_free` now frees** the pixels and the record of such an image.
  For every other image it is still the no-op a 1.3.x consumer may rely on.
- `ChitraImage` gains `alloc`@56 (no accessor; 64 bytes). The 16-byte
  `ChitraErr` on a refusal still comes from the global allocator.
- Mechanism: a per-decode **context** (limits + allocator) on the entry
  point's stack, reached through each format's existing per-decode record — not
  a global, so concurrent decodes with different budgets or allocators do not
  interact. Every pre-1.4.0 entry passes none, so nothing they do moved.
- Proved with a counting Allocator that hands out dirty blocks: after a decode
  exactly two blocks are live, after `chitra_image_free` none, after a refusal
  none ever were — in the suite for every format, and in the JPEG fuzzer's two
  new modes on hostile input.

### Changed — under a budget, the budget governs size

- `chitra_image_decode_budget` held every decode to `CHITRA_MAX_PIXELS`
  (4096 × 4096) and the 256 MB raw cap whatever budget it was given, so a
  4100 × 4100 image was `CHITRA_ERR_DIMENSIONS` under 512 MiB. A budgeted
  decode now allows `max_bytes / 4` pixels and single buffers up to
  ~`2 × max_bytes`, never below the fixed caps; `CHITRA_MAX_DIM` and every
  amplification ratio still apply. Cells for all four formats at 4100 × 4100,
  each checked to fail against 1.3.1. `chitra_image_decode` and the per-format
  entries keep the fixed caps.
- A BMP over budget is now `CHITRA_ERR_BUDGET`, not `CHITRA_ERR_DIMENSIONS` (the
  probe applied the fixed pixel cap and read it as unreadable).

### Changed — interpolated chroma upsampling, and `djpeg` is the oracle — [ADR 0012](docs/adr/0012-interpolated-chroma-upsampling.md)

- Subsampled chroma now goes through libjpeg-turbo's fancy filters bit for bit
  (`h2v1` / `h1v2` / `h2v2`, edge-replicated; box where libjpeg uses box). Box
  put each chroma sample at its block's corner; JFIF sites it at the centre.
  Measured against **source pixels**: a 64×64 gradient at 4:2:0 q85 goes from
  mean / max error 1.418 / 7 to **1.019 / 5**, 33×17 from 3.387 / 11 to
  **1.405 / 7**; 4:4:4 is identical. (selah's fixtures: 2.345 / 78 → 1.808 / 54.)
- The IDCT and colour conversion now round ties **up**, as libjpeg's
  arithmetic-shift `DESCALE` does (through a biased logical shift — `>>>` is
  newer than consumers' toolchains). 13 of a 180-file corpus differed from
  `djpeg -nosmooth` by 1 LSB before; **all 180 are now byte-identical to
  `djpeg`**, and ImageMagick agrees on subsampled files too.
- Test pins moved with it: three suites' byte sums and two pixels, every new
  value read out of `djpeg`.

### Changed — BMP samples mean what the format says — [ADR 0011](docs/adr/0011-bmp-samples-mean-what-the-format-says.md)

- **Sub-8-bit channels round** to the nearest level, `(v·510 + max)/(2·max)`,
  instead of bit replication — the § 13.13 rescale, up to 0.5 of a level off
  where replication was up to 0.714. 14 levels move by 1 (5-bit 3, 7, 24, 28;
  6-bit 11–15, 48–52); a 6-bit 48 is now 194. ImageMagick replicates, so chitra
  differs from it there; Skia and Rust's `image` round.
- **32-bpp `BI_RGB` is opaque.** Its fourth byte is "not used" (Microsoft); the
  heuristic that read it as alpha whenever any was non-zero turned opaque images
  with noise there transparent. Declared alpha (`BI_BITFIELDS` V3+,
  `BI_ALPHABITFIELDS`) is untouched.

### Changed — decode throughput (decode-throughput issue)

| file | 1.3.1 | 1.4.0 | |
|---|---:|---:|---|
| JPEG 512×512 4:4:4 q75 | 46.5 ms | **13.8 ms** | 3.4× |
| JPEG 512×512 4:2:0 q75 | 29.5 ms | **11.2 ms** | 2.6× (and now interpolated) |
| JPEG 3840×2160 4:2:0 | 1,033 ms | **354 ms** | 2.9× |
| PNG 512×512 RGBA8 | 18.2 ms | **14.6 ms** | 1.25× |
| PNG 3840×2160 RGB8 | 1,372 ms | 1,404 ms | inflate-bound |

- **JPEG**: a 9-bit Huffman lookahead table per table and a 56-bit word buffer
  in the bit reader (fabrication, restart and tail semantics kept by
  construction and pinned); one inlined IDCT per block writing straight into
  the plane, with libjpeg's two all-zero shortcuts; coefficients dequantized
  into natural order as they decode; colour and upsampling without a call per
  pixel. 4:4:4 512² is now ~5.4× Rust's `image` (was 18–23×).
- **PNG**: inlined Paeth, the first-pixel test hoisted out of every predictor
  loop, 32-bit stores in the 8-bit colour passes. What remains is mostly
  sankoch's inflate — 1,258 of 1,350 ms on the 4K file — which is outside chitra.
- 58 PNGs covering every filter × colour type × depth stay byte-identical to
  ImageMagick; the JPEG corpus is the exact-match above.

### Tests, fuzzing, gates

- **4,460 assertions across 18 suites** (4,018 / 14): new `budget_via`,
  `jpeg_progressive`, `jpeg_cmyk`, `jpeg_upsample`; every new repair checked to
  fail against 1.3.1, every new guard mutation-checked.
- `fuzz_jpeg` gains a progressive mode and a CMYK mode, each decoding through a
  counting Allocator and each with an outcome-count no-op proof (the progressive
  mode: of 4,000 cases 458 decode, 865 refuse as progression errors, 1,278 as
  entropy errors).
- `dist/chitra.cyr` compiles and decodes under cyrius 6.7.11 (the consumer
  floor) as well as the 6.7.18 pin.

## [1.3.1] - 2026-10-28 — a large PNG's peak memory, cut twice

⛔ **No output changed, and nothing frozen moved.** A patch: the same files decode
to the same bytes, using less memory.

### Changed — the scanline buffer is gone for non-interlaced PNGs

1.3.0 decodes PNGs past 16 MiB of scanlines, and its worst case held four large
buffers at once: the IDAT copy, the inflated scanlines, the unfiltered scanlines
and the RGBA8 output. Non-interlaced rows are now unfiltered **in place**,
compacted inside the inflate buffer, so the third of those is never allocated.
- Row `r` is read from `r*(1+row_bytes)+1` and written at `r*row_bytes`, so its
  output trails its input by `r+1` bytes. Every predictor reads `in[i]` before
  it writes `out[i]`, so each write lands on a byte already consumed.
- The write ends before row `r+1`'s filter byte and never reaches row `r-1`'s
  output, which is row `r`'s `prev`.
- `_chitra_unfilter_row` and `_chitra_unfilter_image` are unchanged apart from
  the comment stating that contract.
- Adam7 keeps its buffer: deinterlacing scatters every pass across the whole
  image.

**Measured on the 1.3.0 corpus**, every non-interlaced file drops by exactly its
scanline size and every Adam7 file is unchanged:

| file | 1.3.0 | 1.3.1 |
|---|---|---|
| RGBA16 4096×4096 (80.8 MB) | 416,391,288 B | **282,173,560 B** (−32.2 %) |
| RGB8 3000×2000 | 69,312,640 B | 51,312,640 B (−26.0 %) |
| grey+alpha8 4096×4096 | 144,223,552 B | 110,669,120 B (−23.3 %) |
| grey16 4096×4096 | 161,991,104 B | 128,436,672 B (−20.7 %) |
| grey8 / palette8 4096×4096 | ~108 MB | ~91.6 MB (−15.5 %) |
| RGB16 Adam7 3000², RGB8 Adam7 2600² | 184.4 / 78.7 MB | unchanged |

- **Adam7 is now the worst case.** A 97.9 MB 4096×4096 RGBA16 Adam7 file spends
  433,525,296 B on both releases.
- **The memory guidance changes with it.** A non-interlaced PNG's working set is
  at most ~3× its RGBA8 output plus the compressed size; Adam7 stays at ~5×.
  SECURITY.md, CLAUDE.md's PNG rule 13, the getting-started guide and
  [ADR 0008](docs/adr/0008-byte-budget-as-shipped.md), amended, now say so.
- **Reference-verified.** The nine large ImageMagick PNGs from 1.3.0, plus the
  Adam7 RGBA16 file, are all still byte-identical to `magick … -depth 8 rgba:-`.
  The 32-file mixed corpus is byte-identical to 1.2.x.
- **Speed is neutral.** In an interleaved A/B of two prebuilt bench binaries
  (six runs each, minimums), the PNG rows are 0.999–1.009, geomean 1.005. A
  sequential run had read +1.5–3 %, including on the untouched Adam7 row —
  machine drift, not the change.

### Changed — one IDAT chunk is inflated where it lies

A PNG with exactly one non-empty IDAT chunk is inflated straight from the
caller's buffer. Its data is already contiguous there, and zlib only reads it,
so the concatenation copy (the compressed size) is skipped. stb_image_write and
lodepng write a single IDAT, and so does every small ImageMagick file in the
corpus. libpng-based encoders split it (ImageMagick: 32 KB chunks), and those
still concatenate.
- Pass 1 already walks every chunk, so it counts the non-empty IDATs and keeps
  the last one's data pointer. Empty IDATs, which are spec-legal, neither count
  nor move the pointer.
- **Measured.** The 80.8 MB RGBA16 file re-chunked as one IDAT spends
  **201,405,384 B**, against 282,173,560 B as libpng split it; the 3000×2000
  RGB8 file, 42,052,928 B against 51,312,640 B. Both are byte-identical to
  ImageMagick.
- **Every small file saves at least its IDAT size** versus 1.3.0. With the
  in-place unfilter too, `rgba16.png` drops 9,496 B on a 2,686-byte stream.
- **Speed.** With both cuts, the PNG bench rows are 0.986–0.993, geomean
  **0.990**, Adam7 included, since every bench fixture is a single IDAT.

### Investigated and declined — inflating split IDAT chunks in place

The roadmap's other cut, feeding each IDAT chunk to sankoch's streaming decoder
instead of concatenating, was measured before it was written.
- It produces identical bytes and would save the compressed size on every
  libpng-style file (80.8 MB of the RGBA16 file's 282).
- But it inflates **44 % slower** on that file's stream (6.99 s one-shot,
  10.06 s streaming, repeatable) and **51 % slower** on the RGB8 photo's
  (840 → 1,270 ms). Inflate dominates a large decode, so that is +34–40 % decode
  time.
- It also allocates 312 B of sankoch contexts per decode (192 + 96 + 24), which
  never come back. 2.8.9 had just removed a per-call allocation.
- Declined. The roadmap keeps it, with a trigger: a sankoch streaming decoder
  near one-shot speed.

### Tests

- **`test_unfilter_image_in_place`** compares an in-place unfilter with a
  separate-buffer one byte for byte. It covers all five filter types (row `r`
  uses `r % 5`, so each follows each), pixel strides 1/3/6/8, and rows of
  1–24 bytes. Row 0's output trails its input by one byte.
  ⚠ Mutation-checked: running the Up predictor right to left is still correct out
  of place, and fails this cell in 4 of 5 strides (12–133 bytes wrong). The
  1-byte row has no order to get wrong.
- **`test_past_16mib_decodes`** gains a cost bound: the 2400×2400 decode spends
  less than the IDAT copy, the inflate buffer and the RGBA output together.
  ⚠ Mutation-checked: restoring the separate scanline buffer spends 57,657,696 B
  and fails it.
- **`test_single_idat_is_not_copied`** decodes one 197 KB stream three ways, and
  all three must decode every pixel correctly:
  - as one IDAT;
  - as one IDAT between two empty ones;
  - cut at byte 1 and byte 1000, so the zlib header straddles a chunk boundary.

  The first two must spend less than the inflate buffer plus the RGBA output. The
  split one must pay the copy: it is the control that proves the bound measures
  the copy.
  ⚠ Mutation-checked:
  - always concatenating fails all three bounds;
  - counting empty chunks as parts makes the flanked file pay the copy;
  - letting an empty chunk set the data pointer makes the flanked file inflate
    garbage.

  A first draft kept the *first* chunk's pointer behind an `idat_parts == 0`
  test. With exactly one non-empty chunk, first and last are the same chunk, so
  the test could not change an outcome, and it was removed rather than kept as
  a guard that cannot fire.
- `png.tcyr` goes 614 → 640 assertions.

### Numbers

**4,018 assertions across 14 suites** (3,992 at 1.3.0), **11,649,080 fuzz
assertions** under `--poison` (unchanged; PNG harness peak RSS 123 MB — its
inflate-reaching cases fail before any unfilter), and the consumer-shape leg's
4,018 again — 0 failures throughout.

## [1.3.0] - 2026-10-28 — PNG past 16 MiB of scanlines

⛔ **Nothing frozen changed**: the 29 names, both record layouts and every
`ChitraErrCode` value are as at 1.0.0. A minor because more files decode.

### Changed — a PNG past sankoch's 16 MiB default decodes

From 1.0.1 to 1.2.x a valid PNG whose scanlines inflated past sankoch's 16 MiB
one-shot default (`DECOMPRESS_MAX_OUTPUT`) was refused from the header as
`CHITRA_ERR_INFLATE_LIMIT` (35). That is about 5.6 megapixels of RGB, so an
ordinary photo saved as PNG failed. chitra now inflates through
`zlib_decompress_capped(src, len, dst, inflated_size, inflated_size)`. The
ceiling is the exact size IHDR implies, which the pixel cap,
`CHITRA_MAX_RAW_BYTES` and the 1100:1 ratio cap have already bounded by then.
- A stream that runs past that size fails exactly as one that ran past the
  buffer always did, so a file within 16 MiB inflates as it did in 1.2.x.
- Every sankoch a consumer links today has the capped entry: it arrived in 2.7.13,
  and the oldest stdlib copy in use (aethersafha's 6.6.11) is 2.8.0. Its
  `out_max` threading is the same in 2.8.0, 2.8.2, 2.8.3 and 2.8.9.
- ⚠ **Code 35 is unreachable from 1.3.0.** It stays defined, because the enum's
  values are frozen. A *corrupt* or lying PNG past 16 MiB that answered 35
  without being read now answers what is wrong with it, usually
  `CHITRA_ERR_INFLATE`. 35 never was a verdict on the file: it was returned
  before the file was checked.

**Reference-verified** against nine large ImageMagick PNGs: RGB8 3000×2000;
RGBA16, grey16, grey+alpha8 and palette8 at 4096×4096; Adam7 RGB8 2600² and
RGB16 3000²; and grey8 at 4096×4095 (1 byte under 16 MiB) and 4096×4096
(4,096 over). All nine are **byte-identical** to `magick … -depth 8 rgba:-`.
1.2.1 refused all but the under-16-MiB control as code 35. The control decodes
identically on both, at an identical cost.

### Security — the memory a valid PNG can cost rises, by design

The worst case for a valid PNG used to be ~100 MB (SECURITY.md, 1.0.3), because
the 16 MiB refusal stopped 16-bit RGBA at about 2 megapixels. It is now 16-bit
RGBA at the pixel cap. The inflated scanlines (≤ 134.3 MB), the unfiltered
scanlines (≤ 134.2 MB) and the RGBA8 output (67.1 MB) are live together, beside
the IDAT concatenation. Measured: **416,391,288 B** for a valid 80.8 MB 4096×4096
RGBA16 file.
- Above 16 MiB, the ratio cap is now the only header check before the inflate
  buffer. About 122 KB of non-bomb IDAT declaring that geometry costs the 134 MB
  buffer before its stream turns out to be garbage. That is the same 1100:1 the
  cap always allowed, at eight times the old absolute size.
- `png.tcyr` pins the half that can be held: a corrupt stream never pays for the
  scanline or RGBA buffer. Moving either of them ahead of the inflate's size check
  made a 25 KB corrupt 3000×3000 file spend 54,028,120 B instead of ~27 MB, and
  the cell catches it.
- SECURITY.md, CLAUDE.md (new PNG hardening rule 13), the getting-started guide
  and [ADR 0008](docs/adr/0008-byte-budget-as-shipped.md), amended, now say so.
  The budget still bounds only the RGBA8 output N; a PNG's working set is at
  most ~5× N plus the compressed size.
- Shrinking it is on the roadmap as 1.3.x maintenance:
  - unfiltering non-interlaced rows in place saves up to 134 MB;
  - inflating IDAT chunks where they lie saves the compressed size.

### Tests

- **`test_past_16mib_decodes`**: a real 2400×2400 RGB8 PNG, 17,282,400 inflated
  bytes, deflated by sankoch's own `zlib_compress`.
  - Every pixel is distinct, and all 23,040,000 RGBA bytes are compared.
  - Rows are Sub- and Up-filtered. That drives two predictors past 16 MiB, and
    it is what makes the fixture affordable. Unfiltered, the pattern defeats
    LZ77: 12.5 MB of stream, 1.8 s to compress and 1.3 s to inflate. Filtered,
    the stream is 47,934 B and `png.tcyr` runs in 1.3 s.
  - The same stream under an IHDR one row short, then one row long, is refused at
    the inflate, so the capped call's ceiling is the IHDR size.
- **`test_corrupt_past_16mib_stops_at_the_inflate`** replaces
  `test_inflate_limit_is_its_own_error`. The same 25 KB corrupt 3000×3000 file
  now answers `CHITRA_ERR_INFLATE` and spends the inflate buffer and nothing after
  it.
- **The bomb cell** loses its "...and not INFLATE_LIMIT" assertion, which can no
  longer fail. It gains a cost bound instead: the bomb is refused under 64 KiB,
  before the 27 MB buffer.
- **Mutation-checked**, each mutant against the tree:
  - restoring the 16 MiB refusal fails 3 assertions (got 35);
  - calling plain `zlib_decompress` fails 2 (got 5);
  - allocating the scanline buffer before the inflate fails the cost cell;
  - moving the ratio cap after the inflate-buffer allocation fails the bomb's
    cost bound.
- `png.tcyr` goes 602 → 614 assertions.

### Fuzzing — mode 10 retargeted, and a blind spot found in it

`fuzz_png` mode 10 (1.1.4) aimed at the LIMIT outcome, which no longer exists.
Left as it was, every case it aimed there would now allocate ~17 MB.
- **Retargeted.** Its big-payload kinds sit on or above the bomb line, refused
  from the header. Two keyed cases in 960 reach the inflate past 16 MiB: the bomb
  edge from below (~18 MB) and the old 16 MiB line from above.
- ⚠ **Measured before it was believed**, as the roadmap's lessons require. The
  1.1.4 "allocating" key, and a first 1.3.0 attempt, never once allocated.
  960 is a multiple of 15, so `k % 960` fixes the cell: always 1-bit grey, which
  the pixel cap refuses from the header at that size (0 of 19,200 cases spent
  over 4 MiB). The keys now pick RGBA8, one plain and one Adam7. 40 cases spend
  over 4 MiB, every one refused at the inflate (`INFLATE` 1,650 → 1,690).
- The self-check's 4096×4096 case now asserts the refusal comes **from the
  inflate**, not from the header.
- The PNG harness's peak RSS is 123 MB (was 6.5 MB), below the GIF harness's
  207 MB.

### Process — benchmarks recorded for 1.2.1

`bench-history.csv` gained 17 rows stamped `b0e860c` (1.2.1). Their geomean is
1.008× the last recorded set (1.1.3), which is within noise. The PNG rows are
1–3 % slower.

### Numbers

**3,992 assertions across 14 suites** (3,980 at 1.2.1), **11,649,080 fuzz
assertions** under `--poison` (unchanged; 56 s), and the consumer-shape leg's
3,992 again — 0 failures throughout.

## [1.2.1] - 2026-10-28 — cyrius 6.7.18, sankoch 2.8.9

⛔ **No decode code changed, and nothing frozen moved.** `dist/chitra.cyr` differs
from 1.2.0 only in its two version lines and one corrected comment. A 32-file generated corpus decodes
byte-identically on 6.7.18 + sankoch 2.8.9 and on 1.2.0's 6.7.12 + 2.8.7. It covers
PNG grey 1/4/8/16, palette 4/8, grey+alpha, RGB and RGBA at 8 and 16, and Adam7;
JPEG 4:2:0 / 4:2:2 / 4:4:4, grey, `cjpeg -rgb`, restart intervals, optimized
tables, plus the progressive and quality-5 refusals; BMP 1/4/8 bpp, RLE8, 565, 24
and 32 bpp; GIF, 2-colour and interlaced.

### Changed — cyrius pin `6.7.12` → `6.7.18`

`lib/` re-resolved from clean: the same 26-file closure, with 18 stdlib hashes in
`cyrius.lock` updated. Nothing in the 6.7.13–6.7.18 migration notes reaches
chitra's code: struct values, multi-value returns, generics, receives and vector
values are features chitra does not use, and lint, fmt and vet stay clean.
6.7.17's refusal of a statement that is only a value builtin (`load8(p);`) matches
nothing in the tree. `build/chitra_smoke` is 352,008 → 352,024 B, or 36,616 →
36,632 B with `CYRIUS_DCE=1`. The stdlib `sankoch.cyr` is 2.8.9 from 6.7.17, so
`make consumer-shape` now runs the same sankoch as chitra's own profile.

### Changed — sankoch `2.8.7` → `2.8.9` (`zlib` profile)

2.8.8 is a toolchain bump and nothing else. 2.8.9 moves batch inflate's 32-byte
bit reader from the bump allocator onto the codec's stack. ⭐ So a warm PNG decode
now allocates **nothing** in sankoch, and every PNG decode keeps 32 B less of the
arena for the life of the process. sankoch reports no output change (its 47 SIZE
rows are identical), and the corpus above shows none here. The vendored
`lib/sankoch-zlib.cyr` is byte-identical to the 2.8.9 tag's
`dist/sankoch-zlib.cyr`. The arena canary (`_sankoch_arena_guard`) is still in
it, and `alloc_reset.tcyr` passes.
⚠ **The lock had to be regenerated from clean.** `cyrius deps` over the 1.2.0 lock
kept sankoch@2.8.7's commit line beside the new 2.8.9 one ("fail-closed; delete
cyrius.lock to re-pin"). It was rebuilt with `rm cyrius.lock && cyrius deps`: one
commit pin, `cyrius deps --locked` clean, `--verify` 26/26.

### Fixed — png-2 re-aimed, because the allocation it injected into is gone

`png.tcyr`'s png-2 cell (1.1.1) proves that a failed allocation inside
`zlib_decompress` is `CHITRA_ERR_OOM`, not `CHITRA_ERR_INFLATE`. It injected the
failure at sankoch's per-call bit reader, so under 2.8.9 it failed "the injection
missed" — exactly as its header said a future sankoch would make it fail. Now
it:
- first pins that a warm decode with the injection armed succeeds and leaves it
  armed, so a warm decode makes no sankoch allocation;
- clears sankoch's decode tables with sankoch's own arena-reset hook,
  `_huffman_reset_tables`, leaving the CRC table warm;
- injects at the table rebuild, checks the decode refuses as `CHITRA_ERR_OOM`, and
  checks that the next decode rebuilds the tables.

⚠ **Mutation-checked again**: with the mapping at `src/png_filter.cyr:751`
disabled, the cell fails `got 5, expected 6`, as it did at 1.1.1. `png.tcyr` goes
600 → 602 assertions.

The docs that described the per-call allocation are corrected: SECURITY.md,
CLAUDE.md's PNG rule 12, the comment above that mapping, and
[ADR 0008](docs/adr/0008-byte-budget-as-shipped.md), amended. 0008's exclusion of
sankoch's allocations stays, because a consumer's own, older sankoch wins
(closest-wins). The getting-started guide's toolchain → stdlib-sankoch mapping
gains 6.7.17 → 2.8.9.

### Numbers

**3,980 assertions across 14 suites** (3,978 at 1.2.0), **11,649,080 fuzz
assertions** under `--poison` (unchanged, 56 s), and the consumer-shape leg's
3,980 again — 0 failures throughout.

## [1.2.0] - 2026-10-15 — the public prefix is the promise

⛔ **Nothing frozen changed** — the 29 names, both record layouts and every
`ChitraErrCode` value are as at 1.0.0. Decode output is byte-identical to 1.1.4.
A minor rather than a patch because 46 names that had been visible in the bundle
since 0.x go away; none was ever covered by the 1.0 promise, and no consumer —
mabda, kii, jalwa, aethersafha, crab — calls any of them.

### Changed — the 46 internal `chitra_*` functions are now `_chitra_*`

The bundle is a strip-concatenation, so every function in it is callable. At the
1.0.0 freeze the 45 internal ones that carried the *public* `chitra_` prefix were
listed in an INTERNAL_NAMES block of `public-surface.md` rather than renamed
(ADR 0010 § 4: "a non-breaking change by construction … can happen in any later
release"); `chitra_jpeg_frame_saw_jfif` joined them in 1.0.3. They are renamed now:
the parsed-PNG `chitra_raw_*` accessors, `chitra_png_parse_raw`,
`chitra_png_color_to_rgba8`, `chitra_png_color_channels`, `chitra_bmp_hdr_*`,
`chitra_jpeg_scan_markers`, and the `chitra_jpeg_frame_*` / `chitra_jpeg_scan_*`
accessors — 233 mechanical replacements across `src/`, five suites, the fuzz and
bench harnesses, plus the live docs that name them (released CHANGELOG entries
and dated audits keep the names they were written with).

⇒ With 1.1.2 (globals) and 1.1.3 (helpers), **every name chitra puts in a
consumer's program is now either one of the 29 frozen `chitra_*` functions, a
public `CHITRA_*` constant, or internal by name (`_chitra_*` / `_CHITRA_*`).**

### Changed — `check-surface.sh`: one equality instead of a classification

`public-surface.md` drops the INTERNAL_NAMES block; the gate now requires the
bundle's `chitra_*` functions to be **exactly** the FROZEN names. Through 1.1.4 it
compared the bundle with the *union* of FROZEN and INTERNAL_NAMES, so which list
a name sat in — and therefore whether it was promised — was enforced by review
alone. Now a new public-prefixed name cannot appear without being frozen, which
is a decision. Proven both ways: a probe `chitra_probe_internal` in the bundle
fails it ("not frozen — … rename it `_chitra_*` if it is internal"), and a frozen
name renamed away fails it ("a breaking change").
It reports **29 `chitra_*` functions, all 29 frozen**; 37 enum members named and
pinned; 146 globals and 171 functions, all chitra-prefixed.

### Documentation

- ADR 0010 § 4 amended: done.
- **`roadmap.md` cleaned of completed work**: the 1.1.x section's history of what
  earlier patches closed, and the rename item itself, are gone. The sizing rules
  now say that renaming or removing *non-frozen* names is minor-sized, which is
  this release; "PNG past 16 MiB inflated" moves from 1.2.0 to **1.3.0**.

### Numbers

**3,978 assertions across 14 suites**, the consumer-shape leg's 3,978, and
**11,649,080 fuzz assertions** under `--poison` — 0 failures. The 53-file
reference corpus decodes byte-identically to 1.1.4.

## [1.1.4] - 2026-10-15 — CI builds chitra the way most consumers link it

⛔ **No decode code changed.** The 53-file reference corpus decodes
byte-identically to 1.1.3, across the compiler change. Nothing frozen moved.

### Changed — cyrius pin `6.7.9` → `6.7.12`, chosen for its stdlib

`lib/` re-resolved from clean: the same 26-file closure, sankoch still the 2.8.7
`zlib` profile, 12 stdlib hashes in `cyrius.lock` updated. Nothing in 6.7.10–6.7.12
reaches chitra's code — all 14 suites pass unchanged, `dist/` is byte-identical,
and the CI build of `build/chitra_smoke` is unchanged at 36,616 B (352,008 B
without DCE, +4 KB of stdlib).
⭐ **The reason for the bump**: 6.7.12's stdlib `sankoch.cyr` is **2.8.7**, at the
2.8.6 floor the consumer docs promise. 6.7.9's was 2.8.3, below it. That is what
makes the next item possible without hardcoding a toolchain in CI.

### Added — `make consumer-shape`: every suite, linked the way kii / mabda / aethersafha link it

Three of chitra's five consumers link the stdlib `"sankoch"` leaf — the full
bundle from their toolchain — instead of chitra's `[deps.sankoch]` `zlib`
profile, and closest-wins makes theirs the one that runs. That shape was tested
nowhere (audit 2026-10-15, C-26). `scripts/consumer-shape.sh` builds a temporary
copy of the tree in exactly that shape — `"sankoch"` in `[deps].stdlib`, no
`[deps.sankoch]`, `src/lib.cyr` including `lib/sankoch.cyr` — on chitra's **own**
pin, and runs every suite. The verdict is behavioural: png.tcyr's png-3 cells feed
streams only sankoch ≥ 2.8.6 refuses. It never touches the working tree, fails
closed if any rewrite does not apply, and fails if no assertion ran.

- On 6.7.12: **14 suites, 3,978 assertions**, all pass with stdlib sankoch 2.8.7.
- ⚠ **Proven to fire**: on a copy pinned back to 6.7.9 it reports "stdlib sankoch
  2.8.3" and fails at exactly the png-3 floor cells.
- Runs in CI after the test step, and in `make test-all`.

### Added — fuzzing reaches the last three paths it never did

1.1.1's C-8 gave every harness a fixture per structurally distinct path, and
named three still out of reach. Each is now driven by its own mode, self-checked,
and proven reached by an exit-on-entry probe (the current harness fails with it,
the 1.1.3 harness passed — and still fails when the probe exits only after 500
hits, so the mutation mode reaches it, not just the self-check):

- **PNG's unknown-critical-chunk abort** (`fuzz_png` mode 9, 44,000 cases):
  rewrites a chunk's type, or inserts a new chunk, with the CRC repaired — random
  flips can never get past the CRC. Critical and ancillary types alternate, so
  § 5.4's "unknown ancillary is skipped" is exercised too: 18,503 refused as
  `UNSUPPORTED`, 18,602 decoded.
- **`CHITRA_ERR_INFLATE_LIMIT`** (`fuzz_png` mode 10, 19,200 cases): IHDR
  geometry written against real zlib payloads across every spec-legal colour
  type and depth, interlaced and not, aimed at the limit window and both of its
  edges: 5,285 `INFLATE_LIMIT`, 12,265 `DIMENSIONS` (bombs, pixel caps), 1,650
  size mismatches.
- **BMP's exact RLE amplification cap** (`fuzz_bmp` mode 9, 24,000 cases):
  RLE8/RLE4 streams that end early behind trailing padding, sized to land on each
  side of both the pre-gate (file length) and the exact cap (bytes consumed):
  every targeted case matched its predicted outcome.

`make fuzz` (poisoned): **11,649,080 assertions**, 0 failures (11,185,700 at
1.1.3), 57 s, every harness's peak RSS ≤ 207 MB.

### Process — the benchmark history resumed

`bench-history.csv` gained 17 rows for 1.1.3, stamped `f28d32f` — the first since
1.0.0. CLAUDE.md's closeout already called for one per release; the roadmap item
that tracked the gap is gone.

### Numbers

**3,978 assertions across 14 suites**, **11,649,080 fuzz assertions** under
`--poison`, and the consumer-shape leg's 3,978 again — 0 failures throughout.

## [1.1.3] - 2026-10-15 — a consumer's functions can no longer replace chitra's

The function half of 1.1.2's namespace repair, and the item 1.1.2 left first on
the roadmap. ⛔ **Nothing frozen changed** — the 29 frozen names and the 46
classified internal `chitra_*` names are untouched; only helpers that were never
part of any surface were renamed. Decode output is byte-identical to 1.1.2.

### Fixed — 84 internal functions had no chitra prefix

`dist/chitra.cyr` puts every top-level `fn` in `src/` into the consumer's
program, and 84 of them — `_jpeg_*` (44), `_bmp_*` (11), `_cur_*` (10), `_gif_*`
(7), `_chunk_*` (6), `_adam7_*` (5) and `_png_*` (1) — carried no prefix. A
consumer function of the same name **replaced** chitra's: the compiler links the
later definition and says only "duplicate fn … last definition wins". Measured on
1.1.2, a consumer `_jpeg_descale` made a JPEG decode to different pixels.

**Repair**: every one is now `_chitra_*` — 579 replacements across `src/`, five
suites, two fuzz harnesses and the bench harness, purely mechanical (every line
still inside lint's 120 columns). `build/chitra_smoke` is byte-for-byte the same
size (347,912 B). The live docs that name these helpers follow (CLAUDE.md,
SECURITY.md, state.md, ADRs 0002/0004/0006/0008, architecture/003/004 and
others — 108 citations, all still resolving: `check-anchors.sh` reports 96, 0
suspicious). Released CHANGELOG entries and dated audits keep the names they
were written with. No consumer calls any of these helpers.

### Changed — `tests/tcyr/namespace.tcyr` (22 → 29) and the prefix gate

- **The consumer now has functions too**: one for every old helper name, with
  chitra's exact arity, each returning 7. The suite asserts all four formats
  still decode to the reference sums, and that one function per family still
  answers the *consumer's* 7. ⚠ **Checked against the 1.1.2 sources**: 84
  "duplicate fn" warnings, PNG and JPEG decodes fail, and the suite dies with
  SIGSEGV. On 1.1.3: 29/29, and zero duplicate warnings.
- **`check-surface.sh`** now fails on any top-level `fn` without a `chitra_` /
  `_chitra_` prefix as well as any such `var`, and names it. Proven with a probe
  `fn _probe_helper` in the bundle. It reports **146 globals and 171 functions,
  all chitra-prefixed**. ⇒ The bundle's whole namespace is now chitra's, and
  gated.

### Numbers

**3,978 assertions across 14 suites** (3,971 + 7) and **11,185,700 fuzz
assertions** under `--poison` (unchanged — a pure rename moves no case), 0
failures. The 53-file reference corpus decodes byte-identically to 1.1.2.
`dist/chitra.cyr` 339,306 B.

## [1.1.2] - 2026-10-15 — a consumer's globals can no longer reach inside chitra

Closes **cc-13**, the one confirmed finding the 1.1.1 P(-1) sweep deferred
([audit § 6](docs/audit/2026-10-15-audit.md)). ⛔ **Nothing frozen changed** —
no function was renamed, and the record offsets' *values* are what the 1.0.0
promise covers, not the variables that hold them. Decode output is
byte-identical to 1.1.1.

### Fixed — 128 bundle globals had no chitra prefix

`dist/chitra.cyr` is a strip-concatenation, so every top-level `var` in `src/`
becomes a global in the **consumer's** program. 128 of them carried no prefix —
`RAW_*`, `CUR_*`, `IMAGE_*_OFFSET`, `HT_*`, `BR_*`, `JF_*`, `BH_*`, `LZ_*`, the
IDCT `FIX_*` constants, the BMP/GIF header constants and `_jpeg_zz_*` (three more
than the audit's 125: 1.1.1 added `BR_RSTNEXT`, `BR_DAMAGED` and `JF_DQT16`).

The audit rated it LOW because no consumer collides today. Measured before the
fix, it was worse than a name clash: a consumer that declared its own global of
one of those names **after** linking chitra — or merely assigned one — rewrote
the value chitra decodes with. With the value 0, `CUR_POS_OFFSET` made the JPEG
and PNG decoders **SIGSEGV**, `LZ_BIT` made the GIF decoder SIGSEGV, and
`HT_SIZE` broke every JPEG. A declaration earned only a "duplicate symbol"
warning; an assignment earned nothing. (A declaration *before* the include was
harmless — chitra's own initialiser re-ran — which is why it read as cosmetic.)

**Repair**: every one is now `_CHITRA_*` (constants) or `_chitra_*`
(`_chitra_jpeg_zz_*`) — 590 replacements across `src/` and four suites, purely
mechanical. Seven one-line internal accessors in `jpeg_markers.cyr` were reflowed
to stay inside lint's 120 columns. `build/chitra_smoke` is byte-for-byte the same
size (347,912 B). The live docs that cite these names (CLAUDE.md, ADRs 0006 and
0008, architecture/004) follow; released CHANGELOG entries and dated audits keep
the names they were written with. kii mentions `IMAGE_SEEN_IEND_OFFSET` only in a
comment; no consumer references any of the names in code.

### Added — `tests/tcyr/namespace.tcyr` (22 assertions), and a gate

- **The suite is the consumer.** It declares 127 of the pre-1.1.2 names *after*
  `src/lib.cyr`, each set to 3 (a misaligned offset, a nonsense size, a corrupt
  IDCT constant), decodes a 7×5 PNG, JPEG (4:2:0 with a restart interval), RLE8
  BMP and interlaced GIF, and checks every pixel sum against ImageMagick /
  `djpeg -nosmooth`. Then it checks the consumer's globals still read 3 —
  chitra neither reads nor writes them. ⚠ **Checked against the 1.1.1 sources:
  all four decodes fail.** The 128th name, `_jpeg_zz_tbl`, was an array, and
  redeclaring it as a scalar is a hard compile error — loud, never the hazard.
- **`check-surface.sh`** (run by `make lint` and CI) now fails on any top-level
  `var` in the bundle without a `_chitra_` / `_CHITRA_` / `CHITRA_` prefix, and
  names it. Proven: a probe `var HT_SIZE_PROBE` in the bundle fails it with
  exactly that message. It reports **146 globals, all chitra-prefixed**.

### Not in this release

⚠ **The same class exists for functions.** 84 internal helpers (`_jpeg_*`,
`_bmp_*`, `_cur_*`, `_gif_*`, `_chunk_*`, `_adam7_*`, `_png_*`) carry no chitra
prefix, and a consumer function of the same name **replaces** chitra's: measured,
a consumer `_jpeg_descale` made a JPEG decode to different pixels with only a
"duplicate fn … last definition wins" warning. Outside cc-13's scope; it is the
next 1.1.x item on the roadmap.

### Numbers

**3,971 assertions across 14 suites** (3,949 + the new 22) and **11,185,700
fuzz assertions** under `--poison` (unchanged from 1.1.1 — a pure rename moves no
case), 0 failures. The 53-file reference corpus decodes byte-identically to
1.1.1, refusal codes included. `dist/chitra.cyr` 336,016 B.

## [1.1.1] - 2026-10-15 — a P(-1) sweep after the dependency boundary moved

The sixth security audit: [`docs/audit/2026-10-15-audit.md`](docs/audit/2026-10-15-audit.md).
Five lenses — PNG and the sankoch boundary, JPEG, BMP + GIF, cross-cutting, and
the gate stack — each finding put to an independent verifier whose job was to
refute it by reproduction. **65 filed, 57 confirmed, 8 refuted**, about 40
distinct defects: 5 HIGH, 10 MEDIUM, the rest LOW, **no CRITICAL**. Every repair
carries a regression test checked to fail against the pre-repair code.

⛔ **Nothing frozen changed** — the 29 names, both record layouts and every
`ChitraErrCode` value are as at 1.0.0, and the frozen values are now pinned by a
test (C-9). ⚠ Several outputs and error codes *did* change, every one toward the
reference decoders; the audit's § 5 lists them, and two land in kii's error
mapping.

### Fixed — JPEG colour space could be overridden without an error (HIGH)

- **C-1** · A 5–13-byte `JFIF\0` APP0 counted as JFIF and overrode an Adobe RGB
  file's declared colour space: every colour byte wrong, `source_color_type`
  0x103. libjpeg requires a 14-byte payload; so does chitra now.
- **C-2** · APP0/APP14 between scans re-decided the colour space *after* the
  scans had decoded. libjpeg fixes it at the first SOS; so does chitra now.

Both are 1.0.3's B-2 class (crafted bytes, whole-image colour error, a false
`source_color_type`), and both are now byte-identical to `djpeg -nosmooth`.

### Fixed — guards held by no test (HIGH / MEDIUM)

- **C-3** · Out-of-bounds guards in GIF (frame rect, palette index, LZW code,
  dictionary ceiling), BMP (palette span, both RLE `y >= h` write bounds, delta,
  absolute-mode `row_cap`), JPEG (DHT Σ ≤ 256, DQT `Tq`, coefficient index) and
  PNG (sub-byte palette index) could each be deleted with every suite and every
  fuzz harness green — the bump arena absorbs the overrun.
- **C-6** · A mutation sweep of 171 guards left **106** unnoticed. Every
  non-equivalent survivor now has a cell; the equivalent ones are documented as
  such in the code. **Erratum**: the 2026-08-24 audit's claim that A-5 (GCE
  revocation) and A-6 (GCE block size) carried regression tests was false — no
  test for either ever existed. Both have one now.

### Fixed — refusals that cost more than they should

- **C-4** (MEDIUM) · JPEG GATE 2 fired only after every plane was allocated, so
  4,200 bytes of APP1 padding bought 1.0.3's B-3 refusal back: a 16,658-byte file
  spent **50,354,832 B**. An allocation-free structural pre-pass now runs it
  before any plane: **22,160 B**, single- and multi-scan.
- **C-10** · PNG colour type 3 without PLTE, or a wrong-length tRNS:
  71–100 MB → **120 B**.
- **C-11** · An empty DQT/DHT triggered the full table allocation:
  22,160 B → **400 B**.
- **C-12** · An out-of-range GIF palette index: 67,109,120 B → **256 B**.

### Fixed — refusals that named the wrong cause

- **C-5** (MEDIUM) · Every `cjpeg` file at quality ≤ 23 (16-bit DQT under SOF1)
  was refused as `JPEG_DQT`, "bad quant table". The frame's mode now decides:
  SOF1 → `JPEG_MODE` (22), SOF2 → `JPEG_PROGRESSIVE` (19), SOF9 →
  `JPEG_ARITHMETIC` (20). A 16-bit table in a SOF0 frame is still `JPEG_DQT`.
- **C-13** · sankoch's `ERR_OOM` from `zlib_decompress` was reported as
  `CHITRA_ERR_INFLATE` — "corrupt stream" — for a valid PNG under memory
  pressure. Now `CHITRA_ERR_OOM`.
- **C-14** · A second IHDR: `UNSUPPORTED` → `BAD_CHUNK`.
- **C-15** · The Adobe APP14 transform is judged at the first SOS, not at parse
  time: grey and JFIF frames ignore it, YCCK gets `JPEG_COMPONENTS` (23).
- **C-16** · JPEG truncation reports `TRUNCATED` instead of `SOS` / `MARKER`.
- **C-17** · JPG/DHP/EXP and `0xF0–0xFD` segments were *skipped* (a file with
  `FF C8` decoded); they refuse as `JPEG_MODE`. SOS before SOF → `JPEG_MARKER`.
- **C-18** · `chitra_err_name(CHITRA_ERR_SIGNATURE)` read "bad PNG signature"
  for every format; it reads "unrecognised image signature". Names are not
  frozen — match on codes.
- **C-19** · OS/2 2.x BMP with compression ≥ 3 → `BMP_COMPRESSION`.

### Fixed — output, toward the references

- **C-20** · Out-of-sequence RSTn and unconsumed entropy bytes before EOI now
  report `seen_iend` = 0. ⚠ Stricter than djpeg, which is silent about up to ~6
  trailing bytes; every real-encoder file checked (ffmpeg, ImageMagick, `cjpeg`)
  still reports 1.
- **C-21** · A truncated restart-interval JPEG decodes partially with
  `seen_iend` = 0 (it was refused), as one without DRI always did.
- **C-22** · Components within one scan must appear in frame order (T.81 §
  B.2.3), as djpeg and ImageMagick enforce. ⚠ **Correction to 0.8.0**: the
  in-code reason for not checking it — "libjpeg writes such scans" — was false.
- **C-23** · `bfOffBits = 0` BMPs at 16/24/32 bpp read their colour table as
  pixels; the table is skipped.
- **C-24** · BMP channels wider than 8 bits scale with ImageMagick's mapping (they
  were ±1). The verifier's § 13.13 formula was rejected: it moved samples away
  from the reference.
- **C-25** · An End-less GIF whose final padding fills a code now decodes.

### Changed — the gate stack

- **C-7** · `make fuzz` runs every harness under **`--poison`** (allocator
  redzones) and is exactly what CI runs. Proven: a neutered GIF frame-rect guard
  passed plain fuzzing and fails `make fuzz`.
- **C-8** · Every fuzz harness has a fixture for each structurally distinct path
  it claimed to drive and never reached (Adam7, palettes, sub-byte, 16-bit and
  tRNS PNG; restart-interval and RGB JPEG; RLE4 BMP; a GIF that fills its
  dictionary), each proven reached by an exit-on-entry probe. A budget mode
  exercises `chitra_image_decode_budget` (C-33), which no harness called.
- ⭐ **Fuzz memory: JPEG peak RSS 16.3 GB → 54 MB**, GIF 8.7 GB → 207 MB. The
  arena never frees between cases, and a 16 GB CI runner was one fixture away
  from running out. Each harness now resets the arena every 1,024 cases, after
  sweeping the poison redzones. Assertion counts unchanged.
- **C-9** · All 37 `ChitraErrCode` values pinned literally; `check-surface.sh`
  also fails on an unnamed or unpinned enum member.
- **C-27** · Both lint loops fail on lint's own exit status (a file that did not
  compile passed as clean), and CI compiles the bench harness (`make
  bench-build`, also in `test-all`).
- **C-28** · CI and release run `cyrius deps --locked` and fail if resolution
  rewrites `cyrius.lock` — a deleted or stale lock used to go green.
- **C-29** · `version-check.sh` fails closed on the README and also checks
  `state.md`'s `chitra_version()` claims.
- **C-31** · All 13 lint deferral notes reworded (none silenced), and
  **`--strict-deferrals` is on**. On 6.7.9 the flag works in either argument
  position; the 6.6.2 ordering trap is gone.
- **C-36** · `check-anchors.sh` flags citations that land on a comment-only line
  or away from the identifier they name, and exits 1. CHANGELOG.md is excluded
  alongside `docs/audit/`: a released entry is never edited.

### Documentation

- **The sankoch floor (C-26)**: chitra pins sankoch 2.8.7, but a consumer's own
  bundle wins, and below **2.8.6** inflate accepts stream classes zlib refuses.
  The getting-started guide and SECURITY.md state the floor and the toolchain
  mapping (stdlib sankoch is 2.8.7 from cyrius 6.7.11; 6.7.6–6.7.10 ship 2.8.3).
  ⚠ **Correction to 1.1.0**: its claims that PNG refuses what zlib refuses and is
  22–75 % faster hold only when the program links sankoch ≥ 2.8.6 — for kii,
  mabda and aethersafha on 6.7.9 they do not.
- **Corrections to figures in released entries**, recorded here rather than
  back-dated: the BMP byte-budget refusal costs **128 B**, not 144 (since 0.5.2);
  the bundle exports **75** names, 46 internal (since 1.0.3); and the GIF
  amplification cap admits **16,384 pixels per LZW byte** — a **1 KB** floor for a
  4096² frame and ~11× headroom over ImageMagick's own solid GIF, not the 4 KB and
  3.2× 0.5.3 stated (the code was right; the units in the docs were not).
- CLAUDE.md's hardening checklist, SECURITY.md, ADRs 0002/0003/0004/0008 and
  architecture/004 re-anchored and updated for every behaviour above.
- **`docs/development/roadmap.md` is forward-only** — shipped work is this file's,
  not the roadmap's. The release table and the v1.0 criteria are gone (398 → ~260
  lines); what remains is sequenced as 1.1.x maintenance, 1.2.0 (PNG past 16 MiB
  inflated), unscheduled 1.x candidates, a list of what would need a major, the
  lessons carried forward and the durable out-of-scope guards. It had two errors
  of its own, both corrected: appending a `ChitraImage` field is additive (the
  record is append-only), not a major; and fancy chroma upsampling was listed
  both as a candidate and as out of scope.

### Deferred

- **cc-13** — 125 unprefixed bundle globals (`IMAGE_*_OFFSET`, `HT_SIZE`, …) that a
  consumer's same-named global would silently override. Confirmed, LOW, no
  collision in any consumer today; a 125-name rename is its own patch (roadmap
  1.1.x).

### Numbers

**3,949 assertions across 13 suites** (3,086 at 1.1.0) and **11,185,700 fuzz
assertions** under `--poison` (10,732,113 at 1.1.0, unpoisoned), 0 failures. The
53-file reference corpus decodes byte-identically to 1.1.0 except `jpg_q5.jpg`,
whose refusal code is now `JPEG_MODE`. `build/chitra_smoke` 347,912 B (36,616 B
with DCE); `dist/chitra.cyr` 331,215 B.

## [1.1.0] - 2026-10-15 — chitra links sankoch's `zlib` profile, not all of sankoch

⛔ **No decode code changed and no name moved.** `scripts/check-surface.sh` reports **75 exports,
29 frozen**; the bundle differs from 1.0.4's by the stamp, `chitra_version()` (→ **10100**) and its
`Requires` header. A minor rather than a patch because **how chitra gets sankoch changed**, and that
is something every consumer's dependency resolution sees.

### Changed — sankoch comes from `[deps.sankoch]`, `zlib` profile, tag `2.8.7`

chitra calls two sankoch functions — `zlib_decompress` and `crc32` (plus `crc32_init_table`) — and
through 1.0.4 linked the **full** stdlib bundle for them: every codec sankoch has (gzip, xz, bzip2,
zstd, brotli, LZ4, tar, zip) and the `thread` leaf for its old lock. sankoch publishes a `zlib`
profile carrying exactly the RFC 1950/1951 closure (inflate + deflate + CRC-32 + Adler-32) and
nothing else, and chitra now links that:

```toml
[deps.sankoch]
git = "https://github.com/MacCracken/sankoch.git"
tag = "2.8.7"
modules = ["dist/sankoch-zlib.cyr"]
```

`sankoch` and `thread` leave `[deps].stdlib` (10 → **8** leaves); `src/lib.cyr` includes
`lib/sankoch-zlib.cyr` in place of `lib/thread.cyr` + `lib/sankoch.cyr`. The profile brings its own
`alloc` / `atomic` / `sync` — the API lock is a BSS cell since sankoch 2.8.6, so `thread` is not
needed at all. Every symbol `src/`, the fuzz harness and the bench use (`zlib_compress` included) is
in the profile. CI's closure goes **35 → 26** files.

| | 1.0.4 (6.6.20, full bundle) | **1.1.0** (6.7.9, `zlib` profile) |
|---|---:|---:|
| `build/chitra_smoke`, DCE off | 803,448 | **343,776** |
| `build/chitra_smoke`, `CYRIUS_DCE=1` (CI) | 184,952 | **36,576** |
| `dist/chitra.deps` leaves | 3 | **1** (`string`) |

### Corrected — the 1.0.4 entry blamed sankoch for chitra's size

1.0.4's *Size* paragraph called the smoke binary's growth (44,296 → 184,952 B under DCE) "an
upstream matter". **It was not.** sankoch growing as it adds codecs is sankoch working as intended;
chitra linking every one of those codecs to call `zlib_decompress` and `crc32` was chitra's choice,
and this release reverses it. The 1.0.4 entry is left as released — a shipped entry is a historical
record — and corrected here.

### Changed — what a consumer links

⭐ **The bundle no longer pulls a sankoch in itself.** `dist/chitra.deps` is just `string`, and
sankoch reaches a consumer through chitra's own `[deps.sankoch]`, which `cyrius deps` resolves
transitively — **closest-wins**, so a consumer that has already chosen a sankoch keeps it. That
matters because sankoch's rule is **one bundle per program** (profiles are closures, not layers; two
in one program leave one bundle's tables alive across `alloc_reset()`). Proved against all three
shapes chitra's five consumers use, each decoding a PNG and running 200 decode + `alloc_reset()`
cycles, each linking exactly one sankoch:

| consumer shape | example | sankoch it gets | bytes (6.7.9) |
|---|---|---|---:|
| no sankoch of its own | crab | chitra's `sankoch-zlib.cyr` (transitive) | **280,112** (1.0.3: 811,544) |
| stdlib `"sankoch"` leaf | kii, mabda, aethersafha | its own full `sankoch.cyr` — the stdlib leaf wins; the profile is not vendored | 815,672 |
| its own `[deps.sankoch]` | jalwa | its own bundle — closest-wins | 827,440 |

The no-sankoch consumer resolves **18** stdlib files instead of 36, and with `CYRIUS_DCE=1` links
**99,888 B** instead of 246,296. ⚠ Consumers that link the full sankoch for their own reasons keep
paying for it — that is their choice, and chitra no longer makes it for them.

**Real downstream check**: a scratch copy of kii (same 6.7.9 pin, stdlib `sankoch`) built against
this tree with no other change — **all 5 suites (599 assertions) and its 1,000,000-iteration
decode + `alloc_reset()` fuzz pass**.

### Changed — cyrius pin `6.6.20` → `6.7.9`, `lib/` re-vendored

113 `.cyr` files, `diff -rq`-identical to the 6.7.9 snapshot; **67** differ from 6.6.20's, none
added or removed. The snapshot's own `sankoch.cyr` (2.8.3) is still vendored by
`cyrius lib sync --full` but is no longer linked.

### Changed — `cyrius.lock` is the 26-file closure, with sankoch commit-pinned

Regenerated from a closure-only `lib/`: 26 file hashes plus the `sankoch` 2.8.7 commit pin. ⚠ A
`cyrius lib sync --full` over an existing lock rewrites it to every vendored file, so regenerate the
lock from a clean `lib/` first and full-sync after (`state.md` § Toolchain has the order).

### Verification

- **3,086 assertions across 13 suites**, including the B-1 CRC-table OOM test, whose
  `crc32_table` pin confirms the table is still sankoch's first fault-injectable allocation at
  2.8.7; **10,732,113 fuzz assertions** across 4 harnesses; lint / fmt / vet / surface clean; 90
  anchors, 0 suspicious.
- **53-file corpus: 53/53 byte-identical to 1.0.3 on 6.6.2**, refusals included, so the oracle
  results recorded under 1.0.4 carry over unchanged (exact against `djpeg -nosmooth` /
  ImageMagick bar the documented BMP 565/555 bit-replication cells, where ffmpeg is exact).
- **Benchmarks — PNG decode is substantially faster, and the attribution is measured, not
  assumed**: the six PNG rows drop **22–75 %** against 1.0.3 on 6.6.2 (`png_gray8_256`
  10.13 → 2.53 ms, `png_palette8_256` 10.22 → 2.62 ms, `png_rgb8_256` 6.60 → 3.44 ms,
  `png_rgba8_adam7_256` 8.44 → 6.60 ms), while JPEG, BMP and GIF — which never touch sankoch —
  stay within ±3 %. sankoch 2.8.5 added a PCLMULQDQ CRC-32 fold and 2.8.6 replaced the slow-path
  Huffman decode; chitra's code did not change. The two fixed-cost rows moved +2–4 µs.
- ⚠ sankoch 2.8.6 also made inflate **reject five stream classes zlib rejects** (Kraft
  over-subscription and incompleteness, `hdist` 31/32). A PNG carrying such a stream now refuses
  with `CHITRA_ERR_INFLATE` where it may previously have decoded — a narrowing toward the reference,
  in sankoch, not chitra.

### Not in this release

⛔ sankoch's 16 MiB `DECOMPRESS_MAX_OUTPUT` is unchanged at 2.8.7, so `CHITRA_ERR_INFLATE_LIMIT`
stands. ⛔ Downstream pins are not bumped — that follows the tag. `make bench-record` is not run:
it stamps rows with `HEAD`, which is still the 1.0.3 commit until this is committed.

## [1.0.4] - 2026-10-15 — cyrius 6.6.20, and consumers stop linking what chitra never calls

⛔ **No decode code changed.** `git diff dist/chitra.cyr` against 1.0.3 is the header stamp, the
`chitra_version()` literal (→ **10004**), and a five-line `Requires` block the new `cyrius distlib`
writes (below). `scripts/check-surface.sh` reports **75 exports, 29 frozen** — unchanged.

### Changed — cyrius pin `6.6.2` → `6.6.20`, `lib/` re-vendored

`lib/` goes **110 `.cyr` files → 113** (103 + 7 under `lib/unicode` → 106 + 7) via
`cyrius lib sync --full`, and now matches the 6.6.20 snapshot exactly (`diff -rq` clean). New:
`alloc_cx.cyr`, `poison.cyr`, `tls_hostid.cyr`. Nothing removed; **97** carried-over files differ.
**sankoch 2.7.14 → 2.8.1.** CI's `rm -rf lib && mkdir lib && cyrius deps` closure grows **32 → 35**
files.

⚠ **Size, measured, and none of it is chitra's.** `build/chitra_smoke` **597,256 → 803,448 B** with
DCE off, and **44,296 → 184,952 B** with `CYRIUS_DCE=1` (the CI build). Isolated: a program that
merely *includes* sankoch and calls nothing in it goes **37,224 → 172,336 B** under DCE between the
two toolchains, while the same program with only `string` + `alloc` is flat (8,808 → 8,840). ⇒ The
growth is sankoch 2.8.x code DCE can no longer prove dead — an upstream matter; recorded so the next
reader does not go looking for it in `src/`.

### Changed — `dist/chitra.deps` is **3** leaves, not 10

⭐ **The toolchain closed the class the 2026-08-31 issue was about.** Re-reviewed at this cut, that
issue's own method showed it still open: `src/lib.cyr` includes `assert`, `bench`, `fmt`, `io` and
`str`, which nothing in `src/` calls (nor `sankoch`, nor `thread`), and at 6.6.2 every one was in the
sidecar every consumer resolves. **6.6.20's `cyrius distlib` derives the sidecar from what the fold
references**, compile-verifies the bundle against exactly those leaves, and writes them into the
bundle head:

```
# Requires (compile-verified; the leaves of dist/chitra.deps):
include "lib/sankoch.cyr"
include "lib/alloc.cyr"
include "lib/string.cyr"
```

It is reference-derived, not include-derived: `src/lib.cyr` as shipped and a copy trimmed to five
includes produce the identical sidecar. `thread` is absent and does not need to be — sankoch's bundle
carries its own `include "lib/thread.cyr"` (2.7.14's did too).

Measured with one scratch consumer whose own `[deps].stdlib` is **empty**, decoding a 3×2 PNG:

| chitra sidecar | stdlib files resolved | bytes, DCE off | bytes, `CYRIUS_DCE=1` |
|---|---:|---:|---:|
| 1.0.3 (10 leaves) | 35 | 811,608 | 246,360 |
| **1.0.4 (3 leaves)** | **28** | **756,368** (−55,240) | **244,368** (−1,992) |

Both decode correctly. A kii-shaped consumer that also declares `sankoch` and `thread` itself links
clean with no duplicate-definition warning. The five unused includes stay in `src/lib.cyr`: removing
them would change nothing a consumer links, and its header comment — which said this list *was* the
consumer's bill — is corrected. [The issue](docs/development/issues/archived/2026-08-31-manifest-over-declares-unused-stdlib-leaves.md)
is closed with the re-review appended.

### Fixed — the B-1 regression test was pinned to sankoch's allocation order

⚠ **Not a chitra defect; a test that would have stopped proving anything.** 1.0.3's
`test_crc_table_oom_is_reported_not_dereferenced` failed the second fault-injectable sankoch
allocation (index 1), because 2.7.x armed its arena canary through `_sankoch_alloc(8)` first.
**2.8.x arms it with a plain `alloc(8)`**, so the CRC table became index 0 and index 1 landed inside
`zlib_decompress`: the decode was still refused, but as `CHITRA_ERR_INFLATE` (5), with the CRC table
built fine — the B-1 path never ran. The suite caught it only because the error code was asserted.
The test now injects at index 0 and asserts `crc32_table == 0` **before and after** the decode, so
the next reorder fails as *"the injected failure landed elsewhere"* rather than as a code mismatch
that reads like a chitra regression. **Mutation re-checked at index 0**: with the B-1 guard reverted
in a scratch copy, the suite SIGSEGVs (exit 139), exactly as 1.0.3 recorded.

### Added — `cyrius.lock`

6.6.20's `cyrius deps` writes a lock whenever `lib/` gains a file it does not cover, chitra's
included. ⚠ **The committed lock is the 35-file CI closure, not the 113-file snapshot.** The lock a
first `cyrius lib sync --full` writes covers all 113 files, and `cyrius deps --verify` against CI's
closure-only `lib/` then **fails 78 of 113** — a lock CI could never verify. The closure lock
verifies clean there (35/35) and is left untouched by a local `cyrius deps` or `cyrius build` over the
full snapshot. ⚠ Not yet gated: CI does not run `cyrius deps --verify`.

### Verification

Re-verified on 6.6.20, because a toolchain bump changes codegen and **fuzzing does not find wrong
output**:

- **53-file corpus, 1.0.3 on 6.6.2 vs 1.0.4 on 6.6.20: 53/53 byte-identical**, refusals included.
  Every spec-legal PNG depth × colour type (16-bit cells from genuinely 16-bit content, so the
  § 13.13 reduction is exercised), Adam7 twins, palette and RGB tRNS; JPEG gray / 4:4:4 / 4:2:0 /
  4:2:2 / 4:4:0 / RGB / restart-interval / q100 / three-scan 4×4,1×1,1×1 / partially-interleaved;
  BMP 1/4/8/24/32 bpp, RLE8, RGB565, RGB555; GIF incl. interlaced and transparent.
- Against the oracles — `djpeg -nosmooth` for JPEG, ImageMagick for the rest — **every cell
  byte-exact** except the documented BMP sub-8-bit case (565: 165 bytes, 555: 100 bytes, max 1,
  ImageMagick the outlier; **ffmpeg agrees byte-for-byte**). One refusal, identical on both builds:
  `cjpeg -quality 5` writes 16-bit DQT (Pq=1) under SOF1, which is outside baseline scope.
- **3,086 assertions across 13 suites** (+2, the table pin), **10,732,113 fuzz assertions** across 4
  harnesses, lint / fmt / vet / surface clean, 90 anchors with 0 suspicious, 0 failures throughout.
- Benchmarks (best of two each, same host): PNG rows **3–5 % faster**, JPEG/BMP/GIF rows within ±2 %,
  the two fixed-cost rows within a few µs. No performance claim is made on that.
- ⚠ `cyrlint` 6.6.20 reports **13** untracked deferrals where 6.6.2 reported 11 — two more false
  positives on unchanged prose (`tests/tcyr/bmp.tcyr:1319`, `tests/tcyr/jpeg_noninterleaved.tcyr:3224`).
  The gate keys on `warn` lines only and is unaffected.

### Not in this release

⛔ **sankoch's 16 MiB ceiling is still not raised** — `DECOMPRESS_MAX_OUTPUT` is `16777216` at 2.8.1,
so `CHITRA_ERR_INFLATE_LIMIT` is unchanged and chitra still calls plain `zlib_decompress`.
⛔ **The downstream pins are not bumped** — that happens after the tag lands.

## [1.0.3] - 2026-09-10 — a P-1 sweep of all four formats, and the first audit of the gate stack

The fifth security audit, and the first since the freeze:
[`docs/audit/2026-09-10-audit.md`](docs/audit/2026-09-10-audit.md). Eleven
adversarial lenses, every candidate put to **two independent skeptics with
opposing jobs** — one re-deriving the control flow from the public entry, one
constructing the malicious file byte by byte. **41 confirmed by both, 5 split,
2 refuted**, deduplicating to **19 distinct defects**, all repaired here.

⛔ **No memory-safety defect and no wrong-output defect on well-formed input.**
10.7 M fuzz assertions had already established this code does not fault easily,
so the sweep was weighted toward what fuzzing cannot see: **silently wrong
output**, and **what a refusal costs**. That weighting is what the findings are.

### Fixed — a valid PNG could kill the process

⛔⛔ **B-1 · `crc32_init_table()`'s OOM return was discarded, and the next
`crc32()` read through a NULL table.** sankoch allocates the 16 KB slice-by-8
table on first use and returns `-ERR_OOM` when the arena cannot supply it;
chitra called it as a bare statement.
⚠ **No hostile file is involved** — the trigger is arena state, so the file that
dies is the *first* PNG a memory-pressured process decodes. Reproduced with the
repo's own 77-byte 2×2 fixture: **SIGSEGV, exit 139**, where the documented
contract is `(0, *err_out = CHITRA_ERR_OOM)`. It also contradicted SECURITY.md's
"every allocation is null-checked", which is now true again.

### Fixed — a JFIF file's colour space was overridable by its component ids

⛔ **B-2 · Six edited bytes turned an ordinary `cjpeg` image into a whole-image
colour error with no error code**, while `source_color_type` returned **0x113**
and actively told the consumer the samples were RGB. Every colour byte of a
64×64 fixture came back wrong; `djpeg` and ImageMagick both decode the same bytes
correctly.
chitra never parsed **APP0**, so nothing knew a file was JFIF — and JFIF § 4.1
*defines* three components as Y/Cb/Cr. 0.6.1's correct rule that `'R','G','B'`
component ids name an RGB file therefore also applied to files that had already
answered the question.
⭐ The authority order is now **JFIF → Adobe APP14 transform → component ids →
YCbCr**, which is libjpeg's (`default_decompress_parms` tests `saw_JFIF_marker`
first). ⚠ `cjpeg -rgb` emits **no** JFIF APP0, so real RGB files still report
0x113 — pinned by its own regression cell so this cannot silently revert 0.6.1.

### Fixed — a truncated JPEG scan reported a clean close

⛔ **B-5 · Two bytes inserted mid-scan produced an image whose bottom half is
invented, with `seen_iend` = 1.** An RSTn the decoder never asked for latched in
the bit reader and every subsequent bit was fabricated as zero — but the latch
set `BR_MARKER` without `BR_EOD`. SECURITY.md is explicit that chitra does not
raise an error for a partial JPEG, so `seen_iend` is the consumer's **only**
channel, and it was asserting the opposite of the truth. `djpeg` on the same
bytes: exit 2, "premature end of data segment".
⭐ `BR_EOD` is now set at the **fabrication point** — where a bit is asked for and
none can be supplied — not at the latch. ⚠ That distinction is load-bearing: a
*legitimate* restart also latches and is then consumed with nothing fabricated,
so setting the flag at the latch would make every restart-interval JPEG report an
unclosed stream. A companion cell holds that line.

### Fixed — every RLE BMP whose width is not a multiple of 4

⛔ **B-6 · 30 of 30 files written by `magick -compress RLE` were refused**, all
of which ffmpeg and ImageMagick itself read without complaint. A BMP row is `w`
pixels of image inside a **DWORD-aligned** row and real encoders fill the
padding — a 9-pixel RLE8 row is nine 1-pixel runs then a 3-pixel run — and chitra
rejected at `x >= w`. The tree's own "ImageMagick-encoded RLE8" fixture is 8×4,
a width where the padding does not exist, which is why no cell caught it.
⭐ Samples in `[w, row_cap)` are now consumed and **discarded**; past `row_cap` is
still refused. ⚠ Padding is not image data, so this is not clipping — the
per-write bound that stops a run painting a different image than the file encodes
is intact. Measured after: **52 of 52** RLE8 and **24 of 24** RLE4 files decode
byte-identically to ImageMagick.

### Fixed — four refusal paths that allocated what they were refusing

⛔⛔ **A CAP BELONGS BEFORE THE ALLOCATION IT EXISTS TO PREVENT.** On an allocator
that never frees, a cap that fires afterwards is decoration — and the spend is
cumulative across decodes. Four findings, three formats, one shape:

- **B-3 · JPEG · 50,354,832 bytes to return `CHITRA_ERR_DIMENSIONS`** (11,848:1
  on the refusal path; ~40 such files exhaust the stdlib's 2 GiB `ALLOC_MAX`).
  GATE 2 is the honest bound but can only run after every scan decodes, by which
  point every plane is allocated. ⭐ A **GATE 0** now runs first: `total_espan`
  can never exceed `len`, which makes it **strictly weaker** than GATE 2 — it can
  only refuse what GATE 2 already refuses, so no accept/reject outcome moves.
  ⇒ **22,160 bytes** after, which is the per-frame table allocation and nothing
  else.
- **B-4 · BMP · 16,777,344 bytes per refusal from a 60-byte file** (279,622:1;
  200 decodes of the same 60 bytes reach **3.36 GB**). ⚠ The 0.5.3 audit named
  this exact defect in GIF and repaired the GIF half — the BMP half was left,
  with a source comment acknowledging the ordering. ⭐ A pre-gate on
  `len - data_off`, an upper bound on `consumed`. The exact check stays: padding
  a file raises the pre-gate's bound and only `consumed` sees through it.
  ⇒ **128 bytes** after, same error code.
- **B-7 · GIF · 69,632 bytes of LZW dictionary before a single code was read**,
  on every call, never memoized. ⭐ Sized to the stream instead, by arithmetic
  rather than heuristic: every code costs ≥ `min_code_size + 1` bits and adds at
  most one entry. ⚠ `table_cap` replaces the flat ceiling at **every** bound, not
  just the allocations — a guard one looser than its array is the exact defect
  the 0.5.3 sweep found in this file. ⇒ **69,776 → 416 bytes**; 20 differential
  cases against ImageMagick byte-exact; 1,379,514 fuzz assertions clean.

### Fixed — gates that could not fire

The eleventh lens audited the machinery that is supposed to catch everything
above, on the principle that **a gate that cannot fire is the same defect class
as a guard that cannot fire, one level up**. It was right to:

- ⛔ **B-9 · `scripts/check-surface.sh` ran nowhere.** CLAUDE.md and
  public-surface.md both say the frozen-surface gate runs on "every `make lint`"
  — and it does, but **CI re-implements the lint loop** rather than calling
  `make lint`, so the one machine that blesses a tag never ran it. At v1.0 an
  unclassified export is a compatibility promise made by accident. Now an
  explicit CI step.
- ⛔ **B-10 · An unvalidated grep extracted the toolchain pin.** A reformatted or
  missing pin line yields an **empty** `CYRIUS_VERSION`, and the installer treats
  that as "give me the latest release" — CI would go green on a toolchain nobody
  pinned. Both workflows now validate it as semver and fail loudly.
- **B-11 · CI's dist-sync gate diffed only `dist/chitra.cyr`.** `cyrius deps`
  treats `dist/chitra.deps` as authoritative for every consumer, so a stale leaf
  list could drift green. Both are diffed now.
- ⛔ **B-12 · No test could tell width from height on the four frozen `_rgba8`
  wrappers.** Every wrapper cell used a **square** fixture, so transposing the
  two stores in `chitra_png_decode_rgba8` — mabda's primary entry point — passed
  all 13 suites, all 3,035 assertions and all 10.7 M fuzz assertions with nothing
  red. Verified by doing exactly that. Non-square fixtures for all four now; the
  same mutation fails in **five** suites.
- **B-13 · `check-anchors.sh` inspected 66 of ~126 line-number claims** and
  reported "suspicious: 0", because its regex matched only citations that repeat
  the filename — the bare `:NNN` shorthand the ADRs use most was invisible,
  including anchors landing on a bare brace. Coverage 66 → **90**, which
  immediately surfaced **5 rotted anchors**, all repaired.
- **B-14 · `version-check.sh`'s manifest arm could not fire**, and its guard also
  passed a manifest that had *lost* its version key. All three arms now decided
  explicitly and proven reachable.
- **B-16 / B-17 · Two scripts' failure-reporting branches were unreachable**
  under `set -euo pipefail` — the command substitution meant to feed the
  diagnostic aborted the script first. So a red suite exited 1 with no
  indication of which suite, and `bench-csv.sh`'s two "refusing to record
  numbers" guards could never keep a failed run out of the committed series.

### Behaviour a consumer can observe

Neither touches a frozen signature, name, record offset or error code; both are
narrowings toward the reference decoders.

- **`seen_iend`** goes 1 → 0 for a JPEG whose scan carries an unexpected RSTn.
  That is the point: such files were being reported as cleanly closed.
- **`source_color_type` 0x113** is narrowed to the file set libjpeg recognises.
  The sentinel and its meaning are unchanged.
- ⭐ **B-6 widens acceptance** — files previously refused now decode. Nothing that
  decoded before decodes differently.

### Tests

**3,035 → 3,084 assertions** across 13 suites, and every repair carries a
regression test **checked to fail against the pre-repair code**.
⚠ **Four of those are COST assertions, and they have to be.** B-3, B-4 and B-7
change no verdict and no error code — only what reaching it costs. Asserting the
refusal alone would pass against both versions, which is exactly how these
defects survived four prior audits.
⚠ One test asserts its own position: B-1's cell is reachable only on a process's
first PNG decode, so it detects being moved out of first place and says so rather
than passing vacuously. It fired during this cut, when the B-12 additions landed
above it.

## [1.0.2] - 2026-09-10 — the toolchain catches up, and the `alloc_reset()` hazard arrives fixed

⛔ **No decode code changed.** `git diff dist/chitra.cyr` against the 1.0.1 bundle is **exactly two
lines** — the header stamp and the `chitra_version()` literal — so the decode source every consumer
links is byte-identical to 1.0.1's, and `scripts/check-surface.sh` still reports **74 exports, 29
frozen**. What changed is underneath: the pin, and what the pin vendors.

### Fixed — `alloc_reset()` between PNG decodes is safe again, and chitra did not fix it

⭐⭐ **This is the release's substance, and none of it is chitra's code.** Through 1.0.1 a consumer
that called the stdlib's `alloc_reset()` between PNG decodes corrupted the **next** decode:
`sankoch` memoizes `crc32_table` as a raw pointer into the bump arena, the reset rewinds the arena
underneath it, and the lazy-init guard (`crc32_table != 0`) then keeps the dangling pointer. chitra
calls `crc32_init_table()` on every PNG decode, so the next decode read its CRC table out of memory
the allocator had since handed to something else. Recorded as
[architecture/005](docs/architecture/005-alloc-reset-sankoch-hazard.md).

⭐ **The 6.6.2 snapshot vendors sankoch 2.7.14**, past the 2.7.10 arena canary. `_sankoch_arena_guard()`
runs before any memoized global is touched: the reset zeroes the span it rewinds, so an
arena-allocated magic word reads back zero, and `_sankoch_reset_tables()` drops `crc32_table`, the
nine `_huff_*` pointers and `_sankoch_mtx` together. Both memoization shapes architecture/005 names
are covered, not just the CRC table.

⚠ **Re-run, not assumed — architecture/005 says a pin bump is not by itself evidence that the
bundled copy moved.** Measured at this cut: **200,000** decode + `alloc_reset()` cycles (kii's
`fuzz_png_iter` pattern), **0** decode failures and **0** of 16 RGBA8 bytes differing from the
fresh-arena baseline on any iteration.

⚠ **Reachability proven both ways.** With `_sankoch_arena_guard()` neutered in a scratch copy — one
copy linked, since two makes the result meaningless — the documented failure returns exactly as
architecture/005 records it: `CHITRA_ERR_CRC` (7) on the first decode after the reset, and the new
suite fails **8 of its 15** assertions. A guard that cannot fire is worse than no guard; this one
fires.

⛔ **AGNOS keeps one residual, and it does not reach chitra.** `_sankoch_lock`'s copy of the guard is
compiled out under `CYRIUS_TARGET_AGNOS`, so only `crc32_init_table`'s copy fires there. chitra's PNG
path calls `crc32_init_table()` well before `zlib_decompress()`, so the covering call happens first.

⭐ Incidental, measured: 2.7.14's `crc32_init_table()` gained an early return. Before, the
`crc32_table == 0` guard covered only the **allocation** — the 16 KB slice-by-8 table was rebuilt on
every call, and chitra calls it once per PNG decode. **~9 µs per decode**, now not spent, and the
in-tree benchmark agrees: `png_rgba8_16x16_fixed_cost` **63,977 ns → 52,297 ns** (−11.7 µs), the row
built to isolate exactly this kind of per-decode overhead. ⚠ Quote the **absolute** figure, not a
percentage — the percentage is entirely a function of fixture size (it is ~83 % on a 2×2 and ~19 % on
an 8×8), so a percentage here is a property of the harness, not of chitra.

### Changed — cyrius pin `6.5.35` → `6.6.2`, `lib/` re-vendored

`lib/` goes **108 `.cyr` files → 110** (101 + 7 under `lib/unicode` → 103 + 7). New in 6.6.2:
`boxed.cyr`, `hashseed.cyr`. Nothing removed; **40** of the carried-over files differ.

⚠ **`cyrius deps` alone was not enough, and that is why the warning survived 1.0.1.** It refreshes
only the declared-leaf closure — **32 files** — leaving the rest of the vendored snapshot at 6.5.35
and the build reporting `./lib/ shadows version-pinned .../6.6.2/lib — 11 bundled lib(s) differ`
(bayan 1.5.2 → 1.5.5, ganita 1.1.4 → 1.2.4, sakshi 2.4.11 → 2.5.1, niyama 1.0.7 → 1.0.10,
sigil 3.12.9 → 3.12.16, sandhi 1.9.10 → 1.9.16, yukti 2.3.8 → 2.3.10, patra 1.13.10 → 1.14.1,
vani 1.2.2 → 1.2.4, mabda 4.1.0 → 4.1.1, yantra 1.0.3 → 1.0.4). `cyrius lib sync --full` clears it.
⇒ **Two commands populate `lib/` and they do not leave the same tree.** CI's
`rm -rf lib && mkdir lib && cyrius deps` produces the 32-file closure, which builds a byte-identical
binary; the 110-file snapshot is the local convention.

`build/chitra_smoke` **601,408 B → 597,248 B** on the new toolchain. The include chain, the
`[lib].modules` order and every guard are untouched.

⚠ **The old pin carried a toolchain Critical, and chitra was not exposed to it.** 6.6.2 refuses to
run a 6.5.35-pinned project without warning that *"6.5.35 carries the v6.5.36 enum Critical
(constants >= 2^62 read back as -1)"*. chitra has exactly one `enum` — `ChitraErrCode`, values 0..35
— and its largest literal anywhere in `src/` is `4294967296` (2³²), eight orders of magnitude below
the threshold. ⇒ **Moving off it is hygiene, not a repair**; nothing that shipped through 1.0.1 was
wrong because of it. Said explicitly so the next reader does not go looking for a bug that was never
there.

⚠ **`CYRIUS_DCE=1` now actually eliminates**, which it did not on 6.5.35 — smoke goes
**597,248 B → 44,288 B** (551,281 bytes of dead code), where 6.5.35 NOPed without moving the byte
count. `src/lib.cyr`'s 1.0.1 trim rationale said so and is corrected. ⇒ **The trim still stands, and
for the other reason it gave**: `cyrius distlib` copies `[deps].stdlib` verbatim into
`dist/chitra.deps`, `cyrius deps` treats that sidecar as authoritative, and a default build has DCE
**off** — so an over-declared leaf is still a bill every consumer pays and cannot decline.

### Added — `tests/tcyr/alloc_reset.tcyr`

⛔ **Because the thing that changed is not in this repo.** The fix lives in vendored `lib/`, which is
gitignored and re-resolved from whatever the pin says — so a future pin bump can take it away again
with no diff anywhere in the tree to show for it. **15 assertions**: the architecture/005
reproduction as an assertion, pixel-exactness across the reset (a decode that "succeeds" with wrong
pixels is the failure mode fuzzing cannot see), 2,000 decode + reset cycles, and a check that
`alloc_reset()` genuinely reclaims — otherwise the suite would pass just as well against a no-op.

⚠ BMP, JPEG and GIF are deliberately **not** covered: none of them touch sankoch, so none ever had
the hazard, and asserting they survive would grow a guard that cannot fail into something a reader
mistakes for coverage.

### Verification

Re-verified against external oracles on 6.6.2, because a toolchain bump changes codegen and
**fuzzing does not find wrong output**:

- **89-cell decode matrix, 12,922,780 RGBA8 bytes compared** — `djpeg -nosmooth` for JPEG,
  ImageMagick for PNG/BMP/GIF, ffmpeg as an independent third oracle. **All 36 PNG cells byte-exact**
  (every spec-legal depth × colour type, Adam7 twinned against its non-interlaced twin, tRNS, all
  five § 9 predictors). The 11 divergences are all documented deliberate policy, each proved
  compiler-independent: JPEG's `_jpeg_descale` rounding, BMP's sub-8-bit **bit replication** (ffmpeg
  agrees byte-for-byte; ImageMagick is the outlier), and GIF's uncovered-canvas rule (0 of 1,200
  in-rect pixels differ).
- A harness linking `src/lib.cyr` and one linking `dist/chitra.cyr` agreed on **89/89** cells.
- **3,035 assertions across 13 suites**, **10,732,113 fuzz assertions** across 4 harnesses, lint /
  fmt / vet clean, 0 failures throughout.

### Not in this release

⛔ **sankoch's 16 MiB ceiling is not raised.** `DECOMPRESS_MAX_OUTPUT` is still `16777216` at 2.7.14,
so 1.0.1's `CHITRA_ERR_INFLATE_LIMIT` story is unchanged and the roadmap item stays open. ⚠ 2.7.13
did add `zlib_decompress_capped`, which would let a caller that has independently bounded its output
name its own ceiling; chitra still calls plain `zlib_decompress`. Adopting it retires files that
currently answer `CHITRA_ERR_INFLATE_LIMIT`, so it is a release with an entry, not a swap.

⛔ **The downstream pins are not bumped** — that happens after the tag lands, per the closeout.

### Documentation

⚠ **The block below shipped inside the `1.0.1` tag's tree but was never entered against `1.0.1`** —
recorded here rather than back-dated, because a released entry is a historical record.

**A tree-wide staleness sweep — 158 verified corrections across 36 files.** No
decode behaviour changed and the bundle's exported names are **byte-for-byte
identical** to the 1.0.0 tag; `dist/chitra.cyr` differs only in comments.

The sweep ran every claim against the tree rather than reading for plausibility,
and 38 of 196 candidate findings were **refuted** and dropped — mostly things
that look stale and are not: dated audit reports, released CHANGELOG entries,
and ADR *Context* sections are historical records, and correcting them would
have made them wrong.

What it found, by class:

- **Shipped work still described as pending.** The largest cluster, all from the
  0.8.0 § A.2 cut: `SECURITY.md`, `CLAUDE.md`, `docs/sources.md`,
  `architecture/004` and ADRs 0004/0006 each still said multi-scan and
  partially-interleaved JPEG were **refused with `CHITRA_ERR_UNSUPPORTED`**, and
  described the deleted `Nf = 1` effective-geometry collapse as current. An
  agent following CLAUDE.md's hardening checklist would have gone looking for a
  guard that no longer exists; a consumer reading SECURITY.md would have
  concluded `cjpeg -scans` output is unsupported.
- **A security guarantee that had reversed.** SECURITY.md claimed *"a truncated
  LZW stream **rejects**"*. It does not: exhaustion is tolerated as a clean end
  (real encoders omit the End code), the partial frame is returned with its tail
  zero-filled, and the shortfall is reported through `chitra_image_seen_iend()
  == 0`. What is true — and is what the bullet now says — is that the bit reader
  never **zero-pads bits**, because padded bits would fabricate dictionary
  entries.
- **Drifted code anchors.** Ten-plus `file:line` citations across `SECURITY.md`,
  `CLAUDE.md` and ADRs 0002/0003 pointed at unrelated lines — the PNG
  inflate-ratio cap cited `png_filter.cyr:562`, which is `seen_iend = 1;` inside
  the IEND branch. `scripts/check-anchors.sh` cannot see this class: it flags
  citations landing on a brace or past EOF, not ones landing on a line that
  simply says something else.
- **Numbers stale by up to four releases.** Fuzz totals (7,482,610 / 9,975,418 →
  **10,732,113**), per-suite assertion counts, per-module line counts, the dist
  and smoke byte sizes, and a benchmark table that was **missing every BMP and
  GIF row**.
- **`ChitraImage` still called 48 bytes** in `src/png.cyr`'s own header comment,
  twenty lines above the `CHITRA_IMAGE_SIZE = 56` it introduces.
- **`source_color_type` under-documented on a frozen accessor** — the 0.6.1 RGB
  sentinel `0x113`, BMP's `0x200 | bpp` and GIF's `0x300 | min_code_size` were
  missing from the source comment, `state.md` and the getting-started guide. A
  consumer switching on `0x103` for a 3-component JPEG silently mis-handles
  every `cjpeg -rgb` file, which is the exact defect 0.6.1 exists to expose.
- **A miscount corrected in the 1.0.0 freeze docs**: kii calls **nine** chitra
  names, not ten. `chitra_err` appears in kii only inside its own
  `_kii_map_chitra_err`. The consumer evidence ADR 0010 rests on is otherwise
  unchanged, and both consumers still sit entirely inside the FROZEN block.
- **`cyrius.cyml`'s package description** advertised two of the four shipped
  formats and pinned JPEG at "v0.3.0".

A second pass over the same class — record-size and offset claims in source
comments, checked against the constants they sit next to — found five the
sweep had not:

- `jpeg_markers.cyr` still described the **48-byte** component spec in three
  places, including a layout comment listing `Td`/`Ta` fields that 0.8.0
  deleted, fifteen lines above the code that says so. The stride has been 32
  since 0.8.0. One of those comments read **`+296 adobe_transform`** directly
  above `var JF_ADOBE_TRANSFORM = 232;` — 232 is `104 + 4×32`; 296 was the
  answer when the stride was 48.
- The entropy bit-reader's field list read *"The 24-byte... actually 48-byte
  record"* — thinking-out-loud that shipped — and omitted `+48 eod` entirely.
  `BR_SIZE` is **56**.
- `chitra_image_decode`'s own header comment still said it *"routes to the PNG
  or JPEG decoder"*, which is the doc-drift that fed the same wrong claim into
  `architecture/004`.
- The PNG modules carried **`AL.P0b` / `AL.P0d` / `AL.P0e`** phase labels in
  fourteen comments — codes from mabda's v3.3 asset-loading proposal, which has
  since moved to that repo's archive, so a reader cannot resolve them at all.
  Replaced with plain stage names. The one remaining mention, in `README.md`,
  is a citation *of* that proposal and stays.

### Changed

- **`docs/development/roadmap.md` is 684 → 380 lines.** Fourteen
  `### ~~x.y.z~~ — SHIPPED` sections were retrospectives duplicating the
  CHANGELOG, which the file's own header says is where per-release detail
  lives. They are replaced by **Lessons carried forward**: seven findings that
  generalise past the release that produced them and appear nowhere else in the
  tree, kept because each changed how the next cut was done — a sweep finding is
  a hypothesis; every new fuzz mode needs its own no-op proof; ask what the
  denominator is; reachability is part of what a regression test proves; a
  change to how samples are reduced is never local to the reduction; follow the
  reference where a conformance argument cannot be confirmed; guards that cannot
  fire are left out rather than written down. Each of the seven was verified
  absent from the rest of the tree before the sections were deleted.
- **`scripts/check-surface.sh`'s guarantee is stated accurately.** It compares
  the **union** of the FROZEN and INTERNAL_NAMES blocks against the bundle, so
  it catches a name appearing or vanishing — but *which* block a name sits in is
  enforced by review, not by the script. The manifest previously implied it
  caught category changes too.
- **`architecture/001` no longer claims every dependency-touching `make` target
  carries the `check-lib-wiring` guard.** `dist` and `check-surface` do not, and
  `test-all` lists `dist` **before** `test`, so under serial make a symlinked
  `lib/` is not caught until after the bundle has been regenerated.

## [1.0.1] - 2026-08-31 — a valid PNG too large for the linked decompressor is refused for free, and named

### Fixed — a 26.6 MB failure that told the caller nothing

⛔⛔ **`CHITRA_MAX_RAW_BYTES` is 256 MB — sixteen times what `sankoch` will actually emit.**
`DECOMPRESS_MAX_OUTPUT` is sankoch's absolute **16 MiB** anti-bomb backstop, enforced identically by
its one-shot *and* streaming decoders, so no sankoch entry point can exceed it. chitra's own ceiling
never knew that. So a perfectly valid 4096×2160 RGB PNG (26.5 MB inflated) passed every guard,
chitra allocated the IDAT concatenation **and** a 26.5 MB inflate buffer, called `zlib_decompress`,
and got `ERR_OUTPUT_LIMIT` — reported as a bare `CHITRA_ERR_INFLATE`.

⚠ **Measured by crab, 2026-08-31: 26,617,512 bytes spent to return 0.** cyrius's allocator is a bump
allocator with no `free()`, so those bytes never came back. A consumer thumbnailing a photo
directory ran itself out of memory learning nothing.

⭐ The size is now checked against the decompressor's own ceiling **before any allocation**. Measured
after: **under 64 KiB** to reach the same answer, three orders of magnitude cheaper.
⭐ **The ceiling is read from sankoch, not copied.** `DECOMPRESS_MAX_OUTPUT` is the value the decoder
enforces; hardcoding `16777216` here would be a second number meaning the same thing, free to drift
the moment sankoch raises its backstop.

⚠ **The threshold, bracketed exactly**: 2200×2200 RGB (14,522,200 B inflated) decodes; 2370×2370
(16,853,070 B) does not. That is ~5.6 megapixels of RGB — an ordinary phone photo saved as PNG.
⛔ **This release does not make those images decode.** The ceiling is sankoch's and only sankoch can
raise or parameterise it; filed separately. What changes is that chitra now *says so*, cheaply,
instead of spending 26 MB to say something else.

### Added — `CHITRA_ERR_INFLATE_LIMIT` (35)

⛔ **Its own code, because `CHITRA_ERR_INFLATE` could not distinguish a corrupt stream from a valid
image too large for this build — and those want opposite things from a caller.** A corrupt file can
be retried, re-fetched, or reported to a user as damaged; an oversized one can only ever be refused,
and the caller may want to say why. Reported by crab, whose thumbnailer needed to tell the operator
which kind of nothing it was showing.
⚠ Additive: no existing code path returns 35, so every current consumer is unaffected.

### Changed — `[deps].stdlib` drops `args`, `flags` and `vec`

They were declared and referenced **nowhere** in the repo — 0 hits across `src/`, `dist/` and
`programs/`. `cyrius distlib` copies this list verbatim into `dist/chitra.deps`, and `cyrius deps`
treats that sidecar as **authoritative**, so every consumer linked them and a consumer that knew
better could not decline. ⚠ Measured by crab: `flags` alone cost **+8,320 B** in a consumer binary,
and `CYRIUS_DCE=1` reclaims none of it — it NOPs, and the byte count does not move.

⚠ **`sankoch` and `thread` stay, and are not the same kind of thing.** PNG's IDAT is DEFLATE, so
`zlib_decompress` and `crc32` are load-bearing, and `thread` is required transitively by sankoch's
internal lock. Together they are ~407 KB of a consumer's cost and no manifest change touches them —
that is PNG's price, not an over-declaration.

### Tests

`tests/tcyr/png.tcyr` gains the refusal, its **cost**, and the ordering that keeps a decompression
bomb classified as a bomb. Both mutations produce named failures: removing the check (wrong code,
expensive), and moving it *before* the bomb caps (a bomb reclassified as merely large).

⚠ **One of those tests was vacuous in its first draft, and only the second mutation said so.** The
bomb fixture was built by overwriting the oversize fixture's IDAT length field in place — which
invalidated the chunk CRC, so `CHITRA_ERR_CRC` fired before either cap and the assertion passed
without the bomb path ever running. ⇒ **Build the fixture you mean to test; do not corrupt another
one into it.**

## [1.0.0] - 2026-08-24

**The public API and ABI are frozen.**

The **29 names** in [`docs/development/public-surface.md`](docs/development/public-surface.md),
plus the `ChitraImage` and `ChitraErr` record layouts, are now covered by a
compatibility promise: changing a signature, removing a name, or changing
documented behaviour there requires a **major bump and an ADR**. The other **45**
`chitra_*` names `dist/chitra.cyr` exports are named in that same file as
internal and are explicitly **not** covered — they are visible because
`cyrius distlib` strip-concatenates, not because they are an API.
`scripts/check-surface.sh` gates the split on every `make lint`.

**No code changed in this release except the version literal.** That is the
point. 0.9.0 spent every prerequisite the roadmap had listed — the `@public`
markers, the two misleading error strings, `chitra_image_source_depth`, the
`CHITRA_ERR_UNSUPPORTED` decision, `seen_iend`'s name, the machine-checked
manifest — so the release that promises stability does not itself churn the
thing it is promising about. The diff is `VERSION`, `chitra_version()` →
**10000**, two test assertions, and documentation.

### What is frozen

- **Ten decode entry points** — `chitra_{png,jpeg,bmp,gif}_decode` and their
  `_rgba8` wrappers, the format-sniffing router `chitra_image_decode`, and the
  budgeted `chitra_image_decode_budget`.
- **Four signature predicates**, one per format.
- **Eight `ChitraImage` accessors**, over a **56-byte** record whose fields are
  append-only: `width`@0, `height`@8, `pixels`@16, `channels`@24,
  `seen_iend`@32, `src_ctype`@40, `src_depth`@48.
- **Six error-API functions** and the `ChitraErrCode` **numeric values**, over a
  **16-byte** `ChitraErr` (`+0` code, `+8` detail) that stays layout-compatible
  with mabda's `GpuErr` ([ADR 0003](docs/adr/0003-mabda-abi-compatibility.md)).
  That record cannot be widened at all.
- **`chitra_version()`**, packed `major*10000 + minor*100 + patch`.

### What is NOT frozen

Stated explicitly, because a promise with unstated edges is not a promise:

- **The 45 internal names.** They may change or disappear in any release.
- **Bit-exact output across releases.** The contract is *correct* RGBA8, held
  to external oracles — `djpeg -nosmooth` for JPEG, ImageMagick for PNG, BMP
  and GIF. A repair that moves bytes **toward** the oracle is a bug fix, not a
  break. The 0.7.x § 13.13 depth-16 rescaling change is the precedent: it
  changed output for every 16-bit PNG, and it was a fix.
- **Error *strings*.** Codes are frozen; `chitra_err_name`'s human-readable
  text is not. 0.9.0 changed two of those strings precisely so the freeze would
  not codify text that told consumers the wrong story about their own files.
  Match on `chitra_err_code`.
- **Memory behaviour.** The bump allocator never frees and `chitra_image_free`
  is a documented no-op — a current fact about the stdlib
  ([architecture/003](docs/architecture/003-bump-allocator-no-free.md)), not a
  guarantee.
- **Decoding more than it does today.** Multi-frame GIF
  ([ADR 0005](docs/adr/0005-gif-first-frame-only.md)) and progressive JPEG stay
  out of scope; **encoding** is out of scope permanently, in both directions of
  that sentence. So is `BI_JPEG` / `BI_PNG` inside a BMP, which would have a
  decoder re-enter itself through attacker-controlled data.

### Coverage at the freeze

| Format | Scope |
|---|---|
| **PNG** | Every spec-legal bit depth × colour type (§ 11.2.2 Table 11.1), Adam7 interlace on every cell, PLTE, tRNS keyed and per-entry, § 13.13 rescaling. |
| **JPEG** | JFIF baseline (SOF0, 8-bit): grayscale + YCbCr + Adobe-APP14 RGB, 4:4:4 / 4:2:2 / 4:2:0 and general `Hi,Vi`, DRI/RSTn, and the **full T.81 § A.2 scan model** — interleaved, non-interleaved, partially interleaved, single- and multi-scan. Byte-identical to `djpeg -nosmooth` across the sampling matrix. |
| **BMP** | `BI_RGB` 1/4/8/16/24/32 bpp, `BI_RLE8` / `BI_RLE4`, `BI_BITFIELDS`, CORE through V5 headers, bottom-up and top-down. **Deferral list empty.** |
| **GIF** | GIF87a/89a, LZW, global + local tables, 4-pass interlace, GCE transparency. First frame only. |

Four security audits; every format has had a line-by-line guard review.
**3,014 test assertions** across **12 suites**, **10,732,113 fuzz assertions**,
17 benchmarks — 0 failures throughout.

### Changed

- `chitra_version()` → **`10000`**.

## [0.9.0] - 2026-08-24

**Freeze prep.** Everything the roadmap listed as "must be settled before the
API/ABI freeze, because each one changes the public surface". v1.0 follows with
no code churn, which is the property a version promising stability should have.

Two measured facts shaped every call: **mabda uses two names**
(`chitra_png_decode_rgba8`, `chitra_jpeg_decode_rgba8`) and **kii uses nine**,
including `chitra_image_seen_iend` and both signature predicates. A rename is
cheap in the abstract and expensive against that list. See
[ADR 0010](docs/adr/0010-the-v1-surface.md).

**3,014 test assertions** across **12 suites**.

### Added

- **`chitra_image_source_depth`** — bits per channel in the SOURCE. The output
  is always 8 bits per channel, so a consumer could not tell that precision had
  been discarded: a depth-16 PNG and a depth-8 one were indistinguishable in
  the result, and § 13.13 rescaling is lossy by construction. **Added now
  because adding it after the freeze is an ABI event.**

  Append-only at +48 — every existing offset is unmoved — so `ChitraImage`
  grows 48 → 56 bytes and mabda's accessors are unaffected. Reports the IHDR
  depth for PNG (1/2/4/8/16), 8 for baseline JPEG and GIF palette entries, and
  for BMP the **widest declared channel** (8 at 24/32 bpp, 5 or 6 for the
  packed 16-bpp layouts) — the number the RGBA8 output was bit-replicated *up
  from*.
- **`docs/development/public-surface.md` + `scripts/check-surface.sh`**, wired
  into `make lint`. `dist/chitra.cyr` is a strip-concatenated bundle, so all
  **74** exported `chitra_*` names are callable whether or not they were meant
  to be — and **45 of them are internal**. Until now nothing distinguished them
  from the **29** that are not, which made "the surface is frozen" an assertion
  with nothing behind it.

  The gate fails in **both** directions: a name the bundle exports that the
  manifest does not classify (at v1.0, a compatibility promise made by
  accident), and a name the manifest lists that the bundle no longer has (a
  removal that slipped through). Both were proven to fire before shipping.
- `tests/tcyr/surface.tcyr` — a 12th suite (76 assertions) covering the surface
  itself: every `ChitraImage` offset pinned individually, `ChitraErr`'s
  GpuErr-compatible layout, the error-name strings, the signature predicates
  accepting their own format and rejecting the others, and `source_depth`
  across all four formats.
- `@public` markers on `chitra_png_check_signature` and
  `chitra_jpeg_check_signature`. Both are called directly by kii; both lived in
  modules carrying neither the file-level banner nor a per-function marker, so
  the marker set and the documented surface disagreed. A freeze should not
  codify that disagreement.

### Behaviour changes

- **Two `chitra_err_name` strings changed.** `CHITRA_ERR_INTERLACE` was
  "interlace unsupported" and is now **"illegal interlace method"**;
  `CHITRA_ERR_BIT_DEPTH` was "bit depth unsupported" and is now **"illegal bit
  depth for color type"**. Both codes fire *only* on genuinely illegal values —
  chitra decodes Adam7 and every spec-legal depth — so the old strings told a
  consumer the wrong story about its own file. Anything matching on those
  strings must update.

### Changed

- **`CHITRA_ERR_UNSUPPORTED`'s enum comment now enumerates every case it
  covers** rather than describing one of them as though it were all. Splitting
  the code was rejected: minting error codes immediately before a freeze is the
  opposite of settling the surface, and the shared meaning is real and precise
  — *the file is valid; chitra declines it*. The set also shrank on its own:
  0.6.0 added a multi-scan meaning and **0.8.0 removed it** when multi-scan
  started decoding.
- **`chitra_image_seen_iend` keeps its name**, deliberately. It is a PNG
  concept on four formats and 0.7.0 generalised its meaning; the name is now
  odd. Renaming it buys a better name and costs kii a real edit at the exact
  moment the project promises stability — and shipping both names would leave a
  frozen surface with two names for one field, explaining itself forever.
- The **45 internal names are not renamed** to `_chitra_*`. That is ~45 renames
  across `src/` plus 75 test call sites, immediately before a freeze, for zero
  runtime benefit and a real risk a typo silently disables a test. Saying which
  names are which is the deliverable that mattered, and the rename stays
  available later as a non-breaking change.

### Notes

- **Waiting on a toolchain pin bump**: sankoch **2.7.10** fixes the
  `alloc_reset()` hazard in
  [architecture/005](docs/architecture/005-alloc-reset-sankoch-hazard.md).
  chitra cannot pick it up on its own — `lib/` is vendored by `cyrius deps`
  from the toolchain — so it arrives with the next cyrius release and a bump of
  `[package].cyrius` (currently `6.5.35`). On that bump, architecture/005,
  architecture/003's ⚠ block and state.md's known-issue entry all become stale
  together, and the roadmap says to re-run the reproduction before deleting any
  of them. Not a v1.0 blocker: chitra's own decode path never calls
  `alloc_reset()`. **A consumer is exercising the hazard today**: kii's fuzz
  harness calls `kii_decode_png` then `alloc_reset()` on every one of 10⁶
  iterations, and its contract is satisfied by a corrupted decode returning
  `CHITRA_ERR_CRC` — so it passes whether or not the hazard fires.

## [0.8.0] - 2026-08-24

**T.81 § A.2 multi-scan and partially-interleaved JPEG.** The last deferred
decode class. A baseline file whose scans carry fewer components than the frame
— what `cjpeg -scans` and `jpegtran -scans` emit — was refused with
`CHITRA_ERR_UNSUPPORTED` from 0.6.0 through 0.7.3. It now decodes.

**The oracle is external in both directions.** At each sampling ratio the same
image is encoded three ways — interleaved, three `Ns=1` scans, and `Ns=1` then
`Ns=2` — and `djpeg -nosmooth` decodes all three to identical bytes. chitra
already decoded the interleaved one correctly, so the others are held to its
exact bytes. **All nine fixtures are byte-identical to the reference.**

**2,938 test assertions** across **11 suites**, **10,732,113 fuzz assertions**.

### Added

- **Multi-scan decode.** `_jpeg_decode_scan` owned five responsibilities and is
  now four functions plus a resumable walk: `_jpeg_parse_sos` (scan header,
  ordered component list, coverage), `_jpeg_decode_one_scan` (per-scan geometry,
  table binding, lazy plane allocation, the MCU loop),
  `_jpeg_build_image` (colour pass and `ChitraImage`), `_jpeg_decode_scans`
  (the driver), and `_jpeg_resume_to_next_scan` in `jpeg_markers.cyr`.
- **`Σ Hj·Vj ≤ 10` moved to the scan header, conditioned on `Ns > 1`.** T.81
  § B.2.3 places it on "the image components contained in the **scan**", and
  libjpeg proves the reading in both directions: `cjpeg -sample 4x4,1x1,1x1
  -scans <script>` writes a valid 692-byte file that djpeg decodes, while the
  same factors **interleaved** are refused by cjpeg itself. chitra rejected both
  with `CHITRA_ERR_JPEG_SOF`; both now decode, byte-identical to djpeg.
- `tests/tcyr/jpeg_multiscan.tcyr` — an 11th suite (75 assertions).

### Fixed

- **`seen_iend` was still a lie for the shape it most needed to catch.** 0.7.0
  gated it on `BR_EOD`, which is set when the reader runs out of bytes — but
  `_jpeg_br_load_byte` returns early on a real marker **without setting it**. A
  file truncated inside its entropy data with a genuine `FF D9` appended
  therefore stopped at that marker, left the flag clear, and reported a cleanly
  closed stream. Measured: byte sum 232,762 against a correct 223,824, where
  djpeg says "premature end of data segment".

  The reader is now bounded by the scan's own entropy span, so running out of
  scan and running out of data are the same event. It is also the correct bound
  on its own terms — an entropy reader has no business reading past its own
  scan, which matters far more now that the bytes after a scan are the **next
  scan's header**.

### Changed

- **The one-component geometry collapse is gone**, replaced by a single § A.2
  rule covering both layouts: an interleaved scan walks the frame MCU grid with
  `H_i × V_i` blocks per component; a non-interleaved scan walks
  `ceil(x_i/8) × ceil(y_i/8)` over that component's own § A.1.1 sample
  dimensions with one block per MCU. `Nf = 1` falls out of it
  (`x_1 = ceil(X·H/H) = X`) rather than being a special case.

  **ADR 0006 claimed 0.8.0 could build on the 0.6.0 collapse. It could not** —
  that collapse is valid only because a lone component *is* the maximum, and a
  multi-scan file has three. The ADR is amended with that and five other
  corrections a sweep found.
- **Huffman selectors moved from the component to the scan.** `JF_COMP_TD` and
  `JF_COMP_TA` are **removed** (internal accessors, no references outside
  `src/`). A component absent from scan 2 retained scan 1's selectors, which is
  a silent wrong-table decode the moment more than one scan exists.
- **The MCU loop iterates the scan's components in scan order**, not frame
  order. § A.2.3 composes an interleaved MCU in the order the scan header lists,
  and a file may name them `{Cb, Y, Cr}`.
- Deleting `JF_COMP_TD`/`TA` shrinks the component stride 48 → 32, so
  `CHITRA_JPEG_FRAME_SIZE` **returns to 384** — the whole cut costs zero
  allocation growth, and 0.6.1's "a refused JPEG costs 400 bytes" stays true.

### Security

- **Coverage is the bound, not a counter.** A component may be decoded exactly
  once; every scan must name something new; so at most `Nf ≤ 3` scans succeed
  and the driver terminates on the index itself rather than a proxy for it. No
  scan limit and no resume-monotonicity tripwire were added — neither could fire
  before coverage does.
- **A component never decoded is refused.** This one is not cosmetic: an
  omitted component is not neutral, because `Y = Cb = Cr = 0` through the BT.601
  constants is RGB(0, 135, 0) — solid green, which decodes cleanly and looks
  like a real picture. djpeg returns an image for such a file; chitra refuses to
  invent two thirds of one.
- **Amplification is now two gates.** One whole-image test against one scan's
  span is wrong in both directions: measured per-scan spans on a flat 1024×1024
  with a chroma-first script run `[2050, 12289, 2049]` at 2x2 and
  `[514, 12289, 513]` at 4x4, so testing the whole output against the *first*
  span rejects files djpeg reads. GATE 1 bounds each scan's planes against that
  scan's span before its allocations; GATE 2 bounds the RGBA output against the
  **summed spans of the scans actually decoded** — no pre-pass, nothing an
  attacker can pad.
- **The resume offset is byte-structural** (`entropy_start + espan`), never the
  bit reader's position. That retires ADR 0006's first stated blocker: the fear
  that a resumed walk could be steered by a cursor inside decoded content, which
  a planted `FF DA` could freeze.
- **A single-scan JPEG never enters the resume walk.** The driver exits on full
  coverage before walking further, so no byte after an ordinary file's entropy
  data is newly parsed and nothing that decoded before can newly reject on
  trailing junk.
- 120,000 new fuzz cases mutate the bytes *around* the scans — SOS headers,
  inter-scan DHT/DRI segments, component selectors — because the new code is the
  walk, not the decoder.

### Performance

- **No measurable change.** The recorded `bench-history.csv` row sits ~5 % above
  0.7.3's, but so does `png_rgba8_256`, which shares nothing with the JPEG
  restructure — so that is host drift between recording sessions, not a
  regression. Re-measured back-to-back on the same host at the same moment,
  0.7.3 and 0.8.0 agree within 1 % on every row (`png_rgba8_256` 5,703,994 vs
  5,700,790 ns; `jpeg_gray_256` 3,019,574 vs 3,019,933). Worth stating because
  the CSV is a within-host series and this session shows it is not a
  within-*moment* one: comparing rows recorded hours apart can manufacture a
  regression that a paired run does not reproduce.

### Notes

- `CHITRA_ERR_UNSUPPORTED` no longer covers any JPEG geometry. What remains
  under it is progressive, arithmetic, 12-bit, hierarchical and CMYK — all
  reclassified permanent in 0.6.1.
- Collect-the-offsets-then-decode is impossible, and the fixtures show why: in
  `ms_seq_420.jpg` the DHT segments sit **between** scans and the last scan
  carries none of its own. Each scan must decode against the table state in
  force at that point in the file.

## [0.7.3] - 2026-08-24

**Harness and CI gaps — the sweep's least glamorous findings, and the ones most
likely to hide the next defect.**

**9,975,418 fuzz assertions**, up from 8,072,804 (+1,902,614), and `make fuzz`
now runs in CI for the first time.

### Added

- **PNG scanline-mutation fuzz mode.** The one that matters. PNG's per-chunk
  CRC-32 meant a random byte flip inside IDAT rejected with `CHITRA_ERR_CRC`
  *before* inflate — so the five § 9 unfilter predictors, the Adam7
  deinterlace and the tRNS/palette colour pass were **effectively unfuzzed**.
  JPEG got this treatment in 0.3.3, which is why its entropy path is well
  covered and this one was not.

  This mode builds raw scanlines with an attacker-chosen filter byte per row —
  1-in-8 deliberately outside `{0..4}`, so the § 9 allow-list is exercised too
  — compresses them with sankoch, and assembles a structurally valid PNG.
  Measured over 20,000 cases: **13,770 decode fully** (every predictor and the
  colour pass run on hostile data), **6,230 are caught by the filter
  allow-list**, and **zero** are wasted at inflate or CRC.
- **PNG IDAT-stream mutation mode**, which mutates the compressed payload and
  then **repairs the chunk CRC** so the bytes reach sankoch. Measured over
  20,000 cases: **0 rejected at CRC** (the repair is correct, so no mutation is
  wasted), 19,874 reach inflate, 126 decode through to the colour pass. Before
  this, every one of them died at the CRC gate.

  Both modes are kept: this one drives sankoch's inflate with hostile
  *compressed* input, the scanline mode drives chitra's own predictors.
- **A self-check for `fuzz_png.fcyr`**, which was alone among the four
  harnesses in having none. It asserts the fixture decodes, that the IDAT
  locator finds one, and — the load-bearing part — that repairing the CRC of an
  *unmutated* chunk leaves the file decodable. If `_repair_crc` were wrong,
  every case in the new mode would silently reject at the CRC gate and the mode
  would test nothing.
- **`_rgba8` wrapper coverage on all four formats.** The four public wrappers
  had none, and they are about to be frozen. The contract pinned is an ordering
  one: they zero the caller-owned `w_out`/`h_out` slots *before* attempting the
  decode, so a failure leaves 0/0 rather than a stale size the caller might act
  on.

### Fixed

- **`make fuzz` now runs in CI.** CLAUDE.md names `make test-all`
  (version-check + dist + test + fuzz) as the pre-release gate, but no workflow
  ran the fuzz half — so that gate existed only on a developer's machine, and
  the harnesses could rot without CI noticing. ~20 s.

  Benchmarks stay out deliberately: their numbers are host- and load-dependent,
  so gating correctness on them manufactures flakes. **That exclusion is a
  decision; this one was an oversight**, and the difference is worth naming.
- **CI's lint and fmt loops now cover `fuzz/*.fcyr` and `tests/bcyr/*.bcyr`**,
  matching the Makefile's globs. They did not, so a harness could pass CI and
  fail the developer's own `make lint`.

### Notes

- No public function, struct offset or error code changed; no decode behaviour
  changed. This release is entirely about the instruments.

## [0.7.2] - 2026-08-24

**BMP and GIF loose ends.** Five items from the 0.6.1 deferment sweep, each
small and independent. Four landed; the fifth was investigated and
**deliberately not acted on**, which is the more useful result.

**2,858 test assertions** across 10 suites, 0 failures.

### Added

- **OS/2 2.x `BITMAPCOREHEADER2` (64 bytes) decodes.** Its first 40 bytes are
  laid out exactly like `BITMAPINFOHEADER` — 32-bit width and height, unlike
  the 12-byte OS/2 1.x header — so it needed only admitting to the DIB
  allow-list. Verified against ImageMagick byte-for-byte.

  The OS/2 spec permits any header size from 16 to 64, and chitra accepts
  **only the canonical 64**. Below 40 the compression and `clrused` fields are
  simply absent and would have to be defaulted with no reference to check the
  defaults against — ImageMagick refuses a 16-byte header too ("improper image
  header"). Inventing behaviour for a size nothing writes and nothing else
  reads is the guess this decoder exists to avoid.

### Fixed

- **`BI_ALPHABITFIELDS` on a 52-byte V2 header decoded silently opaque.** That
  compression names four masks; a `BITMAPV2INFOHEADER` ends at the blue mask
  (+40 R, +44 G, +48 B = 52), so the file declares a channel it provides no
  room for. chitra's in-header alpha read is gated on V3-or-later, so `mask_a`
  stayed 0 and **every per-pixel alpha the file declared was discarded with no
  error**.

  It now rejects with `CHITRA_ERR_BMP_MASK` rather than reading the fourth mask
  from just past the header. That would be inventing an undocumented layout:
  ImageMagick refuses `BI_ALPHABITFIELDS` outright ("unrecognized
  compression"), so there is no reference to agree with, and guessing where a
  field probably lives is the same move as injecting `BI_RGB` defaults into a
  bitfields file — the 0.5.3 defect this mask path was rewritten to stop
  making.
- **The GIF transparent index is now range-checked** against the colour table
  in force for that image (a local table changes what "in range" means). Out of
  range it simply never matched a pixel, so this was a validation gap rather
  than a wrong-output one — but chitra's rule for palette indices is to reject
  rather than tolerate, and an index that names nothing is a statement the file
  cannot mean.

### Changed

- **BMP RLE end-of-line now checks its landing point**, at the same threshold
  the delta escape has always used. The delta path's own comment says landing
  outside the bitmap is malformed "even if the stream then writes nothing"; the
  end-of-line path said nothing and checked nothing, so **the two overshoot
  routes in one function disagreed**.

  Stated plainly: no write was ever at risk — every store is bounds-checked
  individually — and **ImageMagick accepts such a file**. This is a consistency
  guard, not a repair for a known defect. `y == h` remains legal, because one
  trailing end-of-line after the last row is ordinary encoder output and a
  guard at `y >= h` would refuse real files; a control cell pins that.

### Investigated and declined

- **A GIF Plain Text Extension does NOT consume a pending Graphic Control
  Extension**, and chitra now says so in the code rather than leaving it
  unexamined.

  The sweep flagged this as a defect, and on the spec alone it reads like one:
  § 23 gives a GCE's scope as "the first Graphic-Rendering Block to follow",
  and § 25 makes Plain Text one — so a `GCE / PlainText / Image` sequence means
  the GCE governs the *text*, and carrying its transparent index forward to the
  image keys pixels the file never asked for.

  **ImageMagick disagrees, measured.** On a hand-built GIF with exactly that
  sequence it renders the image transparent, identically to the same file with
  the Plain Text block removed — so the reference decoder carries the GCE
  forward too. chitra follows the reference here: Plain Text blocks are
  essentially unused in the wild, no real file exists to check the claim
  against, and being the only decoder that renders such a file opaque is a
  visible divergence bought with a conformance argument nothing can confirm.
  This project diverges from ImageMagick where the spec is prohibitive and the
  consequence is a wrong image — PNG § 5.6 in 0.7.1 — and that is not this case.

### Notes

- No public function, struct offset or error code changed.

## [0.7.1] - 2026-08-24

**PNG conformance: chunks the spec forbids, and a reduction that was wrong by
one.** Four gaps, all found by reading the code rather than by any marker in
it. Three left chitra's posture inverted — it has rejected tRNS-before-PLTE
since 0.5.3, an ordering ImageMagick tolerates, while accepting chunks the spec
forbids outright.

**2,833 test assertions** across 10 suites, 0 failures.

### Fixed

- **Depth-16 samples were TRUNCATED to the high byte, not rescaled.** PNG
  § 13.13 gives the conversion between sample depths as
  `floor(input * MAXOUT / MAXIN + 0.5)`; chitra took the top byte, which is
  libpng's `png_set_strip_16` — a function libpng itself documents as the fast,
  *inaccurate* option beside `png_set_scale_16`. It is wrong by up to 1 per
  channel, and wrong precisely where 16-bit precision was the point of the
  file. Measured: samples `0x00FF` and `0x01FF` reduced to **0 and 1** where
  ImageMagick gives **1 and 2**.

  **This changes decoded pixel values for every depth-16 image.** All four
  colour types went through the same path (0, 2, 4, 6), so all four move.

  The tree's own doc called the reduction "unchanged rendered output" — a claim
  about a reference nobody had checked it against. **The depth-16 row of the
  decode matrix was self-certified**: its cells asserted chitra's own
  truncation rule. All seven depth-16 fixtures have now been extracted to real
  `.png` files and diffed against ImageMagick **byte-for-byte, zero
  differences**, and the expectations carry that provenance.

  One subtlety the change surfaced: the ct2 tRNS key compare derived its
  full-width samples from the reduced ones. That was safe only while those were
  untouched high bytes; with rescaling it would have keyed on the wrong number,
  so it now reads the raw samples.
- **PLTE was accepted on greyscale images.** § 11.2.3 makes PLTE required for
  colour type 3, optional for 2 and 6 (a suggested palette), and **forbidden
  for 0 and 4** — a greyscale image has no palette to suggest. chitra captured
  it and ignored it. The asymmetry was visible inside one function: the tRNS
  branch consulted `color_type` eleven lines below a PLTE branch that did not.
- **tRNS was accepted on colour types 4 and 6.** § 11.3.2 forbids it — those
  types already carry a full alpha channel, so a tRNS is a second,
  contradictory statement about the same pixels. Accepted and silently ignored.
- **Chunks between IDATs were ignored.** § 5.6: *"there shall not be any other
  chunks between the IDAT chunks"*. chitra fused every IDAT it met regardless
  of what sat between them, so a stream of IDAT / tEXt / IDAT decoded as though
  the two payloads were adjacent — a different image than the file describes,
  with no error. The ordering family this belongs to was enforced for PLTE
  (0.3.3) and tRNS (0.5.3); the IDAT half of the same sentence never was, while
  CLAUDE.md's hardening checklist claimed chunk ordering as a PNG guard.

  The guard is a `idat_closed` flag, not a count: **multiple IDAT chunks are
  not merely legal, they are the normal shape of any PNG over 8 KB**. A control
  cell pins that consecutive IDATs still decode, and it passes both before and
  after the repair.

### Behaviour changes

- **Depth-16 pixel values change**, as above. A consumer comparing decoded
  bytes against stored expectations from 0.7.0 or earlier will see differences
  of at most 1 per channel — in the direction of every reference decoder.
- **Three input classes now reject with `CHITRA_ERR_BAD_CHUNK`** that
  previously decoded: PLTE on ct0/ct4, tRNS on ct4/ct6, and any chunk between
  IDATs. **ImageMagick accepts all three.** chitra rejects them, which is the
  same call it already made for chunk ordering: a stream whose structure
  contradicts its own header is not something to render a guess from.

### Performance

- **`png_rgba16_256` +10.6%** (8.28 ms → 9.16 ms). That is the rescale itself —
  a multiply, add and divide per sample where there was a byte load — and it is
  the honest price of the correctness fix on the depth-16 path.
- **The depth-8 paths are unchanged** (−0.6% to −0.8%, host noise), and keeping
  them that way took a second pass. The first implementation routed every
  sample through a helper that returned `load8` at depth 8 — correct, and
  **+13.0% on `png_rgba8_256`**, because a per-sample call replaced an inline
  load on the most common decode path in the library. Hoisting the rescale
  behind one branch per pixel put it back. A depth-16 fix has no business
  costing anything on 8-bit images.

### Notes

- Fixture recipe for the three rejection cases:

  ```
  python3 - <<'EOF'
  import zlib, struct
  def chunk(t, d):
      return struct.pack('>I', len(d)) + t + d + struct.pack('>I', zlib.crc32(t+d) & 0xffffffff)
  SIG = b'\x89PNG\r\n\x1a\n'
  # PLTE on greyscale
  open('bad_plte_on_gray.png','wb').write(SIG
      + chunk(b'IHDR', struct.pack('>IIBBBBB', 2, 1, 8, 0, 0, 0, 0))
      + chunk(b'PLTE', bytes([1,2,3, 4,5,6]))
      + chunk(b'IDAT', zlib.compress(b'\x00' + bytes([10, 200])))
      + chunk(b'IEND', b''))
  # tRNS on RGBA
  open('bad_trns_on_rgba.png','wb').write(SIG
      + chunk(b'IHDR', struct.pack('>IIBBBBB', 1, 1, 8, 6, 0, 0, 0))
      + chunk(b'tRNS', bytes([0,5, 0,6, 0,7]))
      + chunk(b'IDAT', zlib.compress(b'\x00' + bytes([10,20,30,255])))
      + chunk(b'IEND', b''))
  # a chunk between IDATs (and the legal control)
  c = zlib.compress(b'\x00' + bytes([10, 200])); h = len(c)//2
  ihdr = chunk(b'IHDR', struct.pack('>IIBBBBB', 2, 1, 8, 0, 0, 0, 0))
  open('bad_idat_split.png','wb').write(SIG + ihdr + chunk(b'IDAT', c[:h])
      + chunk(b'tEXt', b'Comment\x00spliced') + chunk(b'IDAT', c[h:]) + chunk(b'IEND', b''))
  open('ok_idat_split.png','wb').write(SIG + ihdr + chunk(b'IDAT', c[:h])
      + chunk(b'IDAT', c[h:]) + chunk(b'IEND', b''))
  EOF
  ```
- No public function, struct offset or error code changed.

## [0.7.0] - 2026-08-24

**Stream-end honesty.** `chitra_image_seen_iend` exists to answer one question —
did the encoded stream end the way its format says it should? PNG has answered
it honestly since 0.2.0. **JPEG, BMP and GIF hardcoded `1`**, so on three
formats of four the single accessor a consumer could use to detect an
incomplete stream was a constant.

That matters because chitra deliberately **decodes** incomplete streams rather
than rejecting them, exactly as libjpeg does. A JPEG truncated inside its
entropy data comes back as fabricated zero-padded MCUs; a GIF whose LZW stream
stops early comes back with its tail filled by palette entry 0 at full alpha.
Both are defensible decodes. Both were indistinguishable from a complete one.

Measured on a 689-byte JPEG before the repair: chopping 8, 20 and 60 bytes gave
byte sums of **215,484 / 229,896 / 143,178** against a correct 223,824 — every
one reporting a cleanly closed stream.

**2,820 test assertions** across **10 suites**, 0 failures.

### Changed

- **`chitra_image_seen_iend` now means what it says on every format.** It is
  never an error on its own — all of these cases still return a usable
  `ChitraImage`, and the caller decides what a partial decode is worth.
  - **JPEG** — `1` if the scan ended at a real EOI **and** the entropy decoder
    never had to fabricate bits. Both conditions are needed and neither is
    sufficient: the first alone misses a file whose EOI was spliced in early,
    the second alone misses an EOI-stripped file whose pixels are complete.
    Implemented with a new `BR_EOD` flag on the bit reader, set the moment it
    needs a byte the input does not contain — a real EOI and a truncated scan
    both leave the reader zero-padding, and only that flag tells them apart.
  - **GIF** — `1` if the LZW stream filled the frame. Note this asks about the
    **frame**, not the file trailer: chitra decodes the first frame only
    ([ADR 0005](docs/adr/0005-gif-first-frame-only.md)), so on a multi-frame
    GIF it never reads far enough for the trailer to mean anything.
  - **BMP** — still always `1`, now deliberately rather than by omission. The
    format has no terminator, and the entire pixel span is validated against
    the input length before anything is read, so a decode that returns at all
    had complete data.
  - **PNG** — unchanged.

  A consumer treating `seen_iend` as "always 1 except on PNG" will now see `0`
  on truncated JPEG and GIF input. That is the repair.

### Added

- `tests/tcyr/stream_end.tcyr` — a 10th suite (18 assertions) pinning the
  signal for every format **in both directions**. A suite that only checked the
  truncated cases would pass with the field hardcoded the other way.

  Its GIF fixture is worth a note: plain truncation of a GIF mostly *rejects*
  with `CHITRA_ERR_TRUNCATED`, so it does not exercise this path at all. The
  reachable case is a **structurally valid** file whose LZW sub-block chain
  ends early — built by shortening the first sub-block and splicing in the
  end-of-blocks terminator. ImageMagick reads it without complaint.

### Notes

- The bit-reader record grew from 48 to 56 bytes for `BR_EOD`. Every
  `var reader[48]` / `var rdr[48]` declaration moved with it — in `src/` and in
  the seven test call sites. A `var buf[N]` is N **bytes**, and a record that
  outgrows its declaration writes past it: the first build after the reader
  grew failed 8 assertions in exactly that way, which is the cheapest possible
  version of that lesson.
- No public function, struct offset or error code changed. `ChitraImage` keeps
  its 48-byte layout and every accessor keeps its meaning; what changed is that
  one of them now reports a fact instead of a constant.

## [0.6.1] - 2026-08-24

**A repair cut, and the byte-budget surface ADR 0007 deferred.** A tree-wide
sweep for deferred and half-done work turned up four shipped defects that
outranked the release's planned content — three of them **silent wrong output
or wrongly refused input on files standard tools produce**. Those are fixed
first; the budget surface then lands on top, at two names instead of the eight
ADR 0007 reserved.

**2,802 test assertions** across **9 suites** (up from 2,719), 8,072,804 fuzz
assertions, 0 failures. Every repair carries a regression test verified to fail
against the pre-repair code.

### Fixed

- **A `cjpeg -rgb` file decoded to a hue-rotated image with no error raised.**
  libjpeg-turbo writes baseline JPEGs whose three components *are RGB*: ids
  `'R','G','B'`, an Adobe APP14 declaring `transform = 0`, no JFIF APP0.
  chitra skipped every APPn marker and applied the BT.601 inverse anyway —
  **1,149 of 1,536 bytes wrong, max delta 235**, a blue pixel `(20,20,200)`
  returned as dark red `(121,6,0)`. Now byte-identical to `djpeg -nosmooth`,
  with ImageMagick agreeing byte-for-byte. Colour space is taken from the Adobe
  transform, else the component ids, else YCbCr; an undefined transform is
  declined rather than guessed. `source_color_type` gains **`0x113`** so a
  consumer can tell which space was decoded. See
  [ADR 0009](docs/adr/0009-jpeg-colour-transform.md).
- **The GIF amplification cap refused valid files.** 0.5.3 bounded the whole
  logical screen against the *first frame's* compressed bytes — but naming a
  large canvas and painting a small first frame into it is the ordinary shape
  of an optimised animation, not an attack. An **81-byte** GIF with a
  1920×1080 canvas, which `magick identify` reads without complaint, was
  rejected with `CHITRA_ERR_DIMENSIONS`. The ratio now bounds only the frame,
  which is what the LZW stream actually expands into; the canvas is bounded by
  `CHITRA_MAX_DIM` / `CHITRA_MAX_PIXELS` / `CHITRA_MAX_RAW_BYTES`, exactly as
  every other format's declared dimensions are. The 0.5.3 bomb fixtures still
  reject, unchanged.
- **A JPEG refused for good reason still cost 22,160 bytes.**
  `chitra_jpeg_scan_markers` allocated the quantization store and all eight
  Huffman records up front, before any check could refuse the file, and did it
  again on every call. A 15-byte file with a 12-bit SOF0 — rejected correctly
  and permanently — spent 22,160 bytes the bump allocator never reclaims, which
  is ~1,400:1 amplification on the path a consumer under attack takes most.
  The stores are now allocated when a DQT or DHT first defines something:
  **400 bytes**, and a real file pays exactly what it paid before, one segment
  later.

### Security

- **The JPEG amplification cap divided by the whole file length**, so an
  attacker bought allowance with bytes the decoder never decodes — the same
  wrong-denominator defect the 0.5.3 BMP-RLE cap had, live in the JPEG path.
  Demonstrated rather than argued: a **16,556-byte** file, of which 16,404 are
  APPn segments the marker walk skips wholesale, declared 4096×4096 and
  **decoded, spending 117,463,728 bytes**. The denominator is now a real
  entropy-span walk (`_jpeg_entropy_span`) that stops at the first marker which
  is neither stuffing nor RSTn — so padding before *or* after the scan buys
  nothing. Same file, after: rejected, 22,160 bytes. (Now 400, with lazy
  allocation.)
- **The lazy allocation is guarded `== 0`, and that guard is the whole thing.**
  A single DHT segment may carry up to **3,854 table definitions**
  (`_jpeg_huff_build` accepts an all-zero BITS table, so each one counts), so
  allocating per *definition* rather than per *frame* would have traded a flat
  22 KB refusal cost for one that **scales with file size** — 9,496,704 bytes
  from a 64 KB file. Measured with the guard: 20,112. A regression test builds
  that exact file.
- Two reads of `JF_QUANT` / `JF_HUFF` in `tests/tcyr/jpeg.tcyr` were not
  guarded by the presence bitmask. `assert_eq` is print-and-continue, not a
  branch, so a parse regression would have taken the suite down with a SIGSEGV
  instead of printing the FAIL line that names it — and under lazy allocation
  those reads become null dereferences. Both now guarded.

### Added

- **`chitra_image_decode_budget(src, len, max_bytes, err_out)`** and
  **`CHITRA_ERR_BUDGET` (34)** — the surface [ADR 0007](docs/adr/0007-byte-budget-surface-deferred.md)
  deferred, shipped at two names rather than eight. See
  [ADR 0008](docs/adr/0008-byte-budget-as-shipped.md) for why the other six
  were dropped, chiefly that a published byte *count* gets consumed as a
  number and this very release moves the JPEG figure by ~21 KB.

  **The contract:** chitra will not *begin* a decode whose RGBA8 output would
  exceed `max_bytes`. A refusal allocates **16 bytes** — the `ChitraErr` — for
  PNG, JPEG and GIF, and **144** for BMP, whose dimension read goes through the
  real header parser rather than a private copy of the layout. Measured, not
  estimated. It does **not** cover working buffers during a decode that is
  begun, sankoch's allocations (~41 KB one-time on the first PNG decode, plus
  **32 bytes per `zlib_decompress` call** — an exclusion ADR 0007 missed), or
  the cumulative total across calls. `max_bytes <= 0` refuses.

  A budget refusal is **never a validity opinion**: a file whose header cannot
  be read is handed to the router, which reports the real reason. That is what
  keeps the check from becoming a second parser that can disagree with the
  decoder, and a test asserts it.
- `tests/tcyr/budget.tcyr` — a 9th suite. Its cells assert allocation **costs**
  with real numeric bounds, not just return values: a budget test that only
  checked the error code would pass with the exhaustion vector wide open, which
  is the exact failure ADR 0007 held the surface back over.

### Behaviour changes

- An Adobe APP14 declaring `transform >= 2` now rejects with
  `CHITRA_ERR_UNSUPPORTED`. Such a file decoded to garbage before, so this is a
  correction, but it is a change.
- `source_color_type` returns `0x113` for an RGB-component JPEG where it
  previously returned `0x103`. Additive — `0x101` and `0x103` are unchanged —
  but a consumer testing `== 0x103` to mean "3-component JPEG" must test the
  low nibble instead.
- A GIF with a large logical screen and a small first frame now decodes where
  it was rejected. This is the repair, stated as a behaviour change because a
  consumer may have been relying on the rejection.

### Notes

- **The roadmap gains a 0.7.x arc built from the sweep**, not invented: 84
  deferments were catalogued across the decoders, the harnesses, CI and the doc
  tree, and each is now scheduled, marked a permanent scope guard, or marked a
  doc fix. See [`docs/development/roadmap.md`](docs/development/roadmap.md).
- **Not fixed here, and scheduled instead:** a JPEG truncated inside its
  entropy stream still decodes to fabricated MCUs, returns success, and reports
  `seen_iend = 1` — a field hardcoded to `1` on the JPEG, BMP and GIF paths, so
  the one accessor that exists to say "the stream ended cleanly" is a constant
  on three formats of four. Making it honest is a public behaviour change and
  belongs in a cut whose theme is the surface.

## [0.6.0] - 2026-08-24

**T.81 § A.2 non-interleaved JPEG scans decode — for a one-component frame.**
Through 0.5.3 a grayscale JPEG whose SOF0 declared `H > 1` or `V > 1` was
**rejected**, deliberately: chitra computed the interleaved geometry
unconditionally, the two layouts diverge as soon as the factors exceed 1, and
0.3.3 chose rejection over mis-rendering. This cut implements the layout, so
that rejection is reversed. **Multi-scan and partially-interleaved files
(`Ns < Nf`) remain deferred** — see [ADR 0006](docs/adr/0006-defer-jpeg-multiscan-resumption.md),
which records what a correct implementation owes and why a naive relaxation is
worse than the refusal.

This entry deliberately does **not** say "non-interleaved scans now decode".
Only the `Nf = 1` class does.

The implementation is an **effective-geometry collapse**, not a second decoder.
For a one-component frame the sampling factors are *inert*: § A.1.1's
`x_i = ceil(X · H_i / H_max)` collapses to `x_1 = X` because the lone component
**is** the maximum, so forcing the effective geometry to `H = V = 1` makes the
existing interleaved loop walk the non-interleaved layout exactly. It adds no
zero-fill and no containment tripwire, because `cpw = ceil(w/8) · 8` covers the
plane with **no unwritten margin** — the last block write lands at
`cpw·cph − 1` precisely — and a guard that cannot fire is worse than none.

**The oracle is unusually strong here, and it is external in both directions.**
Four libjpeg-turbo 3.2.0 files from one source image, at sampling 1x1 / 2x1 /
2x2 / 4x4, are each 372 bytes and differ in **exactly one byte** — the SOF0
sampling nibble — and `djpeg` decodes all four to the identical image. So the
reference-correct decode of an H>1 grayscale JPEG is provably its H=1 twin's
decode, established by an external encoder *and* an external decoder rather
than by chitra agreeing with itself. chitra now matches `djpeg -nosmooth` over
all 1536 bytes for every one of them.

**2,719 test assertions** (up from 2,478) across **8 suites**, **8,072,804 fuzz
assertions**, 0 failures.

### Added

- `tests/tcyr/jpeg_noninterleaved.tcyr` — a new suite (237 assertions) built on
  real libjpeg-encoded files, with the regeneration recipe in its header so the
  corpus is reproducible rather than mysterious. Its source pattern varies in
  **both** axes and gives each 8×8 block a distinct DC level, so a block placed
  in the wrong grid cell moves an asserted pixel instead of hiding in an equal
  sum. It includes an **exhaustive sweep of all 16 legal (H,V) pairs**, each
  asserted byte-for-byte against the control decode — the factors being inert
  is proved, not spot-checked.
- Two fuzz cases in `fuzz/fuzz_jpeg.fcyr` (+590,194 assertions): a **256-value
  sweep of the SOF0 sampling byte** (every value is now a live input, including
  the illegal ones that must still reject), and 100,000 entropy-mutation cases
  behind a non-interleaved header — a shape whose entropy bytes **never reached
  the bit-reader before**, because that header rejected. Worth stating
  precisely, because the intuitive claim is backwards: the collapsed grid walks
  6 data units for every legal `(H,V)` on the 24×16 fixture, *fewer* than the 8
  or 16 an interleaved reading of the same header would have walked. The new
  surface is a header shape that now decodes at all, not more work per file.

### Behaviour changes

Both directions, which is a first for this project — 0.3.3's entry established
the convention for newly-*rejecting* classes only.

**Newly accepting** (previously rejected, now decodes):

- A one-component JPEG declaring `H > 1` or `V > 1` — was `CHITRA_ERR_UNSUPPORTED`.
- A one-component JPEG whose `H · V` exceeds 10 — was `CHITRA_ERR_JPEG_SOF`,
  from a ΣH·V ≤ 10 cap applied frame-wide. T.81 § B.2.3 conditions that
  restriction on **`Ns > 1`**; it bounds an interleaved MCU, and a
  one-component frame has none. libjpeg agrees in both directions: its encoder
  refuses `-sample 4x4,2x2,2x2` interleaved ("Sampling factors too large for
  interleaved scan") and accepts the same factors non-interleaved. The cap is
  **conditioned, not removed**, and does not move — it stays at the SOF0 parse,
  once per file, before any geometry derives from those factors.

**Newly reclassified** (still rejected, different code):

- A baseline JPEG whose scans do not each carry every frame component now
  rejects with `CHITRA_ERR_UNSUPPORTED` (4) instead of `CHITRA_ERR_JPEG_SOS`
  (17). **The file is valid; chitra defers it.** Seventeen said "your file is
  malformed" about a file `cjpeg -scans` writes on request and `djpeg` reads
  back — and this rejection appeared in **no document in the tree** before now.
  A consumer switching on 17 for this class must move to 4.

### Fixed

- **`Ns = 0` was reported as a deferral rather than a malformed scan.** The old
  single `ns != ncomp` test lumped three different situations together; they
  are now three branches with their own codes. `Ns < 1` and `Ns > Nf` are
  validity failures (`CHITRA_ERR_JPEG_SOS`); `Ns < Nf` is the deferral. Neuter
  the `Ns < 1` branch and an `Ns = 0` file comes back as code 4 — chitra
  claiming it *declines* a file that is simply broken.
- `CHITRA_MAX_BLOCKS_PER_MCU`'s comment cited T.81 § A.2.2 for a rule that is
  § B.2.3. A wrong section number is invisible to `scripts/check-anchors.sh`,
  which can only see line drift.

### Security

- The `Ns > Nf` branch is kept although removing it changes no error code today
  (such a scan is caught downstream by the duplicate-selector guard with the
  same 17). It is what bounds the `seencs` **write index directly** — with it
  the selector loop runs at most `ncomp` times; without it the bound comes from
  the proxy "distinct SOF ids run out". Both are in bounds while `ncomp` is
  restricted to {1,3}; only the direct bound survives that being widened. The
  code comment says all of this, so nobody later "proves" it dead and deletes it.
- **Reachability proof for the conditioned ΣH·V cap, run in both directions**
  because this cut's only cap *loosening* is exactly where a guard silently
  becomes dead code. With the `ncomp > 1` wrapper removed, the 4x4 grayscale
  file rejects again with 14 (so the condition is doing the work). With the
  inner line removed entirely, a 3-component file declaring ΣH·V = 24 **decodes
  to garbage** — byte sum 282,048 against the correct 223,824 (so the cap is
  live, not dead). Both were run; the second is the one the 0.5.3 BMP finding
  says not to skip.
- A widely-repeated claim about this code is **false, and tested**: removing the
  `ns != ncomp` gate does *not* give chitra a reachable stack overflow via
  `seencs`. With the gate fully deleted and no replacement bound, `Ns = 200`
  rejects cleanly under both cycling-valid and ascending-distinct selectors,
  because the write index advances only on a distinct matched SOF id. It is
  recorded in ADR 0006 so a future cut does not hunt a corruption that cannot
  happen — and so the guard that *is* reachable after relaxation (`Ns < 1`,
  a wrong-output guard) is not mistaken for a memory-safety one.

### Deferred, with an ADR

- **The streaming / byte-budget decode entry point.** The roadmap asked for
  "additive surface, so it wants an ADR"; 0.6.0 ships the ADR and the
  measurement that shapes it, and 0.6.1 ships the surface.
  [ADR 0007](docs/adr/0007-byte-budget-surface-deferred.md) leads with what
  disqualified the obvious design: **a 15-byte JPEG that is refused,
  permanently and correctly, spends 22,096 bytes** — `chitra_jpeg_scan_markers`
  allocates the frame record, the quantization store and eight Huffman table
  records *before* the SOF0 check that refuses the file, and none of it comes
  back. Any probe reaching SOF0 through that function makes
  `decode_budget(src, len, 1, &err)` spend 22 KB and then say "over budget" —
  a memory-ceiling API that is itself a memory-exhaustion vector, reachable by
  an attacker who only ever gets refused. That is the 0.5.3 wrong-denominator
  lesson recurring inside the guard built to embody it. The named prerequisite
  is **lazy table allocation** in the existing parser (not a second parser,
  whose divergence from the real one is the failure it would be built to
  avoid), which also drops the refusal cost to ~336 bytes for *every* caller.

### Documentation

- **NEW** [`docs/architecture/005-alloc-reset-sankoch-hazard.md`](docs/architecture/005-alloc-reset-sankoch-hazard.md)
  — a reproduced upstream defect: calling the stdlib's `alloc_reset()` between
  decodes **corrupts memory and breaks the next PNG decode**, because sankoch
  memoizes its CRC-32 table as a raw pointer into the arena and cannot see the
  reset, so chitra's per-decode `crc32_init_table()` writes 16 KB through a
  dangling pointer. BMP and JPEG are unaffected — neither touches sankoch. The
  observed error code varies (7 and 1 both seen from the same bytes) with what
  now occupies the re-issued address, which is itself the diagnosis; the note
  documents the **mechanism**, not a code. Not fixable chitra-side: the guards
  are internal to sankoch and `lib/` is a vendored build artifact.
- **REVISED** [`docs/architecture/003`](docs/architecture/003-bump-allocator-no-free.md)
  — its allocation inventory predated BMP and GIF entirely (the real count is
  **30 sites across 9 modules**), and its recommendation to "reset the region
  between batches" is now flagged unsafe for PNG per 005. Gains the
  refusal-path allocation cost as a numbered fact.
- **REVISED** [`ADR 0004`](docs/adr/0004-jpeg-decode-model.md) gains a dated
  *Revised in 0.6.0* section; the existing 0.3.3 text is left intact so the
  decision history stays legible.
- **REVISED** [`docs/architecture/004`](docs/architecture/004-jpeg-decode-pipeline.md)
  documents the collapse, the exact-fit property, and the fact that exact fit
  **depends on the upsampler being a box filter** — a fancy filter reads `x+1`
  and would make an edge margin live again.
- The reference-verification rule is narrowed for JPEG in CLAUDE.md and
  CONTRIBUTING: `djpeg -nosmooth` is the primary oracle, and ImageMagick is a
  valid second one only for grayscale and 4:4:4. It differs from chitra on a
  4:2:0 file in 937 of 1536 bytes (fancy vs box chroma upsampling) — a filter
  difference that would otherwise send someone chasing a non-bug.

### Notes

- **No public function, struct offset, or error code changed.** `dist/chitra.cyr`
  stays ABI-additive; consumers re-pin mechanically.
- **No new benchmark row.** With the collapse, `H` and `V` do not affect block
  count or plane size for a one-component frame, so a `jpeg_gray_h2v2_256` row
  would measure the identical loop counts under a different name. The four
  existing `jpeg_*` rows are unmoved within host noise (`jpeg_gray_256`
  2.85 ms vs 2.83 ms), which is the expected result: this cut adds two
  branches taken once per decode and no zero-fill.

## [0.5.3] - 2026-08-24

**P-1 audit and repair cut — the first line-by-line audit of BMP and GIF.**
Those two formats shipped across 0.4.0–0.5.2 with known-answer suites,
reference cross-checks and heavy fuzzing, but no guard review. Full report:
[`docs/audit/2026-08-24-audit.md`](docs/audit/2026-08-24-audit.md).

**No memory-safety defect was found** — no OOB access reachable from a public
entry, no integer overflow into an allocation, no unterminated loop. That was
the expected shape: 0.5.2 alone had surfaced two silent BMP bugs that months of
fuzzing missed because neither was a crash, so this sweep weighted
**wrong-output** defects as heavily as memory safety. Seven of the nine
confirmed findings are exactly that.

**Every wrong-output finding was confirmed by decoding the same bytes with
ImageMagick.** The fuzzers had run millions of cases over this code without
flagging any of them.

**2,478 test assertions** (up from 2,416), **7,482,610 fuzz assertions**, 0
failures. Every repair carries a regression test verified to fail against the
pre-repair code.

### Fixed

- **32-bpp `BI_BITFIELDS` masks were parsed, validated, then ignored** unless
  the file also declared an alpha mask. A file whose red mask is the low byte
  decoded **with red and blue swapped** — chitra returned `(50,100,200)` where
  ImageMagick returns `(200,100,50)`. Masks now govern both packed depths
  unconditionally; whether the file also declares alpha is a separate question.
- **Mask fields were honoured under `BI_RGB`, rendering images invisible.**
  Microsoft is explicit that the V4/V5 masks are *"valid only if compression is
  BI_BITFIELDS"*, and real writers populate them anyway. A V4 `BI_RGB` file
  with a stale alpha mask over padding bytes decoded **fully transparent**.
  Masks are now read only under `BI_BITFIELDS` / `BI_ALPHABITFIELDS`. Present
  since 0.5.2.
- **`BI_RGB` default masks were injected into bitfields files**, inventing a
  layout the file never declared — and making the **"at least one colour
  channel" guard unreachable dead code**, because the defaults erased exactly
  the condition it tests. The 0.5.2 CHANGELOG claimed that guard rejects such
  files; it could not fire. Defaults now apply only when the file declared no
  masks, and a bitfields file declaring no colour channel rejects with
  `CHITRA_ERR_BMP_MASK`.
- **GIF transparent index was a stale function-scoped var.** A Graphic Control
  Extension applies to the graphic that follows it, so the last one before the
  image descriptor governs — including one that turns transparency **off**. The
  index was only ever set, never cleared, so an earlier GCE's value survived a
  later GCE that revoked it, keying pixels the file said were opaque. This is
  the `var`-is-function-scoped hazard, and what it costs in a long function.
- **GIF Graphic Control Extension block size was never validated.** It is fixed
  at 4 and every field after it was addressed by a fixed offset; a GCE
  declaring another size had chitra read the packed byte and transparent index
  from bytes that are not those fields.
- **Sub-byte grayscale tRNS compared the key at the wrong width** — a gap in
  0.3.3's H-1 repair, which fixed depth 8/16 but not the sub-byte path. A key
  of `0x0105` names no 4-bit sample, yet its low byte aliased onto a real one
  and keyed those pixels transparent.
- **tRNS ordering enforced two of the three rules its own comment claimed** — a
  gap in 0.3.3's H-8 repair. For a palette image tRNS must **follow PLTE**; its
  entries are per-palette-entry alphas and mean nothing before the palette
  exists (§ 5.6 / § 11.3.2). Note ImageMagick tolerates this ordering; chitra
  rejects it, consistent with its § 5.4 posture.
- **The LZW prefix-chain guard was looser than the buffer it protected**,
  permitting up to 4097 stores into a 4096-byte buffer. Unreachable in practice
  (the maximum real chain is ~4092) but a guard one looser than its buffer is a
  latent overflow, not a margin. The bound is now on the index itself.
- **A wild pointer on the RLE path.** `srow = data + y * stride` was computed
  where `stride` is meaningless, producing a pointer far past the input. Never
  dereferenced — but a pointer that survives only by never being used is
  latent, not safe.

### Security

- **Amplification caps for BMP-RLE and GIF.** PNG bounds inflate output against
  IDAT input and JPEG has had an output:input cap since 0.3.3; neither newer
  format got one. Demonstrated rather than argued: a **1,082-byte** RLE8 file
  and a **797-byte** GIF each declaring 4096×4096 decoded into ~64 MB the bump
  allocator never reclaims. New `CHITRA_MAX_BMP_RLE_RATIO` (4096:1) and
  `CHITRA_MAX_GIF_RATIO` (16384:1), each sized against the format's own best
  case — a solid 4096×4096 needs ~137 KB of RLE or ~13 KB of LZW, leaving 8.5×
  and 3.2× headroom. The GIF cap is deliberately looser than PNG's 1100:1
  because **LZW's legitimate compression of degenerate content is close to the
  bomb ratio**; it bounds the extreme case, not the merely aggressive one.
- Two follow-on defects **in the new caps** were found and fixed before
  release: padding defeated the BMP cap (appending 512 KB of junk raised the
  attacker's own allowance, so it now measures bytes actually **consumed**),
  and the GIF cap fired *after* the allocation it exists to prevent.

### Notes

- **Accepted risk, stated rather than quietly fixed:** a 2,116-byte 1-bit PNG
  declaring 4096×4096 decodes to 64 MB, and `CHITRA_MAX_INFLATE_RATIO` does not
  catch it because it bounds *inflated:IDAT* while the final RGBA is 32× the
  inflated scanlines. This is **not** repaired: that file is a complete, valid
  encoding of a solid image, so the bomb and the legitimate image are the same
  file shape and a ratio cap would reject valid PNGs. What distinguishes the
  BMP/GIF cases is that those bombs supplied *nothing* — 2 and 4 bytes for
  16.7 M pixels. The operative bound for PNG is `CHITRA_MAX_PIXELS`.
- No PNG or JPEG regression: all nine 2026-08-23 repairs are intact, and
  growing the router from two formats to four did not change routing for any
  PNG or JPEG input.
- `scripts/check-anchors.sh` caught three more drifted code citations
  introduced by this cut's own edits, on its second release since being added.

## [0.5.2] - 2026-08-24

**BMP channel masks, 16 bpp, and the V4/V5 headers.** The last of the 0.4.0
deferrals, landed as one cut because they are the same feature seen from three
angles: 16 bpp was deferred *because* of the masks, and the masks live in the
extended headers.

**This retires the 32-bpp alpha heuristic — for the files that declare a mask.**
That precision matters. When a header carries an alpha mask (V3+ or
`BI_ALPHABITFIELDS`), chitra now reads it instead of inferring. For plain 32-bpp
`BI_RGB` the fourth byte remains formally undefined and no mask says otherwise,
so the heuristic still governs there. Claiming the heuristic is simply "gone"
would be wrong.

### Added

- **`BI_BITFIELDS`** (and `BI_ALPHABITFIELDS`) — explicit per-channel bit masks
  at 16 and 32 bpp. Masks are read from inside the header for V2 and later, or
  from the DWORDs following a 40-byte `BITMAPINFOHEADER`.
- **16 bpp.** Deferred in 0.4.0 on the grounds that 5-5-5 was convention rather
  than declaration; with the mask machinery in place, `BI_BITFIELDS` declares
  the layout outright, and the `BI_RGB` default is **documented by Microsoft**
  as X1R5G5B5 — so applying it is reading the spec, not guessing.
- **`BITMAPV4HEADER` (108) and `BITMAPV5HEADER` (124)**, plus the V2 (52) and
  V3 (56) intermediates. All are `BITMAPINFOHEADER` with fields *appended*, so
  the common 40-byte prefix is parsed as before and only the channel masks at
  +40..+55 are additionally read. The color-space, gamma, rendering-intent and
  ICC-profile fields are **skipped, not guessed at**: chitra emits raw
  sRGB-ordered samples and performs no color management, so honouring a color
  space would be claiming a transform it does not do.
- `CHITRA_ERR_BMP_MASK` (33) — a mask that is non-contiguous, overlapping,
  wider than the pixel word, or leaves no color channel at all.
- **+155 test assertions** (`bmp.tcyr` 855 → 1,010), every pixel of every new
  fixture asserted against ImageMagick's decode of the same bytes. The V4 and
  V5 fixtures encode the same image, so they must decode identically.
- **+100,000 fuzz cases** — a channel-mask mutation mode that splices random
  DWORDs into the mask fields, since those four values drive every shift and
  width the pixel loop uses. BMP fuzz now 2,758,258 assertions, 0 failures.

### Fixed

- **Channel scaling used the wrong formula, twice.** Widening a 5- or 6-bit
  channel to 8 bits is **bit replication** — shift left and fill the vacated
  low bits with copies of the field's own high bits — not `v * 255 / max`.
  The first draft truncated (a 5-bit 16 became 131 instead of 132, every
  16-bit pixel one level low); round-to-nearest fixed that case but still
  disagreed at 6 bits (48 → 194, where the answer is 195). Only replication
  matches the reference at every width and value, because replication is what
  the hardware mapping actually is. Caught by cross-checking against
  ImageMagick; a whole-image color shift, not an edge case.
- **16 bpp was routed through the palette path.** `bpp < 24` had been a safe
  shorthand for "indexed" since 0.4.0 and stopped being one the moment 16 bpp
  landed — a packed-pixel depth was falling into the palette-lookup branch and
  failing with `CHITRA_ERR_BMP_PALETTE`. Narrowed to `bpp < 16`, with a test
  asserting a 16-bit image is not treated as indexed.

### Security

- **Masks are attacker-controlled and validated as such.** Each must be a
  single contiguous run of bits (`0xA800` names no channel any format
  produces); channels must not overlap (two claiming the same bit is a
  contradiction, not a blend); every mask must fit inside the pixel word (a
  24-bit mask on a 16-bpp image reads bits that are not there); and at least
  one color channel must be present, or the pixel names nothing. All reject
  with `CHITRA_ERR_BMP_MASK` at parse — an unvalidated width feeds a shift, and
  an unvalidated shift is how a decoder reads outside its own pixel.
- `BI_BITFIELDS` is rejected at depths where it is meaningless (anything other
  than 16 or 32 bpp), and an **unknown DIB header size** still rejects — the
  set of accepted sizes is an allow-list, not a lower bound.
- The mask DWORDs following a 40-byte header are bounds-checked against the
  input before they are read, and they push the implicit pixel-data offset
  along when the file-header offset is 0.

### Notes

- With 0.5.2 the BMP deferral list from 0.4.0 is **empty**. What remains
  refused is refused *permanently*, not deferred: `BI_JPEG` and `BI_PNG`, which
  would have a decoder re-enter itself through attacker-controlled data.

## [0.5.1] - 2026-08-24

**BMP run-length compression.** `BI_RLE8` and `BI_RLE4`, deferred in 0.4.0 with
`CHITRA_ERR_BMP_COMPRESSION`, now decode. This is the first of the two cuts
paying off the BMP deferrals; `BI_BITFIELDS`, 16 bpp and the V4/V5 headers
remain deferred to 0.5.2.

As the roadmap predicted, **the guards are the bulk of the work, not the
codec.** An RLE stream is a flat sequence of 2-byte opcodes — an encoded run,
or an escape for end-of-line, end-of-bitmap, absolute mode, or *delta*. Three
properties do the safety work:

1. **Termination is structural.** Every opcode consumes at least two bytes and
   the cursor only advances, so the loop cannot spin — there is no opcode that
   leaves the read position where it was.
2. **Every write is bounds-checked individually**, not per-run. A run whose
   count would carry it off the end of a row is **rejected, not clipped**:
   clipping would silently decode a different image than the file encodes.
3. **Delta is the sharp one.** It moves the write cursor by attacker-chosen
   `(dx, dy)` with no relation to what has been written, so it is checked
   against **both** dimensions at the jump rather than left to the per-write
   check — a delta far past the end followed by no writes should still be
   recognised as malformed, not silently accepted.

### Added

- `BI_RLE8` (8 bpp) and `BI_RLE4` (4 bpp) decode: encoded runs, absolute mode
  with its word-boundary padding, end-of-line, end-of-bitmap, and delta.
- `CHITRA_ERR_BMP_RLE` (32) — a corrupt RLE stream, distinct from
  `CHITRA_ERR_BMP_COMPRESSION`, which continues to mean "chitra does not
  implement this compression". A caller can now tell "your file is broken" from
  "chitra won't".
- **+561 test assertions** (`bmp.tcyr` 294 → 855). Coverage includes an
  **ImageMagick-encoded** RLE8 file, plus hand-built fixtures for RLE4 encoded
  runs, RLE8 absolute, RLE4 absolute and delta — every one cross-checked
  against ImageMagick's decode of the same bytes. The RLE4-encoded,
  RLE8-absolute and RLE4-absolute fixtures encode the **same image by three
  different opcode paths**, so they must decode identically; that is a check a
  single-fixture-per-feature suite would miss.
- **+200,000 fuzz cases** in `fuzz/fuzz_bmp.fcyr`: an RLE-stream-only mutation
  mode, and a **delta-splice** mode that deliberately injects escape-2 opcodes
  with random `(dx, dy)` rather than hoping random mutation produces one. BMP
  fuzz now runs 2,458,215 assertions, 0 failures.
- **A `bmp_rle8_256` benchmark** with a small run-length encoder in the harness.
  Its content is deliberately **blocky** rather than the gradient the other
  fixtures use: RLE exists for flat graphic content, and encoding a per-pixel
  gradient would produce almost entirely 1-length runs and measure a case
  nobody ships.

- **`scripts/check-anchors.sh`** — the docs cite code by `file.cyr:line`, and
  those numbers move whenever a guard is added above them. That rot had already
  needed hand-repair twice (the `png_chunks.cyr` anchors in 0.3.3, and the
  `png_filter.cyr` + `png_color.cyr` anchors in this cut, where three citations
  were pointing at a closing brace). The script prints every citation with the
  line it now points at and flags the ones landing on a brace or past
  end-of-file; it is wired into the closeout checklist rather than CI, because
  it cannot know what a line was *meant* to say. Dated `docs/audit/` reports are
  excluded — their anchors are a historical record, not a live claim.
- **Repaired 14 drifted code anchors** across `CLAUDE.md`, `SECURITY.md` and
  ADR 0002, found by the script above on its first run.

### Security

- A **top-down RLE DIB is rejected** (`CHITRA_ERR_BMP_HEADER`). Microsoft's
  own documentation says top-down DIBs cannot be compressed, and the reason is
  structural: the end-of-line escape counts rows from the bottom, so the two
  conventions have no consistent meaning together.
- **RLE is bit-depth specific** and a mismatch is rejected: `BI_RLE8` requires
  8 bpp, `BI_RLE4` requires 4 bpp. The run and absolute payloads mean different
  things at each depth, so decoding one as the other would silently produce a
  different image rather than fail.
- The compressed span cannot be computed in advance — that is the point of a
  run-length stream — so only its **start** is validated in the header. Every
  read the decode loop makes is bounds-checked individually, which is what
  makes the unbounded length safe rather than merely unchecked.

### Notes

- **Pixels no opcode reaches keep index 0.** An RLE stream is allowed to leave
  gaps: a delta jump skips pixels that are never written. chitra leaves them at
  index 0 rather than inventing a value, and **ImageMagick resolves them the
  same way** — which is what settled the semantics rather than assumption.
- Reference note: ImageMagick will not *write* `BI_RLE4` at all, so the RLE4
  fixtures are hand-built. They are still reference-*verified*, because
  ImageMagick reads them back correctly — the encoder gap does not compromise
  the check.

## [0.5.0] - 2026-08-24

**GIF decode — the fourth and last of the common raster formats.** chitra now
decodes PNG, JPEG, BMP and GIF, all to the same canonical RGBA8 `ChitraImage`,
behind one `chitra_image_decode` router.

**GIF decodes the FIRST FRAME only** — see
[ADR 0005](docs/adr/0005-gif-first-frame-only.md). GIF is the one format chitra
handles that describes a *sequence* rather than an image, and `ChitraImage` has
one `pixels` pointer, no frame count and no delay. Returning frame 1 keeps the
output contract every other format honours, so existing consumers gain GIF on a
re-pin with no code change. The cost is stated plainly rather than buried: an
*optimised* animation whose first frame is a background plate decodes to that
plate, not to what a viewer shows.

### Added

- **`src/gif_lzw.cyr`** — GIF's LZW decompressor: variable-width codes
  (`min_code_size + 1` up to 12 bits), LSB-first packing, mid-stream Clear
  handling, and the KwKwK self-referential case. This is the **only
  decompressor chitra implements itself** — PNG delegates DEFLATE to `sankoch`,
  and JPEG's entropy decode is Huffman, not dictionary-based. `sankoch` has no
  LZW, so there was nothing to delegate to.
- **`src/gif.cyr`** — the block walk and frame geometry:
  GIF87a/GIF89a headers, the Logical Screen Descriptor, global **and**
  per-image local color tables (the local table wins), the 4-pass row
  interlace, and transparency from a Graphic Control Extension. Unknown
  extension blocks are **skipped by their sub-block chain** rather than parsed,
  which is what makes an unrecognised extension harmless.
- New public surface, mirroring the existing formats:
  `chitra_gif_decode(src, len, err_out)`,
  `chitra_gif_decode_rgba8(src, len, w_out, h_out)`, and
  `chitra_gif_check_signature(src, len)`.
- **`chitra_image_decode` now sniffs four formats** — PNG magic, JPEG SOI,
  BMP `BM`, GIF `GIF8?a`, then `CHITRA_ERR_SIGNATURE`.
- `ChitraImage.src_ctype` gains the GIF sentinel **`0x300 | min_code_size`**,
  distinct from PNG's raw color_type, JPEG's `0x100 | ncomp` and BMP's
  `0x200 | bpp`.
- Four error codes (28–31): `CHITRA_ERR_GIF_HEADER`, `_GIF_LZW`,
  `_GIF_PALETTE`, `_GIF_NO_IMAGE`.
- **`tests/tcyr/gif.tcyr`** — 622 assertions, every pixel of every fixture
  asserted. Fixtures are **real GIFs produced by ImageMagick**, not hand-rolled
  by the same understanding that wrote the decoder.
- **`fuzz/fuzz_gif.fcyr`** — ~370,000 cases, **1,259,514 assertions**, 0
  failures, including an **LZW-stream-only** mutation mode that leaves the
  header intact so hostile bits land squarely in the decompressor.
- **A GIF benchmark** with a small greedy **LZW encoder** in the harness
  (`tests/bcyr/chitra.bcyr`). Writing an encoder was the honest option: a GIF
  benchmark built from literal codes alone would never make the decoder walk a
  dictionary chain, which is where GIF decode actually spends its time.
  Encoding happens outside the timed region. **43 ns/px** at 256×256 — the same
  ballpark as baseline JPEG, and 2× the cost of PNG RGBA8.

### Fixed

- **LZW KwKwK emitted the wrong bytes in the wrong order.** The
  self-referential case (`code == next_code`) must emit `string(prev)` followed
  by `first_char(prev)`. The expansion buffer is a reverse stack that the emit
  loop walks from the top down, so the trailing byte has to sit at the
  *bottom* — the first draft pushed it on top, and twice, producing one extra
  byte at the front of the run. Caught by the interlaced 8×8 fixture, where it
  shifted four pixels of one row; found and fixed before release. The trailing
  byte's value is not known until the chain walk reaches the root, so index 0
  is now reserved up front and filled afterwards.

### Security

- **The LZW decompressor is written against its three known attack shapes**,
  each documented at the point it is defended:
  - *Unbounded expansion* — output is capped at the frame's exact pixel count,
    so a few hundred bytes cannot expand past one screenful.
  - *Cyclic prefix chains* — dictionary entries are only ever added with
    `prefix < the index being written`, so chains strictly decrease and cannot
    cycle; the walk is **additionally** bounded by the dictionary size, because
    a guard you can reason about is worth less than one you cannot get past.
  - *Out-of-range codes* — a code above `next_code` has no entry and is
    rejected; the single legal exception (`code == next_code`) is handled
    explicitly.
- A truncated LZW stream **rejects** rather than zero-padding. JPEG zero-pads
  past end-of-data because a truncated scan still has a well-defined block to
  finish; LZW has no such notion, and padding would fabricate dictionary
  entries.
- The frame rect must lie inside the logical screen it claims to paint. A frame
  hanging off the canvas edge is rejected, not clamped — clamping would
  silently decode a different image than the file describes.
- Sub-block chains are walked with every length byte bounds-checked, and the
  gathered payload is capped at the input length, so a chain cannot make chitra
  hold more than the file itself.

### Notes

- **Uncovered canvas is transparent, not background-filled.** When the first
  frame is smaller than the logical screen, the area outside its rect is
  emitted as alpha 0. chitra did not decode those pixels; alpha 0 says exactly
  that, where a background fill would assert a color the frame never specified.
- Reference verification needed a tiebreak worth recording: ImageMagick's
  `-interlace line` GIF **writer** does not round-trip its own source, so
  agreement between two independent *readers* — ImageMagick's and a from-spec
  Python decoder — is what established the interlaced expectations rather than
  assuming the encoder preserved row order. The two agree pixel-for-pixel on
  every fixture.

## [0.4.0] - 2026-08-24

**BMP decode.** chitra gains its third format, normalizing Windows BMP to the
same canonical RGBA8 `ChitraImage` that PNG and JPEG already produce. This is
the format-agnostic name paying off: BMP joins on a plain `[deps.chitra]`
re-pin, with no rename and no change to the existing surface.

BMP is the simplest of the three decode paths — no entropy coding, no DEFLATE,
no DCT — and it benchmarks that way: **6 ns/px** at 24/32 bpp against PNG's
83 ns/px and JPEG's 43 ns/px for the equivalent 256×256 image. The difficulty
in BMP is not compression but framing, and four quirks drive the
implementation:

1. **Rows are stored bottom-up.** A positive header height means the file's
   first row is the image's *last* row. A negative height means top-down, and
   the magnitude is the height.
2. **Rows are padded to a 4-byte boundary**, so the stride is
   `((width * bpp + 31) / 32) * 4`, not `width * bytes-per-pixel`.
3. **Channels are B,G,R** — and the palette is B,G,R,reserved.
4. **The pixel data offset is a header field**, not "after the palette". It is
   authoritative, and there can be a gap.

Decoder output is verified **identical to ImageMagick** on all eight valid
fixtures — including the bottom-up/top-down pair, which must produce
byte-identical output from opposite storage orders.

### Added

- **`src/bmp.cyr`** — the BMP decoder. `BI_RGB` uncompressed at 1 / 4 / 8 bpp
  (palette-indexed, MSB-first packing), 24 bpp and 32 bpp; `BITMAPINFOHEADER`
  (40-byte) and `BITMAPCOREHEADER` (12-byte) DIB headers; both row orders; the
  BGRA palette.
- New public surface, mirroring the existing pairs exactly:
  `chitra_bmp_decode(src, len, err_out)`,
  `chitra_bmp_decode_rgba8(src, len, w_out, h_out)`, and
  `chitra_bmp_check_signature(src, len)`.
- **`chitra_image_decode` now sniffs three formats** — PNG magic, then JPEG
  SOI, then BMP `BM`, then `CHITRA_ERR_SIGNATURE`. Existing callers gain BMP
  support with no code change.
- `ChitraImage.src_ctype` gains the BMP sentinel **`0x200 | bpp`** — so `0x201`
  / `0x204` / `0x208` for the indexed depths, `0x218` for 24 bpp and `0x220`
  for 32 bpp. Distinct from PNG's raw color_type (0/2/3/4/6) and JPEG's
  `0x100 | ncomp`.
- Four error codes (24–27): `CHITRA_ERR_BMP_HEADER`, `_BMP_DEPTH`,
  `_BMP_COMPRESSION`, `_BMP_PALETTE`.
- **`tests/tcyr/bmp.tcyr`** — 294 assertions. Fixture pixel values are
  deliberately distinct per position, because a decoder that got the row order
  *or* the channel order wrong would still return the right *set* of pixels,
  just in the wrong places — only position-sensitive expectations catch that.
- **`fuzz/fuzz_bmp.fcyr`** — ~500,000 adversarial cases, **1,819,490
  assertions**, 0 failures. BMP has **no checksum of any kind**, so unlike PNG
  every mutation reaches the parser; the harness leans on that with a
  header-only mutation mode that keeps the file plausible so the header parser
  is always the thing under test. The hostile field that matters most is the
  pixel-data offset — it is the one header value that can point anywhere in or
  past the buffer.
- **Three BMP benchmarks** in `tests/bcyr/chitra.bcyr` (24 / 32 / palette-8 at
  256×256), fixtures generated and decode-verified before timing as with the
  other formats.

### Security

- Every BMP header field is validated **before** it is used to derive another,
  and every derived size is capped before anything is allocated: dimensions
  against `CHITRA_MAX_DIM` / `CHITRA_MAX_PIXELS`, `stride * height` against
  `CHITRA_MAX_RAW_BYTES`, the palette span and the whole pixel-data span
  against the input length. A lying pixel-data offset is a clean rejection,
  never an overread.
- **Palette indices are hard-rejected** against the declared entry count —
  the same posture as the PNG palette path, not a clamp.
- Deferred modes reject with distinct codes rather than half-decoding, per the
  posture [ADR 0004](docs/adr/0004-jpeg-decode-model.md) set for non-baseline
  JPEG: `BI_RLE8` / `BI_RLE4`, `BI_BITFIELDS`, 16 bpp, and the
  `BITMAPV4`/`BITMAPV5` header extensions. **`BI_JPEG` and `BI_PNG` are
  refused on their own merit** — honouring them would have a decoder re-enter
  itself, which is a recursion surface worth declining outright rather than
  bounding.
- `planes != 1` is treated as a malformed header, not a feature — there has
  never been a multi-plane BMP in the wild.

### Notes

- **32 bpp `BI_RGB` alpha is a documented heuristic.** The fourth byte is
  formally *undefined* for `BI_RGB` — alpha only becomes official with
  `BI_BITFIELDS` / V4 masks, which are deferred. Writers disagree in practice:
  some store real alpha, others leave it zero as padding. Trusting it blindly
  renders the padding-zero files fully invisible; ignoring it discards real
  alpha. chitra looks first: if *every* fourth byte is zero the field is
  padding and the image is opaque, otherwise it is alpha and is honoured.
  **ImageMagick makes the same call**, which is what settled it.
- 16 bpp is deferred rather than guessed: without `BI_BITFIELDS` the channel
  layout is 5-5-5 by convention only, and honouring a convention while
  refusing the header that declares it would be exactly the kind of guess this
  project rejects elsewhere.

## [0.3.3] - 2026-08-23

**P-1 audit, hardening and repair cut.** A ten-lens adversarial sweep of both
decode paths — each finding put to two independent skeptics before it was
accepted — plus the repair of everything confirmed, chitra's **first in-tree
fuzz harnesses**, and its **first benchmark harness**. Between them the cut
closes **both** remaining v1.0 hardening gates. Full report: [`docs/audit/2026-08-23-audit.md`](docs/audit/2026-08-23-audit.md).

**No memory-safety defect was found.** No OOB read, OOB write, or integer
overflow into an allocation. The entropy bounds, Adam7 geometry, plane-write
indices, signed-shift discipline and palette/span validation were all examined
closely and found correct — see § 2 of the report. Everything below is a
correctness, conformance, resource or defence-in-depth repair.

Every repair carries a regression test that was **verified to fail against the
pre-repair code**. **784 test assertions** (up from 728), and **3,464,838 fuzz
assertions over ~1,000,000 decode cases** in ~10 s, 0 failures — clearing the
roadmap's *10⁶ iterations clean* v1.0 criterion outright. First recorded
decode baseline (this host, 256×256): PNG rgba8 **83 ns/px**, gray8 and
palette8 **154 ns/px**, Adam7 rgba8 **128 ns/px**; JPEG grayscale
**43 ns/px**, 4:2:0 **91 ns/px**, 4:4:4 **145 ns/px**.

### Behaviour changes (no API change)

No public signature, struct offset or symbol changed — `dist/chitra.cyr` is
ABI-identical, so mabda and kii re-pin mechanically. But four input classes
that previously **decoded** now **reject**, deliberately. Each was producing
either wrong pixels or unbounded work, so rejection is the correction, not a
regression — listed here so consumers are not surprised:

- A single-component JPEG whose lone component has `H > 1` or `V > 1` →
  `CHITRA_ERR_UNSUPPORTED` (previously decoded to fabricated content).
- A JPEG whose declared RGBA output exceeds 4096× its file size →
  `CHITRA_ERR_DIMENSIONS` (previously decoded at unbounded, unreclaimable
  memory cost).
- A PNG carrying an unknown **critical** chunk → `CHITRA_ERR_UNSUPPORTED`
  (previously the chunk was skipped and the image rendered anyway, contrary
  to § 5.4). Unknown **ancillary** chunks are unaffected.
- A PNG with a duplicate tRNS, a post-IDAT tRNS, or a PLTE hidden behind a
  zero-length IDAT → `CHITRA_ERR_BAD_CHUNK`.

### Added

- **`fuzz/fuzz_png.fcyr` + `fuzz/fuzz_jpeg.fcyr`** — the first in-tree
  adversarial-input harnesses, run by `make fuzz` (= `cyrius fuzz`) and wired
  into `make test-all`. They assert **two** invariants, not one: *survival*
  (the decoder returns on any byte sequence) and *contract* (failure returns 0
  **and** sets `*err_out` to a non-zero `ChitraErr`; success leaves it 0). The
  second is what a crash-only fuzzer misses, and it matters because mabda maps
  `ChitraErr` straight onto `GpuErr`. Cases: random bytes, signature-prefixed
  garbage driving the chunk/marker walk, bit-flipped fixtures, full truncation
  sweeps, degenerate and negative lengths, and — for JPEG — **entropy-segment
  -only mutation** against both the hand-built 8×8 and the real ImageMagick
  16×16 gradient, so hostile bits reach the bit-reader and `DECODE` behind a
  valid header. `fuzz_jpeg` opens with a self-check asserting its fixtures
  decode and its entropy span is actually wide enough to mutate: the first
  draft silently exercised a 4-byte span, and a fuzz harness that no-ops is
  worse than none.
- **`tests/bcyr/chitra.bcyr`** — the first benchmark harness, run by
  `make bench`, closing the second v1.0 gate. It **generates its own fixtures
  at realistic sizes** rather than timing the in-tree test fixtures: those are
  2×2 to 16×16 by design, so benchmarking them would report fixed overhead
  (allocation, header parse, table build) and call it throughput. PNG fixtures
  are real scanlines run through sankoch's `zlib_compress`, so decode
  exercises the genuine inflate + unfilter path; Adam7 fixtures are
  interleaved with chitra's **own** pass-geometry helpers, so encoder and
  decoder cannot disagree about the layout. JPEG fixtures are assembled by an
  in-harness MSB-first bit writer (0xFF stuffing included) over the Annex K
  DC luminance table plus a compact AC table, emitting real DC **and** AC
  coefficients per block so `DECODE`/`RECEIVE`/`EXTEND` actually run.
  **Every generated fixture is decode-verified against the generator before
  it is timed** — a benchmark that silently measures a rejected input is
  reporting the cost of the error path. Sabotaging the generator was checked
  to abort the run and make `bench-csv.sh` refuse to record.
  Covers PNG gray8 / rgb8 / rgba8 / palette8 / rgba16 / Adam7 and JPEG
  grayscale / 4:4:4 / 4:2:2 / 4:2:0 at 256×256, plus a 16×16 fixed-cost pair.
- `scripts/bench-csv.sh` + `bench-history.csv` — stamps each result with
  timestamp / commit / branch and appends it, so the committed series is
  reproducible rather than hand-typed. `make bench-record` wraps it.
  Deliberately **not** part of `make test-all`: benchmark numbers are host-
  and load-dependent, and gating CI on them would be a flake source.
- `make fuzz` and `make bench` targets; `make lint` and `make fmt-check` now
  also cover `fuzz/*.fcyr` and `tests/bcyr/*.bcyr`.
- `CHITRA_MAX_JPEG_RATIO` (4096:1) — the JPEG analogue of the PNG path's
  `CHITRA_MAX_INFLATE_RATIO`. See *Security* below.

### Fixed

- **Depth-16 tRNS color key compared at the wrong width**
  ([`png_color.cyr`](src/png_color.cyr), color types 0 and 2). chitra reduces
  16-bit samples to their high byte, and the tRNS comparison was done at that
  reduced width — so a grayscale key of `0x1234` also keyed every sample from
  `0x1200` to `0x12FF` (and, for truecolor, 2^24 colors instead of one). The
  spec keys one exact value (§ 11.3.2). Key and sample are now both assembled
  at full 16-bit width. Depth 8 is unchanged, except that an out-of-range key
  now correctly matches nothing instead of aliasing onto its low byte.
- **Single-component JPEG scans decoded with interleaved MCU geometry**
  ([`jpeg.cyr`](src/jpeg.cyr)). T.81 § A.2 makes a one-component scan
  non-interleaved. chitra computed the interleaved geometry unconditionally;
  the two coincide only when the lone component has `H = V = 1` (what every
  real grayscale encoder emits, and what every existing fixture used). At
  `w=24, H=2` chitra pulled 4 blocks where T.81 wrote 3 — the surplus
  zero-padded by the bit reader into fabricated content, with no error raised.
  chitra does not implement the non-interleaved layout, so it now **rejects**
  with `CHITRA_ERR_UNSUPPORTED` rather than mis-rendering — the same
  defer-don't-half-implement posture as the non-baseline SOF modes.
- **`chitra_err_new` inverted its own contract on allocation failure**
  ([`error.cyr`](src/error.cyr)). The 16-byte allocation was unchecked, so on
  failure it stored through a **null pointer** and returned **0** — which every
  caller reads as *no error*, inverting the failure contract at the exact
  moment a failure must be reported, on every error path including OOM. It now
  falls back to a BSS-resident `ChitraErr` and never returns 0.
- **Entropy bit reader rejected valid files with 0xFF fill bytes**
  ([`jpeg_huffman.cyr`](src/jpeg_huffman.cyr)). T.81 § B.1.1.2 permits any
  number of `0xFF` fill bytes before a marker; the reader treated the second
  as a marker code, so a well-formed `FF FF D0` restart stream was rejected.
  The header marker walk already handled this correctly — only the entropy
  side was missing it. Both sides now collapse the run.
- **ZRL overrun reported a corrupt block as a clean decode**
  ([`jpeg_huffman.cyr`](src/jpeg_huffman.cyr)). A ZRL run past coefficient 63
  fell out of the AC loop as success, while the equivalent run overrun beside
  it was rejected. It now rejects with `CHITRA_ERR_JPEG_ENTROPY` too.
- **Marker classifier treated non-segment markers as length-bearing**
  ([`jpeg_markers.cyr`](src/jpeg_markers.cyr)). SOI, the `0x00` stuffing byte
  and the whole T.81 Table B.1 reserved range `0x02`–`0xBF` fell through to
  "skip by length", so the walk read the next two stream bytes as a segment
  length and skipped that far — a parser desync steered by attacker bytes.
  All three now reject with `CHITRA_ERR_JPEG_MARKER`.
- **PNG chunk-ordering guards were incomplete**
  ([`png_filter.cyr`](src/png_filter.cyr)): the PLTE-after-IDAT guard tested
  `idat_total > 0` and was therefore defeated by a spec-legal **zero-length
  IDAT**; and tRNS had no ordering or duplicate guard at all, so a second tRNS
  silently overwrote the first captured span and a post-IDAT tRNS was honoured
  against already-committed pixels. Both now use an explicit `seen_idat` flag
  and reject per § 5.6 / § 11.3.2.
- **Unknown critical chunks were silently skipped**
  ([`png_filter.cyr`](src/png_filter.cyr)). PNG § 5.4 requires a decoder that
  does not recognise a **critical** chunk to abort — such a chunk by definition
  changes how the image is to be interpreted. Now rejected via the ancillary
  bit with `CHITRA_ERR_UNSUPPORTED`. Unknown **ancillary** chunks stay
  skippable, and a dedicated control test asserts the image still decodes so
  this cannot silently become blanket rejection.

### Security

- **JPEG decompression-bomb cap.** The PNG path has always bounded inflate
  output against IDAT input at `CHITRA_MAX_INFLATE_RATIO`; the JPEG path had
  **no analogue**, and needs one *more* than PNG does — the entropy bit reader
  zero-pads past end-of-data, so a hostile file needs no scan payload at all
  and the declared SOF0 geometry alone drives the work. A ~150-byte file
  declaring 4096×4096 allocates ~67 MB of RGBA plus planes and runs hundreds
  of thousands of IDCT blocks; because the bump allocator never reclaims, this
  is **cumulative across decodes**, so a handful of such files exhausts a
  long-running consumer. Demonstrated empirically, not merely argued: with the
  cap disabled a 150-byte fixture decodes to a full 4096×4096 image. Now
  bounded by `CHITRA_MAX_JPEG_RATIO` (4096:1) before any plane is allocated —
  roughly 6× headroom over the most compressible real image, three orders of
  magnitude below the geometry-only bomb. A companion test asserts both real
  fixtures still decode, since a cap that rejects legitimate images would be
  worse than the bug.
- **Constant data no longer owns a failure mode.** The JPEG zig-zag map was
  built into an unchecked `alloc(512)` that wrote 64 values through a null
  pointer on failure; it now lives in BSS with no allocation at all
  ([`jpeg_idct.cyr`](src/jpeg_idct.cyr)).
- **Huffman table storage is zeroed**, matching the quant storage beside it
  ([`jpeg_markers.cyr`](src/jpeg_markers.cyr)). `JF_HUFF_PRESENT` already
  gated every selector against a table a DHT actually defined, so this closes
  an asymmetry rather than a live bug.

### Changed

- Removed the orphaned `_chitra_plte_entry_count` helper from
  [`png_color.cyr`](src/png_color.cyr) — defined, documented, and never called.
- `build/chitra_smoke` 551,320 → 559,656 bytes; `dist/chitra.cyr`
  124,651 → 133,286 bytes (3,075 lines).

## [0.3.2] - 2026-08-23

Toolchain catch-up release. No decode-path behaviour changes — the PNG and
JPEG matrices are byte-for-byte what 0.3.1 shipped; **728 assertions across
5 suites, 0 failures**.

### Changed

- cyrius pin 6.5.27 -> **6.5.35**. `lib/` re-vendored from the 6.5.35 stdlib
  snapshot (108 `.cyr` files), which clears the two drift warnings the 0.3.1
  build emitted: the shadow-lib mismatch (`patra` 1.13.0 vendored vs 1.13.8
  pinned) and the `pins 6.5.27 but cycc is 6.5.35` toolchain-drift note.
  `build/chitra_smoke` unchanged at 551,320 bytes — verified byte-identical
  when compiled by both the 6.5.27 and the 6.5.35 `cycc` against this tree.
  (The 555,416 figure the 0.3.1 entry records does not reproduce here; it
  was measured against that cut's `lib/` vendoring, not this one.)
  `dist/chitra.cyr` 124,630 -> 124,651 bytes (2,925 lines).
- Formatter reflow for 6.5.35's `cyrfmt`, which indents wrapped continuation
  lines +2 relative to the statement: `src/png_chunks.cyr`,
  `src/png_filter.cyr`, `tests/tcyr/error.tcyr`. **Whitespace only** — no
  token changed, and the suite is green before and after.

### Fixed

- `chitra_version()` returned **300** on 0.3.1 — the release bumped
  `VERSION`, `cyrius.cyml`, `CHANGELOG.md`, and `README.md` but left the
  hand-maintained packed literal in [`src/png.cyr`](src/png.cyr) at its
  0.3.0 value, so every consumer probing the version saw a release-behind
  number. Now returns **302**, and `tests/tcyr/error.tcyr` asserts it.

### Added

- `scripts/version-check.sh` (= `make version-check`) now gates
  `chitra_version()` against `VERSION`, packing `major*10000 + minor*100 +
  patch` and diffing it against the literal parsed out of `src/png.cyr`.
  This is the check that would have caught the 0.3.1 drift above; the OK
  line now names all five sources of truth. The check is pre-release-safe:
  it strips a `-rc.N` / `-beta.N` / `-alpha.N` suffix before packing (the
  release workflow's tag filter accepts those and requires `VERSION == tag`),
  and a malformed `VERSION` yields a clean `FAIL:` line rather than aborting
  the script under `set -euo pipefail`.

### Documentation

- Doc-drift sweep against the current tree. `docs/development/state.md`
  refreshed from measured numbers (it had been stuck at 0.3.0 / pin 6.2.44).
  Corrected: the `chitra_image_decode` router description, which claimed
  unrecognized bytes fall through to `chitra_png_decode` — the router
  actually tries PNG magic, then JPEG SOI, then rejects with
  `CHITRA_ERR_SIGNATURE` ([`jpeg.cyr`](src/jpeg.cyr) — line anchor dropped:
  the router grew to four formats after this entry was written); the
  `getting-started` error-code table, which stopped at 12 and omitted every
  JPEG code 13-23, and named the success constant `CHITRA_ERR_OK` rather
  than `CHITRA_OK`; the `make test` suite list, which omitted `jpeg.tcyr`
  (203) so its counts summed to 525 rather than 728; the `[deps.chitra]`
  example, pinned at 0.3.0; two stale `src/png_chunks.cyr` line anchors in
  [`docs/adr/0002`](docs/adr/0002-security-model.md) and `SECURITY.md`
  (`:184` -> `:196`, `:210` -> `:222`); the architecture module-map include
  order, which predated the four JPEG modules; and CLAUDE.md's
  decompression-bomb checklist item, which conflated the IDAT *input*
  accumulator cap (-> `CHITRA_ERR_OOM`) with the IHDR-derived *output* size
  caps (-> `CHITRA_ERR_DIMENSIONS`).
- Stale `src/error.cyr` enum comments corrected — a drift item tracked open
  since 0.2.1. `CHITRA_ERR_INTERLACE` said "single-pass only" and
  `CHITRA_ERR_BIT_DEPTH` said "bit_depth != 8"; both are validity
  rejections, not capability limits (Adam7 and every spec-legal depth
  decode). Their `chitra_err_name` strings still read as capability limits;
  rewording them changes public output, so that is deferred to the v1.0 API
  freeze.

## [0.3.1] - 2026-08-17

### Changed

- cyrius pin 6.2.44 -> **6.5.27**, matching the rest of the AGNOS desktop stack. Build 370,776 -> 555,416 bytes; 5/5 green.

## [0.3.0] — 2026-06-27

**JFIF baseline JPEG decode.** chitra gains a full baseline JPEG decoder —
grayscale + YCbCr, 4:4:4 / 4:2:2 / 4:2:0 chroma subsampling, and restart
markers — normalizing to the same canonical RGBA8 surface PNG produces, plus a
format-sniffing `chitra_image_decode` entry. Decoder output is verified
**byte-identical to ImageMagick** on a real baseline JPEG with AC content.
Non-baseline modes (progressive, arithmetic, 12-bit, hierarchical/lossless,
CMYK) are cleanly rejected with distinct error codes. See
[`docs/proposals/jpeg-baseline-decoder.md`](docs/proposals/jpeg-baseline-decoder.md)
and [`docs/adr/0004-jpeg-decode-model.md`](docs/adr/0004-jpeg-decode-model.md).

### Added
- **JPEG marker framing (bite 1)** — `src/jpeg_markers.cyr`:
  `chitra_jpeg_check_signature` (SOI), `chitra_jpeg_scan_markers` (SOI →
  segment walk → SOS, parsing the SOF0 frame header), and a `_cur_u16_be`
  cursor helper. Non-baseline modes (progressive, arithmetic, 12-bit,
  hierarchical/lossless, 4-component CMYK) are rejected with distinct error
  codes — the defer-don't-half-implement posture. 11 new `CHITRA_ERR_JPEG_*`
  codes (13–23). `tests/tcyr/jpeg.tcyr`: +28 assertions (suite total 553).
- **JPEG SOF0 components + DQT (bite 2)** — the marker scan now parses the SOF0
  per-component sampling factors (Hi/Vi, quant-table selector, max H/V) and DQT
  quantization tables into `ChitraJpegFrame`, with the baseline security guards:
  sampling factors clamped to 1..4 (rejecting 0 — the CVE-2018-11212
  divide-by-zero), duplicate component ids rejected, and ΣHi·Vi ≤ 10 enforced
  before any MCU geometry is derived. `jpeg.tcyr`: +27 assertions (suite total 580).
- **JPEG Huffman tables (bite 3)** — new `src/jpeg_huffman.cyr`: the canonical
  Huffman decode-table representation (`mincode`/`maxcode`/`valptr`/`huffval`)
  and its construction from a DHT's BITS + HUFFVAL (ITU-T T.81 Annex C + F),
  with over-subscription rejection. `jpeg_markers.cyr` parses DHT segments
  (`Tc ∈ {0,1}`, `Th < 4`, Σcounts ≤ 256, in-bounds) and builds up to 4 DC + 4
  AC tables into frame storage. `jpeg.tcyr`: +24 assertions verifying the built
  table against the standard Annex K.3.3 DC-luminance codes (suite total 604).
- **JPEG entropy decode (bite 4)** — `jpeg_huffman.cyr` gains the entropy
  bit-reader (MSB-first, `0xFF00` byte-unstuffing, marker detection with
  zero-padding past a marker), the Annex F `DECODE` procedure, `RECEIVE`/`EXTEND`
  sign recovery, and `_jpeg_decode_block` decoding one 8×8 block's 64 zig-zag
  coefficients (DC differential + AC run/size with ZRL and EOB). `jpeg.tcyr`:
  +27 assertions including a full block decoded from a hand-encoded stream
  (suite total 631).
- **JPEG dequant + IDCT (bite 5)** — new `src/jpeg_idct.cyr`: the zig-zag→
  natural index map, dequantization, the committed libjpeg `jpeg_idct_islow`
  integer fixed-point 8×8 inverse DCT (ADR 0004), and the `+128` level-shift
  with `[0,255]` clamp. DESCALE uses signed round-to-nearest division (Cyrius
  `>>` is logical, not arithmetic). `jpeg.tcyr`: +18 assertions — zig-zag table,
  DC-only known-answers (`round(D/8)+128` with high/low clamps), and dequant
  scaling (suite total 649).
- **JPEG grayscale decode, end-to-end (bite 6a)** — new `src/jpeg.cyr` with the
  public `chitra_jpeg_decode(src, len, err_out) -> ChitraImage`. Parses the SOS
  scan header (component Td/Ta selectors; baseline Ss=0/Se=63/Ah=Al=0), runs the
  MCU loop for a single-component grayscale image (1 data unit per MCU), places
  IDCT'd 8×8 blocks into the component plane, crops to the image dimensions, and
  emits canonical RGBA8 (R=G=B=gray, A=255). `source_color_type` carries the
  JPEG sentinel `0x100 | num_components`. `jpeg.tcyr`: +17 assertions decoding a
  complete hand-built 8×8 (and cropped 5×5) grayscale JPEG to pixels (suite 666).
- **JPEG YCbCr 4:4:4 decode (bite 6b)** — `chitra_jpeg_decode` now handles
  3-component baseline JPEG with no chroma subsampling (all Hi=Vi=1): the MCU
  loop decodes Y/Cb/Cr planes (one data unit each per MCU, independent DC
  predictors), then a fixed-point full-range BT.601 YCbCr→RGB color pass
  (libjpeg jdcolor constants) emits RGBA8. `source_color_type` = `0x103`.
  `jpeg.tcyr`: +18 assertions — direct YCbCr→RGB known-answers (incl. clamp) and
  a complete hand-built 8×8 4:4:4 JPEG decoded to pixels (suite total 684).
- **JPEG chroma subsampling + restart markers (bite 7)** — the grayscale and
  4:4:4 paths are unified into one subsampling-aware `_jpeg_decode_scan` handling
  arbitrary per-component Hi/Vi: the MCU is max_h×max_v data units, each
  component decodes Hi×Vi blocks into its own subsampled plane, then box-upsamples
  to full resolution (so 4:2:2 / 4:2:0 / general sampling all work). DRI is parsed
  and RST0–7 restart intervals reset the DC predictors and byte-align the entropy
  stream (`_jpeg_br_restart`). `jpeg.tcyr`: +16 assertions — a 4:2:0 8×8 decode
  and a 16×8 restart-interval decode across two MCUs (suite total 700).
- **JPEG public API + format dispatch + real-image e2e (bite 8)** — public
  `chitra_jpeg_decode_rgba8` convenience wrapper and `chitra_image_decode`
  (signature-sniffing PNG-vs-JPEG router). `chitra_version()` → 300, `VERSION` →
  0.3.0, manifest description updated, and the JPEG `src_ctype` sentinel
  documented in `png.cyr`. `jpeg.tcyr`: +24 assertions including a real
  ImageMagick-encoded 16×16 baseline gradient decoded **byte-identical** to the
  reference (validates the real Annex K Huffman tables + AC entropy), the rgba8
  wrapper, and dispatch routing (suite total 724).
- **Hardening (bite 9)** — DC magnitude category bounded to 0..11 and AC size
  to 0..10 (8-bit baseline maxima); duplicate SOS component selector (`Cs`)
  rejected; source doc-drift comments corrected. `jpeg.tcyr`: +4 assertions
  (suite total 728).

### Security
- **First JPEG-decoder security audit**
  ([`docs/audit/2026-06-27-audit.md`](docs/audit/2026-06-27-audit.md)) —
  finder → adversarial-verify per module against the libjpeg / stb_image /
  jpeg-decoder CVE corpus. Verdict: the baseline decoder is **memory-safe**
  (no reachable out-of-bounds read/write, integer overflow, or
  divide-by-zero); all 81 guards confirmed present; the CVE-class checklist is
  fully covered (10 PRESENT, 2 N/A via baseline rejection). Two LOW
  spec-laxity items were fixed in this cut (see Hardening above); truncation
  detection and in-tree fuzz / benchmark harnesses are documented and deferred
  to v1.0.

## [0.2.1] — 2026-06-26

**Sub-byte bit depths 1/2/4 + Adam7 interlace** — completes the PNG
bit-depth/interlace matrix (a direct continuation of the 0.2.0 depth-16
work). chitra now decodes every depth × color-type × interlace combination
the PNG spec permits. The depth-8/16 non-interlaced path is unchanged
(byte-for-byte).

### Added
- **Sub-byte depths 1/2/4** for grayscale (ct0) and palette (ct3) — the
  only color types the spec permits below depth 8 (§ 11.2.2 Table 11.1).
  Samples are MSB-first packed with rows padded to a byte; grayscale scales
  to 8-bit (×255/85/17), palette indexes the PLTE. The IHDR gate now
  enforces the full validity table; ct2/4/6 at a sub-byte depth still
  reject as `CHITRA_ERR_BIT_DEPTH`.
- **Adam7 interlace** (§ 8) — the 7-pass reduced images are each filtered
  independently and deinterlaced into the same dense, byte-padded buffer
  the non-interlaced path produces, so the color pass is interlace-agnostic.
  Works for every color type/depth, including the sub-byte bit-scatter case.
- New unfilter stride is `ceil(channels*depth/8)` (≥1), and row size is
  `ceil(width*channels*depth/8)` — correct for sub-byte packing.
- Test suites split out: `tests/tcyr/subbyte.tcyr` (143 assertions —
  gray/palette at 1/2/4, multi-row padding, ct2-depth4 reject) and
  `tests/tcyr/interlace.tcyr` (35 — Adam7 cross-checked against the trusted
  non-interlaced decode for 7 color/depth/odd-dimension cases). Fixtures
  are ImageMagick-generated (independent reference codec) or python-packed
  and cross-checked against ImageMagick. Also folded in the deferred
  depth-16 ct4/ct6/ct0-tRNS fixtures from 0.2.0. Suite: **525 assertions**.

### Changed
- `chitra_version()` → 201. `ChitraPngRaw` widened 96→104B (internal —
  adds an interlace slot; not the public `ChitraImage`).
- `dist/chitra.cyr` regenerated.

### Hardened (adversarial-review follow-ups, all low-severity)
- IHDR **compression-method (byte 10) + filter-method (byte 11)** are now
  validated — anything other than method 0 (the only spec-legal value)
  rejects as `CHITRA_ERR_UNSUPPORTED` instead of silently mis-decoding.
- The color pass re-asserts the dimension caps (`MAX_DIM`/`MAX_PIXELS`)
  before its width×height multiplies — defense-in-depth so it is overflow-
  safe even on a hand-built raw (unreachable via `chitra_png_decode`, which
  caps in `parse_raw`).

### Removed
- The 0.1.0/0.2.0 `interlace`/`depth1` *rejection* tests (those inputs are
  now decoded, not rejected).

## [0.2.0] — 2026-06-26

**Bit depth 16 + kii guard-parity backport.** This is the release that
makes chitra a strict superset of kii's native PNG decoder, so kii can
adopt chitra (the "PNG re-fold") with zero capability loss. No change to
the depth-8 path — every existing decode is byte-for-byte identical.

### Added
- **16-bit decode** for color types 0/2/4/6. Each big-endian 16-bit
  sample truncates to its **high byte** on the way to canonical RGBA8 —
  the same lossy 16→8 reduction kii's terminal path used, so rendered
  output is unchanged. The IHDR gate now accepts `bit_depth ∈ {8,16}`;
  `bps = bit_depth/8` threads through the size math, the five unfilter
  predictors (`bpp = channels*bps`), and the color pass.
- `chitra_image_seen_iend(img)` — 1 if an IEND chunk closed the stream,
  0 for a tolerated clean IEND-less end (spec § 5.3). Lets a consumer
  warn while still using the pixels. Backed by a new `RAW_SEEN_IEND`
  slot on `ChitraPngRaw`.
- `chitra_image_source_color_type(img)` — the pre-normalization PNG
  color_type (0/2/3/4/6), so a consumer can report the original format
  even though pixels are normalized to RGBA8.
- `CHITRA_ERR_NO_IDAT` (12) — a structurally valid PNG with zero IDAT
  now reports this distinct code instead of collapsing into
  `CHITRA_ERR_DIMENSIONS`.
- Test fixtures + assertions for all of the above (depth-16 RGB None and
  Sub/Up-filtered, depth-16 grayscale, ct3+depth16 rejection, depth-1
  rejection, NO_IDAT, non-zero IEND, seen_iend both directions, source
  color_type). Suite: error 17→20, png 232→302.

### Changed / Hardened
- **IEND-must-be-zero-length** guard: an IEND chunk with a non-zero
  length is now rejected as `CHITRA_ERR_BAD_CHUNK` (spec § 11.2.5) —
  backported from kii (its M8 chunk-ordering FSM).
- `ChitraImage` widened 32B → 48B (seen_iend at +32, source color_type
  at +40). **ABI-additive**: width/height/pixels/channels keep their
  0.1.x offsets, so mabda's accessors are unaffected.
- `chitra_version()` re-based to `major*10000 + minor*100 + patch`
  (0.2.0 → 200); the prior comment's arithmetic was self-inconsistent.
- `dist/chitra.cyr` regenerated via `cyrius distlib`.

### Deferred (tracked)
- **0.2.1** — sub-byte depths 1/2/4 and Adam7 interlace (the remainder
  of the bit-depth matrix; a direct continuation of this depth-16 work).
  Both still reject loud today.
- **0.3+** — JPEG.

## [0.1.1] — 2026-06-26

Toolchain + dependency refresh. **No functional change to the decoder** —
the PNG → canonical RGBA8 path, security guards, and public API
(`chitra_png_decode` / `chitra_png_decode_rgba8`) are byte-for-byte the
same as 0.1.0; only the toolchain pin and vendored stdlib snapshot move.

### Changed
- Toolchain pin bumped `cyrius = "6.2.23"` → `"6.2.44"` in `cyrius.cyml`.
- `lib/` re-vendored from the 6.2.44 stdlib snapshot via `cyrius deps`.
  The snapshot is byte-identical to 6.2.23's for chitra's dep set, so
  `sankoch` stays at **2.4.4** (zlib inflate + CRC32) and `thread` is
  unchanged.
- `dist/chitra.cyr` regenerated via `cyrius distlib` (bundle header now
  reads Version 0.1.1).
- `VERSION`, `README.md`, and `CHANGELOG.md` synced to 0.1.1.
- All gates green: smoke link-check, the CPU test suites under
  `tests/tcyr/`, and `version-check`.

## [0.1.0] — 2026-06-19

First release. **chitra decodes PNG to canonical RGBA8** — a pure-Cyrius
CPU decoder with no GPU, no C shim, and no external binaries. PNG color
types 0/2/3/4/6 at bit depth 8 (grayscale, RGB, palette, grayscale+alpha,
RGBA) normalize to canonical RGBA8 via stdlib `sankoch` IDAT inflate
(RFC 1950/1951), the five unfilter predictors (None/Sub/Up/Average/Paeth),
and tRNS-driven alpha synthesis. The decoder is **security-hardened** —
every byte access is bounds-checked against the input span, CRC-32 is
verified per chunk, and the kii decompression-bomb / lying-IHDR /
dimension-ratio caps reject hostile inputs loud — and **fuzz-corpus-tested**
(the kii core it forks from is fuzz-hardened; chitra's adversarial test
fixtures cover bad-signature / truncated / CRC-mismatch / interlaced /
bomb / palette-index-OOB / out-of-bounds-tRNS rejections).

Consumed by **mabda** for `gpu_texture_load_png` (a plain `[deps.chitra]`
dist dep; `ChitraErr` is layout-compatible with mabda's `GpuErr`).

**Deferred to a later release (tracked, not silently dropped):**
- **0.2** — PNG bit depths 1 / 2 / 4 / 16, and Adam7 interlace
  (0.1.0 is single-pass, depth-8 only; all reject loud today).
- **0.3+** — **JPEG** (Huffman + IDCT + chroma upsample).

### Added
- Initial package scaffold (mabda v3.3 arc, bite **AL.P0a**). A minimal,
  green, link-checkable pure-Cyrius skeleton — **not** the PNG decoder
  yet (that lands in AL.P0b–AL.P0e):
  - `cyrius.cyml` — `name = "chitra"`, `cyrius = "6.2.23"`, GPL-3.0-only;
    `[deps].stdlib` carries the base set plus `sankoch` (zlib inflate +
    CRC32) and `thread` (sankoch's mutex pair); `[lib].modules` lists the
    include-order src chain.
  - `src/lib.cyr` — the single stdlib + domain include chain.
  - `src/error.cyr` — `ChitraErr` model: `CHITRA_OK` / `_ERR_SIGNATURE` /
    `_ERR_TRUNCATED` / `_ERR_BAD_CHUNK` / `_ERR_UNSUPPORTED` /
    `_ERR_INFLATE` / `_ERR_OOM` / `_ERR_OTHER` constants, a 16-byte
    `GpuErr`-compatible record (`chitra_err_new` / `chitra_err` /
    `chitra_err_code` / `chitra_err_detail`), and `chitra_err_name`.
  - `src/png.cyr` — stub: the planned PNG → RGBA8 API documented in the
    header, plus a live `chitra_version()` (returns 100 = 0.1.0 packed)
    so the module is non-empty and links.
  - `programs/smoke.cyr` — link-check entry proving the include chain
    (stdlib + sankoch + thread + domain modules) parses and links.
  - `tests/tcyr/error.tcyr` — CPU suite covering the error codes,
    `chitra_err_*` accessors, `chitra_err_name` round-trips, and
    `chitra_version()`.
  - `Makefile`, `scripts/version-check.sh`,
    `scripts/count-test-assertions.sh`, `.gitignore`, `README.md` —
    adapted from mabda's conventions.
- PNG byte-buffer framing + IDAT inflate + unfilter + security layer
  (mabda v3.3 arc, bite **AL.P0b**) — forked from kii's proven
  `png.cyr` core, re-shaped onto a byte-buffer cursor. Turns PNG bytes
  into inflated, unfiltered raw scanlines + the parsed IHDR (the
  AL.P0d color-pass handoff). **Not** the canonical-RGBA8 pass or the
  public `chitra_png_decode` yet (AL.P0d / AL.P0e):
  - `src/png_chunks.cyr` — a bounds-checked `(src, len)` cursor (every
    u8/u32-BE/skip validated against `len` before access), the 8-byte
    signature check, chunk-type predicates (IHDR/IDAT/IEND/PLTE/tRNS),
    color-type→channels, the kii security ceilings, and the
    `ChitraPngRaw` (96-byte) handoff struct + accessors.
  - `src/png_filter.cyr` — the five PNG unfilter predictors
    (None/Sub/Up/Average/Paeth) and `chitra_png_parse_raw`: a two-pass
    chunk walk (CRC-32 every chunk via sankoch, parse IHDR, capture
    PLTE/tRNS spans, concat IDAT, inflate with the bomb caps, unfilter
    into the scanline buffer). Every failure path returns a `ChitraErr`,
    never an OOB read.
  - `src/error.cyr` — new codes `CHITRA_ERR_CRC` / `_INTERLACE` /
    `_BIT_DEPTH` / `_DIMENSIONS` / `_FILTER` + names.
  - Security guards ported from kii: lying-IHDR / dimension caps,
    decompression-bomb ratio cap, CRC-mismatch + truncated-stream
    rejection. Adam7 interlace and bit depths != 8 reject loud
    (tracked: chitra 0.2 / AL.P0d).
  - `tests/tcyr/png.tcyr` — 95 CPU assertions: cursor bounds, signature,
    Paeth + all five unfilter predictors, three embedded-byte-array
    fixtures (rgba8 2x2 None, rgb8 2x2 Sub+Up, rgba8 1x1 Paeth — raw
    bytes asserted exactly), and five adversarial rejections
    (bad-signature, truncated, CRC-mismatch, interlaced, bomb).
- Canonical-RGBA8 color-normalization pass + the public PNG decoder
  (mabda v3.3 arc, bite **AL.P0d**) — completes chitra's PNG → RGBA8
  path for bit depth 8. Consumes a `ChitraPngRaw` and emits an owned
  RGBA8 `ChitraImage`:
  - `src/png_color.cyr` — `chitra_png_color_to_rgba8(raw, src, len,
    err_out)`: the genuinely new code over kii (kii emits native
    channels / palette indices for the terminal path; chitra normalizes
    to canonical RGBA8 + synthesizes alpha from tRNS). Handles all five
    color types at depth 8 — grayscale(0) → (g,g,g,255), RGB(2) →
    (r,g,b,255), palette(3) → PLTE RGB + per-entry tRNS alpha,
    grey+alpha(4) → (g,g,g,a), RGBA(6) passthrough — with tRNS keying
    for types 0/2 (matching gray / RGB → alpha 0). PLTE/tRNS are read
    from the original `src` via the (offset, length) spans the parse
    driver captured (no struct widening; documented in the module
    header), re-validated against `(src, len)` defensively.
  - `src/png.cyr` — replaces the stub with the public API:
    `chitra_png_decode(src, len, err_out)` → `ChitraImage*` (parse_raw +
    the color pass), `chitra_png_decode_rgba8(src, len, w_out, h_out)`
    convenience, `chitra_image_free` (documented bump-allocator no-op),
    plus the 32-byte `ChitraImage` struct (`width` / `height` / `pixels`
    (owned RGBA8 w*h*4) / `channels` = 4) + accessors. `chitra_version`
    retained.
  - `src/lib.cyr` + `cyrius.cyml` `[lib].modules` — wire `png_color.cyr`
    between `png_filter.cyr` and `png.cyr`.
  - New reject paths: palette index ≥ PLTE entry count → `BAD_CHUNK`;
    color_type 3 with no/short PLTE → `BAD_CHUNK`; tRNS span out of
    `(src, len)` bounds or wrong length for the color type → `BAD_CHUNK`.
    The AL.P0b rejects (interlace / bit-depth / bombs / CRC / truncation)
    stay intact.
  - `tests/tcyr/png.tcyr` — grows to 232 CPU assertions: one
    embedded-byte-array fixture per color type 0/2/3/4/6 at depth 8
    decoded end-to-end with pixel-exact RGBA8 (ground truth from a
    reference re-decode of the same bytes), a palette+tRNS fixture
    (per-entry alpha), grayscale+tRNS and RGB+tRNS keyed-color fixtures
    (keyed pixel → alpha 0), the `_rgba8` convenience wrapper, and a
    palette-index-out-of-range adversarial reject.

### Notes
- The four `### Added` blocks above are the per-bite (AL.P0a → AL.P0d)
  build provenance; the summary at the top of this entry is the shipped
  0.1.0 surface. Deferred work (bit depths 1/2/4/16 + Adam7 → 0.2; JPEG
  → 0.3+) is listed under the summary.
