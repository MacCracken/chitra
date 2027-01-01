# Contributing to chitra

Contributions are welcome. All contributions must be licensed under
**GPL-3.0-only**.

chitra is a **library** — a pure-Cyrius CPU raster image decoder. There is no
CLI, no stdout/ANSI surface, no binary to ship; consumers link `dist/chitra.cyr`
and call the decode API. Keep that framing in mind when proposing changes.

## Development

Follow the conventions in [`CLAUDE.md`](CLAUDE.md) and the AGNOS
[first-party standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/first-party/first-party-standards.md).
`CLAUDE.md` is the durable rulebook; volatile state (current version, dist size,
assertion count, in-flight format work) lives in
[`docs/development/state.md`](docs/development/state.md) — do not duplicate it
into a PR description.

Build and test before submitting:

```sh
cyrius deps      # resolve stdlib + sankoch (zlib profile) into lib/
make build       # link-check the include chain (programs/smoke.cyr → build/chitra_smoke)
make test        # run every tests/tcyr/*.tcyr CPU suite
make dist        # regenerate dist/chitra.cyr via `cyrius distlib`
```

`make build` only proves the include chain compiles clean — `programs/smoke.cyr`
is a smoke link-check, not a real CLI. The deliverable is the library, exercised
through the test suites.

> **`lib/` must be a real directory** populated by `cyrius deps` — never a
> symlink to a cyrius checkout (editing `lib/*.cyr` would corrupt the toolchain
> repo). Every `make` target guards this via `check-lib-wiring`. If it trips:
> `rm lib && mkdir lib && cyrius deps`.

## Adding a new image format

PNG is **feature-complete** as of the current release: signature + chunk parse
(IHDR / IDAT / IEND / PLTE / tRNS), color types 0/2/3/4/6 at every spec-legal
bit depth (1/2/4/8/16 per PNG § 11.2.2 Table 11.1), Adam7 interlace, the five
§ 9 unfilter predictors, canonical-RGBA8 normalization, and the kii-inherited
security guards.

GIF / BMP and friends are post-0.3 work; JPEG baseline shipped in 0.3.0. The
format-agnostic name exists precisely so they can join without a rename. Before writing a new
decoder, **open an issue to confirm sequencing** — a large format lands as small
bites (e.g. JPEG: Huffman, then IDCT, then chroma upsample), each verified
against a real reference (ImageMagick output) before the next.

The contract a new format must honor is unchanged: encoded bytes in →
canonical RGBA8 out. No GPU, no C shim, no file paths.

## ABI discipline

chitra's records are consumed by **mabda** (`gpu_texture_load_png`) with no C
shim and by **kii** (which re-folded onto `dist/chitra.cyr`). Two layout rules
are non-negotiable — see
[`docs/adr/0003-mabda-abi-compatibility.md`](docs/adr/0003-mabda-abi-compatibility.md):

- **`ChitraErr` stays a 16-byte record** (`+0` code, `+8` detail ptr) —
  layout-compatible with mabda's `GpuErr`, so a decode failure maps onto
  `GPU_ERR_IMAGE_DECODE`. Do not widen or reorder it.
- **`ChitraImage` field additions are append-only.** `width` @ +0, `height` @ +8,
  `pixels` @ +16, `channels` @ +24 keep their 0.1.x offsets (mabda's accessors
  depend on them). New fields go at the end (`seen_iend` @ +32, `src_ctype` @ +40,
  `src_depth` @ +48; `CHITRA_IMAGE_SIZE` is **56**), and any widen bumps
  `CHITRA_IMAGE_SIZE`. Never insert a field in the middle. **As of 1.0.0 the
  layout is frozen**, so even an append is a major bump plus an ADR.

Any change to the frozen public surface — the **29 names** enumerated in
[`docs/development/public-surface.md`](docs/development/public-surface.md),
which is the authoritative list and is checked against `dist/chitra.cyr` by
`make lint`, so it cannot drift unnoticed — requires a `Breaking`
CHANGELOG entry and an ADR.

## Dependencies

The full non-stdlib dependency set is **`sankoch`, `zlib` profile only** — and
that is deliberate:

- **`sankoch` owns DEFLATE.** IDAT inflate (RFC 1950/1951) and chunk-CRC route
  through `sankoch` (`zlib_decompress` / `crc32` / `adler32`). Do **not**
  reimplement zlib inline — that is sankoch's job, not chitra's.
- **Link the narrowest bundle that carries what chitra calls.** chitra uses
  `[deps.sankoch]` with `modules = ["dist/sankoch-zlib.cyr"]`, not the full
  stdlib `sankoch` (every codec). A change that needs another sankoch codec
  moves to the smallest profile carrying both — never to two bundles: sankoch
  allows **one bundle per program**. (`thread` was dropped at 1.1.0; the
  profile's lock needs only `sync`.)

A new dependency needs a written rationale in the PR: what does it own that we
can't do in-tree, does an AGNOS-family substrate already exist, and has the
substrate-extraction trigger fired? See
[`first-party-standards.md § Own the Stack`](https://github.com/MacCracken/agnosticos/blob/main/docs/development/first-party/first-party-standards.md#own-the-stack).

## Tests

Every behavior change needs at least:

- One **happy-path** test (a decode that succeeds and matches the reference)
- One **error-path** test (malformed input, truncated chunk, illegal
  bit-depth × color-type cell, etc.) asserting the right `ChitraErrCode`

Place each in the matching `tests/tcyr/` suite — `bmp.tcyr` (the BMP matrix,
RLE and masks), `budget.tcyr` (byte-budget refusals and their allocation cost),
`error.tcyr` (error paths), `gif.tcyr` (GIF + LZW), `interlace.tcyr` (Adam7),
`jpeg.tcyr` (baseline JPEG decode + reject paths), `jpeg_multiscan.tcyr`
(§ A.2 multi-scan / partially interleaved), `jpeg_noninterleaved.tcyr`
(§ A.2.2), `ico.tcyr` (ICO and CUR: the directory, the masks, the router's
choice), `png.tcyr` (the core PNG decode matrix), `stream_end.tcyr`
(`seen_iend` on PNG, JPEG, BMP and GIF), `subbyte.tcyr` (1/2/4-bit
grayscale/palette), or `surface.tcyr` (record offsets, error names, the frozen
accessors). The suites are globbed by `make test`; each is a standalone
`main()`. The current baseline is **3,086 assertions across 13 suites** — PRs that
lower coverage will be asked to add it.
Confirm the count with `make count-assertions`.

Beyond the suites, two harness kinds exist and are worth running before you
send a decode change:

- `make fuzz` — `fuzz/*.fcyr`, 29,447,128 assertions across five
  harnesses (PNG, JPEG, BMP, GIF, ICO — one per format). Asserts
  **both** survival and the documented `(0, *err_out set)` failure contract.
  A new decode path should gain a case here.
- `make bench` — `tests/bcyr/chitra.bcyr`, 22 decode benchmarks. It generates
  its fixtures at 256×256 and decode-verifies each before timing it, so if you
  change the generator, keep the verification honest. Record with
  `make bench-record`; numbers are host-dependent, so compare within a host.

> **Wanted contribution:** the roadmap chitra shipped through 0.x is done —
> four formats, every deferral paid off, every path audited, the full T.81
> § A.2 scan model, and the **public API + ABI freeze at 1.0.0**. That last one
> changes what a contribution costs: anything touching the
> [frozen names](docs/development/public-surface.md) or either record layout
> now needs a **major bump and an ADR**, and `make lint` will tell you if your
> change moved the surface before you find out the hard way. Everything else is
> as open as it was.
>
> What is left is additive — a new entry point or a wider decode, never a
> renamed frozen name: PNG past 16 MiB, SOF1 JPEG, multi-frame GIF
> ([ADR 0005](docs/adr/0005-gif-first-frame-only.md)), APNG and progressive
> JPEG, roughly in that order. **Encoding is out of scope permanently** — chitra
> decodes. See [`docs/development/roadmap.md`](docs/development/roadmap.md),
> and open an issue first to agree on shape.
>
> **Reference decoders, and which one to trust for JPEG.** The house rule is
> "validate against ImageMagick". It holds unqualified for PNG. ⚠ It has two
> known, deliberate exceptions elsewhere, both verified at the 1.0.2 cut
> against ffmpeg as a third oracle, which agrees with chitra in both:
> **BMP sub-8-bit channels** (chitra widens by bit replication, per MS; a 6-bit
> 48 is 195, not 194 — ImageMagick is the outlier), and **GIF's uncovered
> canvas** (a frame rect smaller than the logical screen leaves the remainder
> transparent; every in-rect pixel matches).
> For JPEG the primary oracle is **`djpeg -nosmooth`**. chitra matches it
> exactly on most files and can differ by at most **1 LSB per IDCT output** on
> any file, because `_chitra_jpeg_descale` rounds half away from zero where libjpeg's
> arithmetic-shift DESCALE rounds half up — inside IEEE 1180 tolerance, not a
> decode bug. ImageMagick is a valid second oracle only for grayscale and
> 4:4:4, because it upsamples chroma with a fancy (triangle) filter where
> chitra uses box. On a 4:2:0 file that is 937 of 1536 bytes different — a
> filter difference, not a bug.

## Modules and the dist bundle

- **Stdlib includes live ONLY in `src/lib.cyr`.** Domain modules (`src/*.cyr`)
  are flat — no stdlib includes. This is what lets `cyrius distlib`
  strip-concatenate them into a compile-clean `dist/chitra.cyr`. Adding a stdlib
  include to a domain module breaks the bundle.
- **`[lib].modules` order in `cyrius.cyml` is dependency order:** `error.cyr` →
  `png_chunks.cyr` → `png_filter.cyr` → `png_color.cyr` → `png.cyr` →
  `jpeg_huffman.cyr` → `jpeg_idct.cyr` → `jpeg_markers.cyr` → `jpeg.cyr` →
  `jpeg_prog.cyr` → `bmp.cyr` → `gif_lzw.cyr` → `gif.cyr` → `ico.cyr`
  (`gif_lzw.cyr` is a frame-independent leaf and must precede `gif.cyr`, which
  drives it; `ico.cyr` hands its pictures to `png.cyr` and `bmp.cyr`). Don't reorder casually.
- **Re-run `make dist` after touching module order or any domain module**, and
  confirm `dist/chitra.cyr` still compiles. The rationale lives in
  [`docs/architecture/002-flat-modules-distlib-concatenation.md`](docs/architecture/002-flat-modules-distlib-concatenation.md).

## Commits and PRs

- **Conventional Commits** preferred: `feat: …`, `fix: …`, `docs: …`,
  `test: …`, `refactor: …`, `chore: …`.
- **One concern per commit** (mirror of CLAUDE.md's "ONE change at a time").
- **The maintainer owns all releases and tagging.** Do not include `VERSION`
  bumps, `cyrius.cyml` version bumps, or CHANGELOG release headers in a feature
  PR unless explicitly asked — release sync is a separate, maintainer-driven
  step.

## Code of Conduct

Participation in this project is governed by the
[Code of Conduct](CODE_OF_CONDUCT.md). By contributing you agree to abide by its
terms.
