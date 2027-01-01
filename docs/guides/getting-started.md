# Getting started with chitra

**chitra** (चित्र — Sanskrit: *image / picture*) is a pure-Cyrius CPU
raster image decoder. It turns encoded image bytes into canonical
RGBA8 pixels — no GPU, no C shim, no external binaries. It
decodes **PNG** (every spec-legal bit depth 1/2/4/8/16 across color types
0/2/3/4/6, Adam7 interlace, PLTE/tRNS), **baseline JPEG** (JFIF SOF0,
grayscale + YCbCr, 4:4:4 / 4:2:2 / 4:2:0 chroma subsampling, restart
markers), **BMP** (`BI_RGB` at 1/4/8 bpp palette, 24 bpp and 32 bpp, both row
orders, plus **RLE8/RLE4** run-length, **16 bpp** and `BI_BITFIELDS` channel masks) and **GIF** (LZW, global/local palettes, interlace, transparency —
**first frame only**, see [ADR 0005](../adr/0005-gif-first-frame-only.md)) and
**ICO / CUR** (every picture of an icon or a cursor, 1.6.0, see
[ADR 0017](../adr/0017-ico-and-cur.md)) — all five to the same canonical RGBA8.

chitra is a **library**, not a CLI. There is no binary to run, no
stdout emit, no terminal surface. You link `dist/chitra.cyr` into your
own program, hand it the encoded bytes you already hold in memory, and
get back an owned RGBA8 buffer. The consumer owns all file / network /
syscall I/O — chitra never opens a file.

The name is deliberately format-agnostic: JPEG joined in 0.3.0, BMP in 0.4.0,
GIF in 0.5.0 and ICO in 1.6.0, with room for more without a rename.

## Build & verify locally

You need the Cyrius toolchain pinned in
[`cyrius.cyml`](../../cyrius.cyml) (`cyrius = "6.7.9"`). If `cyrius`
isn't on your PATH yet, see the agnosticos bootstrap.

```bash
cyrius deps        # resolve stdlib + sankoch (zlib profile) into lib/
make build         # link-check: builds build/chitra_smoke from programs/smoke.cyr
make test          # 3949 assertions across tests/tcyr/ (at 1.1.1)
make fuzz          # ~2.6 M adversarial decode cases across fuzz/*.fcyr, under --poison
make bench         # 22 decode benchmarks (tests/bcyr/chitra.bcyr)
make dist          # = cyrius distlib → dist/chitra.cyr
make test-all      # version-check + dist + test + fuzz + bench-build — the pre-release gate
```

A few notes on what each step proves:

- **`cyrius deps`** populates `lib/` from the stdlib leaves and the
  `[deps.sankoch]` zlib profile. `lib/` must be a real directory (never a symlink) — see
  [architecture note 001](../architecture/001-lib-must-not-be-symlink.md).
- **`make build`** compiles [`programs/smoke.cyr`](../../programs/smoke.cyr)
  into `build/chitra_smoke`. chitra has no CLI, so this binary exists
  only to prove the full include chain (stdlib + sankoch zlib profile +
  domain modules) parses and links clean; it writes a one-line banner
  and exits 0.
- **`make test`** runs the twenty suites under `tests/tcyr/`, 5,495 assertions;
  each is a standalone `main()`. What each of them holds is in
  [`state.md`](../development/state.md#tests--bench).
- **`make fuzz`** drives the decode entries of all five formats over random,
  signature-prefixed, bit-flipped, truncated and entropy-mutated input —
  29,447,128 assertions under `--poison`. It asserts **both** that the decoder survives and that
  it honours the documented contract (failure returns 0 *and* sets
  `*err_out`). Every harness runs under `--poison` — allocator redzones that
  exit 86 on an overwrite, because a small overflow into the next bump
  allocation does not crash — and CI's fuzz step is exactly `make fuzz`. Part
  of `make test-all`.
- **`make bench`** measures decode latency. It generates its own fixtures
  at 256×256 — the test fixtures above are 2×2..16×16 and would measure
  fixed overhead, not throughput — and decode-verifies each before timing
  it. Deliberately **not** run by `test-all`: the numbers are host-dependent.
  (`test-all` and CI do compile it — `make bench-build` — so the harness
  cannot silently stop building.)
  Record a series with `make bench-record` →
  [`bench-history.csv`](../../bench-history.csv).
- **`make dist`** concatenates the flat source modules into the single
  distributable `dist/chitra.cyr` — see
  [architecture note 002](../architecture/002-flat-modules-distlib-concatenation.md).
  This is the only file consumers link.

## Consuming chitra

chitra ships as a single concatenated library file, `dist/chitra.cyr`.
Add a `[deps.chitra]` block to your own `cyrius.cyml` pointing at a
released tag and pulling that one module:

```toml
[deps.chitra]
git     = "https://github.com/MacCracken/chitra"
tag     = "1.1.0"
modules = ["dist/chitra.cyr"]
```

chitra needs **`sankoch`** for PNG (the RFC 1950/1951 `zlib_decompress` +
`crc32` that do the IDAT inflate; DEFLATE is sankoch's job, not chitra's).
**You do not have to declare it.** Since 1.1.0 chitra's own manifest pins
sankoch's `zlib` profile, and `cyrius deps` resolves it transitively. If your
program already links a sankoch bundle — a stdlib `"sankoch"` leaf or your own
`[deps.sankoch]` — yours wins and chitra's calls resolve against it: sankoch
allows **one bundle per program**, so never add a second. Then run
`cyrius deps`.

⚠ **If your sankoch wins, it must be at least 2.9.0.** chitra's own manifest
pins 2.10.2, but closest-wins means a bundle you link replaces it. sankoch 2.9.0
renamed its error codes, and with an older one the build stops at
`undefined variable 'SANKOCH_ERR_OOM'`. A stdlib `"sankoch"` leaf is 2.10.2 from
cyrius 6.7.21 and 2.10.1 from **cyrius 6.7.19**. On an older toolchain, declare
`[deps.sankoch]` at 2.9.0 or later instead of the stdlib leaf, or stay on chitra
1.4.1, whose own floor is sankoch 2.8.6. chitra's own pin (cyrius 6.7.24, stdlib
sankoch 2.10.2) meets the floor, and since 1.1.4 CI runs every suite in exactly this shape — the stdlib leaf in
place of chitra's profile — on that pin (`make consumer-shape`), so it fails if
chitra ever pins a toolchain below it.

## The decode call

The format-agnostic entry point takes **bytes** (a pointer + length you
already hold) and an error-out slot, sniffs the signature (PNG magic, then
JPEG SOI, then BMP `BM`, then GIF `GIF8?a`), routes to the right decoder, and
returns an owned `ChitraImage`:

```
fn chitra_image_decode(src, len, err_out): i64
fn chitra_image_decode_budget(src, len, max_bytes, err_out): i64
fn chitra_image_decode_budget_via(a, src, len, max_bytes, err_out): i64   # 1.4.0
```

**Long-running consumers** (a server, an MCP tool — anything that decodes an
unbounded number of images in one process) should use
`chitra_image_decode_budget_via` with a stdlib `Allocator` (`allocator_new`
over a free-list, or an arena reset per request): every working buffer goes
back to it before the call returns, and `chitra_image_free(img)` returns the
image and its pixels — call it once, after the last use of the pixels. With
`a = 0` it is exactly `chitra_image_decode_budget`. Under any budget, the
budget governs size: an image past 4096 × 4096 decodes if its RGBA8 output
fits `max_bytes`.

If you already know the format, the format-specific decoders have the
identical shape: `chitra_png_decode`, `chitra_jpeg_decode`,
`chitra_bmp_decode` and `chitra_gif_decode`, each taking
`(src, len, err_out)`. Bytes matching none of the five formats are rejected
by the router with `CHITRA_ERR_SIGNATURE` — it does not fall through to a
default decoder.

**One caveat worth knowing before you call this on user input:** an *animated*
GIF returns its **first frame**, with nothing in the result to say more frames
existed. For an optimised animation whose first frame is a background plate,
that is what you get. See
[ADR 0005](../adr/0005-gif-first-frame-only.md).

**And a second one, since 1.6.0:** the router takes icons and cursors too, and
returns the largest picture of the file. A program that must not show one asks
`chitra_ico_count(bytes, n) > 0` first and refuses it.

Each returns the `ChitraImage` pointer on success, or `0` on failure with
`*err_out` set to a `ChitraErr` pointer (and left `0` on success).
`err_out` is a `>=8`-byte slot you own.

Read the result through the accessors — never poke at struct offsets
directly:

- `chitra_image_width(img)` — width in pixels
- `chitra_image_height(img)` — height in pixels
- `chitra_image_pixels(img)` — pointer to the owned RGBA8 buffer
  (`width * height * 4` bytes)
- `chitra_image_channels(img)` — always `4`
- `chitra_image_seen_iend(img)` — `1` if the stream ended the way its
  format says it should, `0` if chitra decoded it anyway: a PNG with no
  IEND; a JPEG whose scan ran out (zero-padded MCUs), had a restart marker
  out of sequence or entropy bytes no MCU used (1.1.1), or lacked a real EOI;
  a GIF whose LZW stream stopped before the frame was full; a picture in an icon
  whose mask ends early (the rows it lacks are opaque). Never an error on
  its own — the caller decides what a partial decode is worth. The name is PNG's (did an IEND chunk close it?);
  0.7.0 generalised the meaning to every format, and v1.0 keeps the
  name because renaming a frozen accessor charges consumers for a
  cosmetic gain ([ADR 0010](../adr/0010-the-v1-surface.md))
- `chitra_image_source_color_type(img)` — the pre-normalization source
  type, so you can report the original format even though the pixels are
  canonical RGBA8. For PNG it is the PNG color_type (0/2/3/4/6); for JPEG
  it is `0x100 | num_components` with **bit 4 set when the components are RGB**
  (`0x101` grayscale, `0x103` YCbCr, `0x113` RGB — 0.6.1); for BMP it is
  `0x200 | bpp` (`0x201`/`0x204`/`0x208` palette, `0x210` 16 bpp, `0x218`
  24 bpp, `0x220` 32 bpp); for
  GIF it is `0x300 | min_code_size`; for a picture in an icon or a cursor it is
  that picture's, a PNG's or a BMP's; for `chitra_jpeg_decode_cmyk` it is
  `0x104`, `0x144` or `0x164` (1.4.0 — see above)
- `chitra_image_source_depth(img)` — **bits per channel in the source**
  (0.9.0). The output is 8 bits per channel (16 from
  `chitra_png_decode_rgba16`, 1.5.0 — see below), so without this a
  depth-16 PNG and a depth-8 one are indistinguishable in the result even
  though § 13.13 rescaling discarded precision. It is the IHDR depth for
  PNG (1/2/4/8/16), `8` for baseline JPEG and for GIF palette entries, and
  for BMP the widest declared channel (`8` at 24/32 bpp, `5` or `6` for the
  packed 16-bpp layouts) — the number the RGBA8 output was widened (rounded, since 1.4.0)
  *up from*

A minimal usage sketch (you supply `bytes`/`n` from however you read
the file or socket):

```
fn load(bytes, n): i64 {
    var err = 0;
    var img = chitra_image_decode(bytes, n, &err);
    if (img == 0) {
        # decode failed — inspect err (see Error handling below)
        return 0;
    }
    var w   = chitra_image_width(img);
    var h   = chitra_image_height(img);
    var px  = chitra_image_pixels(img);    # w*h*4 RGBA8 bytes, owned
    # ... upload px to a texture, blit, etc. ...
    return img;
}
```

If all you want is the pixel pointer plus dimensions, use the
convenience wrappers (one per format):

```
fn chitra_png_decode_rgba8(src, len, w_out, h_out): i64
fn chitra_jpeg_decode_rgba8(src, len, w_out, h_out): i64
fn chitra_bmp_decode_rgba8(src, len, w_out, h_out): i64
fn chitra_gif_decode_rgba8(src, len, w_out, h_out): i64
```

Each decodes and returns the RGBA8 pixel pointer directly, writing
width/height through `w_out`/`h_out` (`>=8`-byte slots), or `0` on any
failure. The detailed `ChitraErr` is not surfaced on this path — reach
for `chitra_image_decode` / `chitra_png_decode` / `chitra_jpeg_decode` /
`chitra_bmp_decode` / `chitra_gif_decode` when you need the error.

`chitra_image_free(img)` frees an image that came from
`chitra_image_decode_budget_via`, `chitra_jpeg_decode_cmyk` or
`chitra_png_decode_rgba16` with a caller `Allocator`; for every other image it is the no-op it always was — the
stdlib `alloc` is a bump allocator with no per-block free — see
[architecture note 003](../architecture/003-bump-allocator-no-free.md).

**CMYK and YCCK JPEGs** are refused by every RGBA entry
(`CHITRA_ERR_JPEG_COMPONENTS`): converting them to RGB needs a colour
decision chitra does not make. `chitra_jpeg_decode_cmyk(a, src, len,
max_bytes, err_out)` returns their **C, M, Y, K samples** instead — YCCK
converted as libjpeg converts it — and `chitra_image_source_color_type` says
which: `0x104` (no Adobe marker), `0x144` (Adobe CMYK, whose values follow
Adobe's inverted convention: 255 = no ink) or `0x164` (Adobe YCCK, converted).
An uncalibrated preview of an Adobe file is `R = C·K/255` (and so on); the
accurate conversion is the file's ICC profile, which chitra does not read.

**A PNG with 16 bits per channel** is rescaled to 8 by every RGBA8 entry, which
is right for a picture and wrong for data in one: a height map keeps 256 of its
65,536 steps. `chitra_png_decode_rgba16(a, src, len, max_bytes, err_out)` (1.5.0)
keeps them all. Its pixels are **eight bytes each** — R, G, B, A, little-endian
u16, 65535 being full:

```
var img = chitra_png_decode_rgba16(a, bytes, n, 268435456, &err);
var red = load16(chitra_image_pixels(img) + 8 * (y * w + x));
```

A PNG of any other depth, or with a palette, decodes too and is scaled exactly;
`chitra_image_source_depth` says what the file had. Anything that is no PNG is
`CHITRA_ERR_SIGNATURE`. `max_bytes` bounds the output, `w * h * 8`.

**An icon or a cursor** (1.6.0) holds the same picture at several sizes.
`chitra_image_decode` takes the largest, and of two that size the deeper one. To
choose another, ask for each and decode one:

```
var want = 32;                        # the picture nearest above this width
var n = chitra_ico_count(bytes, len); # 0: no icon
var best = 0 - 1;
var best_w = 0;
var w = 0;
var i = 0;
while (i < n) {
    if (chitra_ico_entry(bytes, len, i, &w, 0, 0, 0, 0) != 0) {
        if (w >= want) { if (best < 0 || w < best_w) { best = i; best_w = w; } }
    }
    i = i + 1;
}
var img = chitra_ico_decode_at(a, bytes, len, best, 1048576, &err);
```

`chitra_ico_entry` returns 2 for a cursor's picture and then gives its hotspot in
the last two outs; any out may be 0. ⚠ The hotspot is the file's word and may lie
outside the picture: hold it to `w` and `h` before using it. Sizes come from the
pictures' own headers, and 0 is also the answer for a picture that the file is cut
off in. A number that is no picture's, such as the -1 above when
nothing is wide enough, is `CHITRA_ERR_ICO_ENTRY`. Windows XORs the colour
of a transparent pixel with the screen, so white there inverts what is below; the
colour is kept, and what to draw is yours ([ADR 0017](../adr/0017-ico-and-cur.md)).

You can probe the linked version at runtime with `chitra_version()`,
which returns `10600` for 1.6.0 (`major*10000 + minor*100 + patch`).
`make version-check` gates that literal against `VERSION`, so it cannot
drift silently again.

## Error handling

On any decoder's failure path, `*err_out` holds a `ChitraErr`
— a 16-byte record: a code at `+0` and a detail pointer at `+8`. (That
layout is deliberately compatible with mabda's `GpuErr`, so a decode
failure maps cleanly onto `GPU_ERR_IMAGE_DECODE` — see
[ADR 0003](../adr/0003-mabda-abi-compatibility.md).) Read it through the
error API:

- `chitra_err_code(err)` — the `ChitraErrCode` enum value
- `chitra_err_detail(err)` — the detail string pointer
- `chitra_err_name(code)` — a human-readable name for a code
- `chitra_err_print_name(code)` — emit that name

### A note on IEND tolerance

A stream that ends cleanly without an IEND chunk still decodes (PNG
§ 5.3 tolerance). The image is returned normally with
`chitra_image_seen_iend(img) == 0`; a consumer can warn yet still use
the pixels. A *malformed* IEND (e.g. non-zero length) is a hard error.

### Error codes

| Code | Value | Triggers when |
|---|---|---|
| `CHITRA_OK` | 0 | No error (success path) |
| `CHITRA_ERR_SIGNATURE` | 1 | Bytes match none of the five formats — the 8-byte PNG magic, the JPEG SOI marker, BMP's `BM`, `GIF87a`/`GIF89a`, or an ICO / CUR directory with at least one picture that begins where it points |
| `CHITRA_ERR_TRUNCATED` | 2 | Stream ends mid-chunk / mid-field |
| `CHITRA_ERR_BAD_CHUNK` | 3 | Chunk framing is malformed |
| `CHITRA_ERR_UNSUPPORTED` | 4 | A valid construct chitra declines — PNG: an unrecognised critical chunk, a compression/filter method other than 0, an unknown colour type; JPEG: an Adobe APP14 transform above 1 on a 3-component frame with no JFIF APP0 (the only frame where it decides the colour space, 1.1.1) |
| `CHITRA_ERR_INFLATE` | 5 | sankoch IDAT inflate failed / wrong byte count — a stream fault. An allocation failure inside sankoch is `CHITRA_ERR_OOM` (1.1.1), not this |
| `CHITRA_ERR_OOM` | 6 | Allocation failed — chitra's own, or sankoch's inside `crc32_init_table` (1.0.3) / `zlib_decompress` (1.1.1). The file may be fine; retrying with more memory is meaningful |
| `CHITRA_ERR_CRC` | 7 | Per-chunk CRC32 mismatch (corruption / tampering) |
| `CHITRA_ERR_INTERLACE` | 8 | Illegal interlace method (Adam7 itself is supported) |
| `CHITRA_ERR_BIT_DEPTH` | 9 | Bit depth illegal for the color type (e.g. ct3 + depth16) |
| `CHITRA_ERR_DIMENSIONS` | 10 | Declared dimensions exceed policy / are invalid — also the amplification caps on the four formats that compress, where the decoded size is implausible against the compressed bytes consumed |
| `CHITRA_ERR_FILTER` | 11 | Filter byte ∉ {0,1,2,3,4} (spec § 9) |
| `CHITRA_ERR_NO_IDAT` | 12 | Structurally valid PNG with zero pixel data |
| `CHITRA_ERR_JPEG_MARKER` | 13 | Malformed/misplaced marker (incl. an SOS before any SOF, 1.1.1) or bad 16-bit segment length |
| `CHITRA_ERR_JPEG_SOF` | 14 | Invalid SOF0 frame header (precision / components / sampling / dims) |
| `CHITRA_ERR_JPEG_DQT` | 15 | Malformed DQT quantization table |
| `CHITRA_ERR_JPEG_DHT` | 16 | Malformed DHT / Huffman-table build failure |
| `CHITRA_ERR_JPEG_SOS` | 17 | Invalid scan header |
| `CHITRA_ERR_JPEG_ENTROPY` | 18 | Entropy-coded data violates a decode bound |
| `CHITRA_ERR_JPEG_PROGRESSIVE` | 19 | Unreachable since 1.4.0, which decodes progressive JPEG (SOF2); kept because the enum's values are frozen. A consumer arm for it can stay, harmlessly |
| `CHITRA_ERR_JPEG_ARITHMETIC` | 20 | Arithmetic-coded JPEG — not decoded, rejected |
| `CHITRA_ERR_JPEG_PRECISION` | 21 | Sample precision other than 8-bit |
| `CHITRA_ERR_JPEG_MODE` | 22 | Hierarchical / lossless / differential mode, extended-sequential SOF1, and the JPG / DHP / EXP / JPGn markers (`0xC8`, `0xDE`, `0xDF`, `0xF0`–`0xFD`). Since 1.1.1 a SOF1 file reports this even when its 16-bit DQT precedes the SOF, as cjpeg writes it |
| `CHITRA_ERR_JPEG_COMPONENTS` | 23 | Unsupported component count (e.g. 4-component CMYK / YCCK) |
| `CHITRA_ERR_BMP_HEADER` | 24 | Malformed BMP file/DIB header — size outside the {12,40,52,56,64,108,124} allow-list, `planes != 1`, or a bad offset |
| `CHITRA_ERR_BMP_DEPTH` | 25 | BMP bpp outside {1,4,8,16,24,32} |
| `CHITRA_ERR_BMP_COMPRESSION` | 26 | BMP compression chitra refuses — the embedded `BI_JPEG` / `BI_PNG` streams, which are permanently out of scope, and (1.1.1) any compression ≥ 3 on an OS/2 2.x 64-byte header, where 3 and 4 mean Huffman 1D and RLE24 |
| `CHITRA_ERR_BMP_PALETTE` | 27 | BMP palette missing, short, or an index outside it |
| `CHITRA_ERR_GIF_HEADER` | 28 | Bad GIF signature/version, screen descriptor, or image descriptor (incl. a frame rect outside the canvas) |
| `CHITRA_ERR_GIF_LZW` | 29 | Corrupt LZW stream: bad code, oversized expansion, bad chain, or an out-of-range minimum code size |
| `CHITRA_ERR_GIF_PALETTE` | 30 | No GIF color table in force, or an index outside it |
| `CHITRA_ERR_GIF_NO_IMAGE` | 31 | Structurally valid GIF with no image descriptor |
| `CHITRA_ERR_BMP_RLE` | 32 | Corrupt BMP run-length stream: a run or delta leaving the bitmap, or a truncated opcode |
| `CHITRA_ERR_BMP_MASK` | 33 | BMP channel mask non-contiguous, overlapping, wider than the pixel, or leaving no color channel |
| `CHITRA_ERR_BUDGET` | 34 | `chitra_image_decode_budget` refused: the image's RGBA8 output would exceed the caller's `max_bytes`. **The file is fine** — this is the only code that reports a caller policy rather than anything about the input |
| `CHITRA_ERR_INFLATE_LIMIT` | 35 | **Not returned since 1.3.0.** Through 1.2.x: a valid PNG whose inflated scanline data exceeded `sankoch`'s 16 MiB default (about 5.6 megapixels of RGB), refused from the header. 1.3.0 names its own ceiling, so those files decode. The value stays defined because the enum is frozen; keep any mapping you have for it, it is simply dead |
| `CHITRA_ERR_ICO_ENTRY` | 36 | (1.6.0) `chitra_ico_decode_at`: the file has no picture of that number, or its entry points into the directory or to the picture of an earlier entry. An entry that points past the end of the file is `CHITRA_ERR_TRUNCATED`, and a picture that is broken reports what the PNG or the BMP decoder says |
| `CHITRA_ERR_OTHER` | 99 | Anything else |

⛔ **A PNG past 16 MiB of scanlines decodes from 1.3.0.** From 1.0.1 to 1.2.x it was refused as
`CHITRA_ERR_INFLATE_LIMIT`, cheaply, because sankoch's one-shot inflate stops at 16 MiB. chitra now
calls `zlib_decompress_capped` with the exact size IHDR implies, which every sankoch from 2.7.13
provides (the 2.8.6 floor above is higher). ⚠ **Budget memory for it**: the worst case is now a
4096×4096 16-bit RGBA Adam7 file, measured at **433,525,296 bytes** for a 97.9 MB file, not the ~100 MB
of 1.2.x; a non-interlaced one measures 282,173,560 bytes for 80.8 MB since 1.3.1 — see SECURITY.md. `chitra_image_decode_budget` bounds the RGBA8 output, not that working set.
A corrupt stream past 16 MiB that used to answer 35 without being read now answers what is wrong with
it, usually `CHITRA_ERR_INFLATE`.

Note that `CHITRA_ERR_INTERLACE` and `CHITRA_ERR_BIT_DEPTH` are narrower
than their names suggest: Adam7 *and* every spec-legal bit depth decode,
so those two fire only on genuinely illegal values — an interlace method
other than 0/1, or a bit-depth × color-type pair outside § 11.2.2
Table 11.1 (e.g. color type 3 at bit depth 16).

## What's supported

**PNG** is feature-complete (since 0.2.1):

- Signature + chunk parse (IHDR / concatenated IDAT / IEND / PLTE /
  tRNS)
- Color types 0/2/3/4/6 at every spec-legal bit depth 1/2/4/8/16
  (validated per color type — § 11.2.2 Table 11.1; ct3 + depth16
  rejected)
- Adam7 interlace (all 7 passes deinterlaced into the dense buffer, so
  the color pass is interlace-agnostic)
- IDAT inflate via sankoch (RFC 1950/1951)
- The five § 9 unfilter predictors (None / Sub / Up / Average / Paeth)
- Canonical RGBA8 output (16-bit **rescaled** per § 13.13,
  `floor(v*255/65535 + 0.5)` — a high-byte truncation through 0.7.0; sub-byte grayscale scales
  ×255/85/17; palette indexes PLTE; tRNS resolved)
- The inherited kii security guards (decompression-bomb caps,
  lying-IHDR rejection, ratio caps) — see [SECURITY.md](../../SECURITY.md)

**Baseline JPEG** is feature-complete as of 0.8.0:

- JFIF baseline (SOF0) and **progressive** (SOF2, 1.4.0) Huffman, 8-bit precision
- Grayscale (1 component), YCbCr (3 components) and **RGB** (3 components with
  an Adobe APP14 `transform=0`, 0.6.1) → RGBA8
- The complete **T.81 § A.2 scan model** (0.8.0): interleaved, non-interleaved,
  partially interleaved, single- and multi-scan
- Chroma subsampling 4:4:4 / 4:2:2 / 4:2:0 / 4:4:0 and general per-component
  Hi/Vi, upsampled with libjpeg-turbo's interpolated filters (1.4.0)
- DRI / RST0–7 restart markers
- Huffman entropy decode, the integer `jpeg_idct_islow` IDCT, and
  full-range BT.601 YCbCr→RGB — byte-identical to `djpeg` (and ImageMagick)
  on every file of a 273-file baseline + progressive corpus
- CMYK / YCCK as samples, through `chitra_jpeg_decode_cmyk` (1.4.0)
- Arithmetic, 12-bit, hierarchical / lossless and SOF1 frames are rejected
  with distinct error codes

**ICO and CUR** (1.6.0, [ADR 0017](../adr/0017-ico-and-cur.md)):

- Every picture of the file, as PNG or as a BMP without its file header: 1 / 4 / 8
  bpp palettes, 16, 24 and 32 bpp, `BI_BITFIELDS`, both row orders
- The 1-bit mask; at 32 bpp the fourth byte as alpha, and the mask where every one
  of them is 0
- A cursor's hotspot
- A directory with wrong sizes, and the other pictures beside a wrong entry
- Refused: run-length colours, OS/2 headers, and anything else in an entry, an
  icon among them

### Not yet — and never

- **Multi-frame GIF and APNG** — chitra returns the **first frame** only
  ([ADR 0005](../adr/0005-gif-first-frame-only.md)). An optimised animation
  whose first frame is a background plate decodes to that plate. A future
  multi-frame surface would be a *separate* entry point returning a frame list,
  leaving `chitra_gif_decode` untouched — additive, not a reversal.
- **Arithmetic, 12-bit, hierarchical / lossless and SOF1 JPEG** — every one
  rejects with a distinct `CHITRA_ERR_JPEG_*` code rather than half-decoding
  ([ADR 0004](../adr/0004-jpeg-decode-model.md)). Progressive decodes since
  1.4.0 ([ADR 0013](../adr/0013-progressive-jpeg.md)).
- **`BI_JPEG` / `BI_PNG` inside a BMP** — refused permanently: honouring them
  would have a decoder re-enter itself through attacker-controlled data.
- **Encoding** — chitra is a decoder. Writing PNG (or any format) is
  out of scope, permanently.

## Where to go from here

- **Architecture & non-obvious constraints**: [`docs/architecture/README.md`](../architecture/README.md)
- **Roadmap (what ships next)**: [`docs/development/roadmap.md`](../development/roadmap.md)
- **Per-release / in-flight state**: [`docs/development/state.md`](../development/state.md)
- **Security model + threat analysis**: [`SECURITY.md`](../../SECURITY.md), [ADR 0002](../adr/0002-security-model.md), and the four audit reports in [`../audit/`](../audit/) — [2026-06-26](../audit/2026-06-26-audit.md) (PNG), [2026-06-27](../audit/2026-06-27-audit.md) (JPEG), [2026-08-23](../audit/2026-08-23-audit.md) (PNG + JPEG sweep), [2026-08-24](../audit/2026-08-24-audit.md) (BMP + GIF), [PNG audit](../audit/2026-06-26-audit.md), [JPEG audit](../audit/2026-06-27-audit.md)
- **Why chitra forked kii's decoder**: [ADR 0001](../adr/0001-fork-kii-png-decoder.md)
- **All design decisions**: [`docs/adr/`](../adr/README.md)
- **CHANGELOG**: [`CHANGELOG.md`](../../CHANGELOG.md)

## Contributing

See [`CONTRIBUTING.md`](../../CONTRIBUTING.md). Short version: read
[`CLAUDE.md`](../../CLAUDE.md), follow smallest-first bite discipline,
test after every change, never bundle unrelated changes, and don't
commit (the user owns git).
