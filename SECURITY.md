# Security Policy

## Threat surface

chitra is a CPU-side raster-decode **library**: it takes attacker-controllable
image bytes handed in by a consumer (mabda's `gpu_texture_load_png`, kii) and
returns an owned, canonical RGBA8 buffer. It has no CLI, no stdout/ANSI emit,
no terminal surface, and no file or network I/O — the caller passes in-memory
bytes, never a path.

**Image decoders are a known-malicious-input surface.** libpng, lodepng,
libjpeg-turbo, and stb_image all carry a long CVE history of out-of-bounds
reads, integer overflows, and decompression bombs reached through crafted
files. chitra's PNG decoder is forked from kii's fuzz-hardened, W3C-compliant
decoder (see [`docs/adr/0001-fork-kii-png-decoder.md`](docs/adr/0001-fork-kii-png-decoder.md))
and is held to that same defensive standard.

Because chitra returns an in-memory buffer rather than emitting to a terminal,
the **ANSI-escape-injection** threat class that a stdout viewer must worry
about is **not applicable** here. chitra's threat surface is exactly two
things: the untrusted image bytes, and the size of the buffer it allocates on
the caller's behalf.

The realistic threats:

- **Malformed PNG** — a crafted file that tries to trigger decoder bugs:
  - Out-of-bounds reads on truncated chunks or short fields.
  - Integer overflow on declared dimensions (`width × height × bytes_per_pixel`
    overflowing `i64`).
  - Decompression-bomb amplification: a tiny IDAT payload that inflates to an
    enormous scanline buffer through `sankoch`'s DEFLATE.
  - CRC mismatches accepted as valid (a validation-gate bypass).
  - Palette-index out-of-bounds reads (a color-type-3 index pointing past the
    PLTE table).
- **Malformed JPEG** — a crafted baseline JFIF that tries to trigger decoder bugs:
  - Out-of-bounds reads on truncated markers/segments or a runaway entropy stream.
  - Integer overflow in MCU / dimension / component-count math.
  - Divide-by-zero from a zero sampling factor (the CVE-2018-11212 class).
  - Malformed Huffman tables (over-subscribed codes) or out-of-range
    DC/AC magnitude categories and run lengths.
  - Chroma-upsample out-of-bounds on mismatched component dimensions.
  - Non-baseline modes (arithmetic, 12-bit, hierarchical / lossless, SOF1) used
    as an attack surface — chitra rejects all of these outright. Progressive
    (SOF2) decodes since 1.4.0, behind its own work bound (below); 4-component
    files decode only through `chitra_jpeg_decode_cmyk`, as samples.
- **Malformed ICO or CUR** (1.6.0) — a directory that lies: entries that point into the
  directory, past the end of the file, into one another or a thousand times to one
  picture, a count the file is too short for, sizes that the pictures contradict, and
  a picture that would have a decoder call itself.
- **Pathologically large output** — a small input declaring extreme dimensions,
  producing an output frame that exhausts the consumer's memory.

For PNG, DEFLATE decompression itself is **not** chitra's code — it is
`sankoch`'s job (RFC 1950 / 1951 `zlib_decompress`); chitra owns the framing, the
bounds discipline around the inflate call, and the post-inflate exact-size check.
⚠ **Which sankoch runs is the consumer's program's choice, not chitra's.** chitra
pins the 2.10.2 `zlib` profile, but a consumer's own sankoch bundle wins
(closest-wins). Below **2.8.6** inflate accepts stream classes zlib refuses
(incomplete Huffman codes, `hdist` 31/32), and chitra's guarantee that its PNG path
refuses what zlib refuses would not hold. Since 1.4.2 such a sankoch cannot be linked:
chitra does not compile below **2.9.0** — see the getting-started guide for the
toolchain mapping. Since 1.1.4 CI also
runs every suite in that stdlib-`sankoch` consumer shape on chitra's own pin
(`make consumer-shape`), and fails if that toolchain's stdlib sankoch is below
the floor.
For JPEG, the Huffman/entropy decode **is** chitra's own code — its bounds are
the subject of the 2026-06-27 audit.

## Mitigations in code (✅ shipped)

The guards below are present in chitra's source today and enforced on every
decode. Each maps to a `ChitraErrCode`
([`src/error.cyr`](src/error.cyr)) the consumer can act on.

- ✅ **PNG signature check** — the 8-byte magic is length-validated and matched
  before any chunk is read (`chitra_png_check_signature`,
  [`src/png_chunks.cyr:314`](src/png_chunks.cyr)). Failure →
  `CHITRA_ERR_SIGNATURE`.
- ✅ **Self-validating bounds-checked cursor** — every read goes through a
  cursor that rejects negative lengths and reads past the end of the input
  buffer, so a truncated chunk or short field can never drive an OOB load.
  Failure → `CHITRA_ERR_TRUNCATED`.
- ✅ **Per-chunk CRC-32 validation** — every chunk (IHDR included) is verified
  with `sankoch`'s `crc32` against its trailing CRC (e.g. the IHDR check at
  [`src/png_filter.cyr:442`](src/png_filter.cyr)); a mismatch aborts the decode
  rather than accepting corrupt or tampered data. Failure → `CHITRA_ERR_CRC`.
- ✅ **Dimension caps before any multiply** — IHDR `width`/`height` are rejected
  if zero/negative or over the per-side cap `CHITRA_MAX_DIM = 65535`, *before*
  the `width × height` product is ever computed, and the pixel count is capped
  at `CHITRA_MAX_PIXELS = 16777216`
  ([`src/png_chunks.cyr:37-39`](src/png_chunks.cyr)). This closes the
  integer-overflow chain at its source. Failure → `CHITRA_ERR_DIMENSIONS`.
- ✅ **Decompression-bomb ratio cap** — the ratio of inflated output to
  compressed IDAT input is bounded by `CHITRA_MAX_INFLATE_RATIO = 1100`
  (constant in [`src/png_chunks.cyr:43`](src/png_chunks.cyr); checked at
  [`src/png_filter.cyr:945`](src/png_filter.cyr)), just above DEFLATE's
  theoretical 1032:1 maximum (RFC 1951 § 3.2.5), so a zip-bomb-style input is
  rejected instead of expanded. Failure → `CHITRA_ERR_DIMENSIONS`.
  ⚠️ **Accepted risk, stated rather than quietly fixed**: this ratio bounds
  *inflated:IDAT*, and the final RGBA8 buffer is up to 32× the inflated
  scanlines, so a **2,116-byte** 1-bit PNG declaring 4096×4096 decodes to
  64 MB and no ratio cap fires. The 0.5.3 audit examined this and chose **not**
  to repair it: that file is a complete, valid encoding of a solid image, so
  the bomb and the legitimate image are the same file shape and an
  output-ratio cap would reject valid PNGs. What distinguished the BMP and GIF
  cases capped in that cut is that those bombs supplied *nothing* — 2 and 4
  bytes for 16.7 M pixels. **The operative bound for PNG is
  `CHITRA_MAX_PIXELS`**: a caller decoding untrusted PNGs should budget
  **~340 MB plus the compressed size** per decode as the worst case (since
  1.3.0; ~100 MB before it), not the file size, and remember that the bump
  allocator makes that cumulative.
  ⚠ **This figure was 64 MB here until 1.0.3 and it was 1.57x low.** 64 MB
  counts only the RGBA8 output; a decode also holds the fused IDAT
  accumulation, the inflated scanline buffer and the unfilter scratch at the
  same time. Measured at the 1.0.3 sweep: a **16,373-byte valid PNG** spends
  **100,704,816 bytes**. A caller sizing a budget from the old number would have
  under-provisioned by a third.
  ⚠ **And 1.3.0 raised it again, by design.** Through 1.2.x sankoch's 16 MiB
  one-shot default refused every PNG whose scanlines inflated past it
  (`CHITRA_ERR_INFLATE_LIMIT`), which made a 1-bit 4096×4096 image the worst
  case. 1.3.0 decodes those files, so the worst case is now 16-bit RGBA at the
  pixel cap: the inflated scanlines (≤ 134.3 MB), the unfiltered scanlines
  (≤ 134.2 MB) and the RGBA8 output (67.1 MB) are live together, beside the IDAT
  concatenation, which copies the compressed data. Measured: a valid
  4096×4096 RGBA16 PNG of 80.8 MB spends **416,391,288 bytes**. Above 16 MiB the
  ratio cap is now the only header check between a hostile file and the inflate
  buffer: ~122 KB of non-bomb IDAT declaring that geometry costs the 134 MB
  buffer before its stream is found to be garbage. That is the 1100:1 the cap
  always allowed, at eight times the old absolute ceiling. The scanline and
  RGBA buffers are allocated only after the inflate verifies, so a corrupt
  stream never pays for them (pinned in `png.tcyr`). A caller that must bound
  this uses `chitra_image_decode_budget`, which refuses from the header on the
  output size — the working set is at most ~5× that output plus the
  compressed size.
  ⭐ **1.3.1 took a third back for non-interlaced files.** Their rows are now
  unfiltered in place, compacted inside the inflate buffer, so the separate
  scanline buffer is gone: the same 80.8 MB file spends **282,173,560 bytes**
  (−134,217,728), and a non-interlaced PNG's working set is at most ~3× its
  output plus the compressed size. Adam7 still needs the buffer, because
  deinterlacing scatters every pass across the image, so it remains the worst
  case: a 97.9 MB 4096×4096 RGBA16 Adam7 file spends **433,525,296 bytes**.
  And a file whose image data is ONE non-empty IDAT chunk (stb_image_write,
  lodepng) is inflated where it lies in the caller's buffer, so it does not pay
  the compressed size either: the 80.8 MB file re-chunked that way spends
  **201,405,384 bytes**. Split IDATs (libpng, ImageMagick) are still
  concatenated first.
  **`chitra_png_decode_rgba16` (1.5.0)** returns twice as many bytes and needs at
  most ~3× that plus the compressed size: 500,162,881 bytes at its peak for a
  97.4 MB file of that kind, all of them the caller's `Allocator`'s. Its budget
  is on its own output, `w * h * 8`, so a caller who moves to it from the 8-bit
  entry with the same budget is allowed half the pixels.
- ✅ **Raw-buffer ceiling** — every derived buffer size is bounded by
  `CHITRA_MAX_RAW_BYTES = 268435456` (256 MB)
  ([`src/png_chunks.cyr:38`](src/png_chunks.cyr)), and every allocation is
  null-checked — **including the allocating `sankoch` entry points chitra
  invokes**. ⚠ That last clause is new in 1.0.3 and it was not true before:
  `crc32_init_table()`'s OOM return was discarded, so under memory pressure the
  next `crc32()` read through a NULL table and the process died with SIGSEGV on
  an ordinary valid PNG (B-1). The contract has always been
  `(0, *err_out = CHITRA_ERR_OOM)`; now the code keeps it.
  ⚠ **And until 1.1.1 it held for `crc32_init_table` only.** `zlib_decompress`
  returns `-ERR_OOM` when sankoch's own allocations fail — its lazily built
  decode tables on a process's first inflate and, through sankoch 2.8.8, a
  32-byte bit reader on every call — and chitra reported that as `CHITRA_ERR_INFLATE`, which a caller reads
  as a damaged file: a valid PNG decoded under memory pressure could be refused,
  and cached, as corrupt. It now maps to `CHITRA_ERR_OOM`
  ([`src/png_filter.cyr:1056`](src/png_filter.cyr)); every other negative return
  is still the stream's fault. With that, the clause above is true of every
  allocating sankoch entry point chitra calls. The IHDR-derived inflated/pixel buffer sizes over the ceiling
  fail as `CHITRA_ERR_DIMENSIONS` ([`src/png_filter.cyr:926-933`](src/png_filter.cyr));
  the IDAT-accumulator over the ceiling and any allocation that returns null
  fail as `CHITRA_ERR_OOM` ([`src/png_filter.cyr:788`](src/png_filter.cyr)).
- ✅ **Inflate exact-size second line of defense** — the inflated stream size
  must match exactly the size derived from IHDR (`height × (1 + row_bytes)`);
  any mismatch from `sankoch` aborts the decode. Failure →
  `CHITRA_ERR_INFLATE` / `CHITRA_ERR_DIMENSIONS`.
- ✅ **§ 11.2.2 Table 11.1 allow-list** — color-type, bit-depth, the
  color-type × bit-depth cross-product, compression method, filter method, and
  interlace value are each checked against the spec allow-list (only method 0,
  interlace ∈ {0,1}, and spec-legal depth/type combos such as the rejection of
  color-type-3 at depth 16). Failure → `CHITRA_ERR_UNSUPPORTED` (unknown color
  type or non-zero compression/filter method), `CHITRA_ERR_INTERLACE`
  (interlace value ∉ {0,1}), or `CHITRA_ERR_BIT_DEPTH` (illegal depth × color-type
  combination) — see [`src/png_filter.cyr:462-482`](src/png_filter.cyr).
- ✅ **Per-row filter-byte validation** — every scanline's filter type is
  checked against `{0,1,2,3,4}` (spec § 9) on both the non-interlaced and the
  Adam7 paths (`_chitra_unfilter_row`, [`src/png_filter.cyr:347`](src/png_filter.cyr)); an out-of-range
  byte aborts before unfilter. Failure → `CHITRA_ERR_FILTER`.
- ✅ **Palette-index bounds checks** — every palette pixel index, on both the
  sub-byte and the depth-8 path, is rejected if it points past the PLTE entry
  count, and per-entry tRNS reads are bounded by the tRNS array length
  ([`src/png_color.cyr:225`](src/png_color.cyr),
  [`src/png_color.cyr:371`](src/png_color.cyr)). Palette images with a
  missing/short PLTE are rejected. Failure → `CHITRA_ERR_BAD_CHUNK`.
- ✅ **PLTE / tRNS structural guards** — PLTE is rejected if duplicated, if it
  appears after IDAT, if its length exceeds 768 bytes, or if it is not a
  multiple of 3; tRNS spans are re-validated within `(src, len)` in the color
  pass and must have the correct length for the color type
  ([`src/png_color.cyr:150`](src/png_color.cyr)). Failure →
  `CHITRA_ERR_BAD_CHUNK`.
  ⚠ **Since 1.1.1 the facts the chunk list has already settled are refused
  before the first allocation**, at the end of the chunk walk
  ([`src/png_filter.cyr:976-1005`](src/png_filter.cyr)): colour type 3 with no
  (or an empty) PLTE, a palette tRNS longer than the palette, and a colour-type
  0 / 2 tRNS that is not 2 / 6 bytes. Through 1.1.0 the colour pass refused them
  only after the IDAT concatenation, the inflate buffer, the scanlines and the
  RGBA buffer had been allocated — a **2,116-byte** 4096×4096 depth-1 palette
  PNG with no PLTE spent **71,335,368 bytes** to return `CHITRA_ERR_BAD_CHUNK`,
  in an arena that never frees. The early checks sit after the bomb caps (a
  bomb keeps `CHITRA_ERR_DIMENSIONS`) and mirror the colour pass's conditions
  exactly, so no accept/reject outcome moved — only what a refusal costs. The
  colour-pass checks remain, as defence in depth for its `@internal` entry.
- ✅ **Structural completeness checks** — IEND must be zero-length; a
  structurally valid PNG with zero IDAT is rejected before any divide on the
  scanline geometry; and a **second IHDR** is malformed (§ 5.6 allows one) —
  through 1.1.0 it fell to the unknown-critical-chunk branch and reported
  `CHITRA_ERR_UNSUPPORTED`, "valid but declined" (1.1.1). Failures →
  `CHITRA_ERR_BAD_CHUNK` / `CHITRA_ERR_NO_IDAT`.
- ✅ **Fail-fast short reads** — chunk headers, chunk data, and CRC spans are
  all bounds-checked against the remaining input before they are scanned, so a
  truncated stream is detected during the walk rather than read past.

Added in **0.3.3** by the [P-1 sweep](docs/audit/2026-08-23-audit.md). That
audit found **no memory-safety defect** — no out-of-bounds access and no
integer overflow into an allocation — so the mitigations below are
conformance, resource and defence-in-depth rather than exploit fixes:

- ✅ **Unknown critical chunks abort** — PNG § 5.4's ancillary bit is honoured.
  An unrecognised *critical* chunk by definition changes how the image is to be
  interpreted, so rendering the image anyway means rendering a stream whose
  meaning the decoder does not understand. Failure → `CHITRA_ERR_UNSUPPORTED`.
  Unknown *ancillary* chunks remain skippable, and a dedicated test asserts
  that so this cannot silently become blanket rejection.
- ✅ **tRNS ordering and uniqueness** — tRNS is now at-most-once and must
  precede IDAT, matching the discipline PLTE always had. The PLTE ordering test
  also moved from an accumulated byte count to an explicit `seen_idat` flag: a
  spec-legal **zero-length IDAT** adds nothing to the count and had defeated
  the old guard. Failure → `CHITRA_ERR_BAD_CHUNK`.
- ✅ **JPEG amplification cap** — output:input is bounded by
  `CHITRA_MAX_JPEG_RATIO`, the JPEG analogue of the PNG inflate-ratio cap.
  JPEG needs it *more*: the entropy bit-reader zero-pads past end-of-data, so a
  hostile file needs **no scan payload at all** — the declared SOF0 geometry
  alone drives every allocation and every IDCT. Because the bump allocator
  never reclaims, that made exhaustion **cumulative across decodes**: a handful
  of ~150-byte files rather than a stream of large ones. Demonstrated, not
  argued — with the cap disabled a 150-byte fixture decodes to a full
  4096×4096 image. Failure → `CHITRA_ERR_DIMENSIONS`.
- ✅ **Marker classification is exhaustive** — standalone markers (SOI, EOI,
  RSTn, TEM) and the T.81 Table B.1 reserved range are rejected rather than
  skipped by length. Treating them as segments made the walk read the next two
  stream bytes as a length and skip that far: bounds-checked, so never an
  overread, but a cursor steered by attacker input. Failure →
  `CHITRA_ERR_JPEG_MARKER`.
  **1.1.1 finished the table**: `0xC8` (JPG), `0xDE` (DHP), `0xDF` (EXP) and
  `0xF0`–`0xFD` (JPGn, JPEG-LS among them) name processes chitra does not
  decode, yet fell through to the length-skip, so a file carrying one ahead of
  its SOF0 decoded with `seen_iend = 1` where libjpeg refuses it. They now
  refuse as `CHITRA_ERR_JPEG_MODE`. An SOS with no frame header in front of it
  is a misplaced marker, `CHITRA_ERR_JPEG_MARKER` (it read `JPEG_SOF`).
- ✅ **The refusal names the mode, not a symptom of it (1.1.1).** libjpeg writes
  its DQT segments before the SOF, and cjpeg emits SOF1 exactly when a
  quantization value exceeds 255 — every cjpeg file at quality 23 or below.
  chitra refused a 16-bit table (`Pq = 1`) on sight, so all of those, and their
  progressive and arithmetic siblings, came back `CHITRA_ERR_JPEG_DQT` ("bad
  quant table") and a consumer routing `CHITRA_ERR_JPEG_PROGRESSIVE` to a
  fallback decoder saw a corrupt file instead. A 16-bit table ahead of the frame
  header is now length-checked, consumed without being stored, and judged by
  the SOF that follows: SOF1 → `JPEG_MODE` (22), SOF2 → `JPEG_PROGRESSIVE` (19),
  SOF9 → `JPEG_ARITHMETIC` (20). With SOF0 — or after it — it is still
  `CHITRA_ERR_JPEG_DQT`.
- ✅ **Entropy-stream conformance** — `0xFF` fill runs are collapsed on both
  the header and entropy sides (§ B.1.1.2), and a ZRL run past coefficient 63
  is rejected like the run overrun beside it instead of exiting as a clean
  decode. The first accepts valid input that was previously refused; the second
  refuses corrupt input that was previously accepted.
- ✅ **A damaged scan cannot report a clean close (1.1.1).** `seen_iend` now
  also reads 0 when a restart marker arrives out of its modulo-8 sequence (an
  interval lost or repeated: the decoder resyncs on it, so every bit is real but
  later MCUs sit in the wrong place) and when entropy bytes remain that no MCU
  consumed (libjpeg's "extraneous bytes"). Neither is an error — chitra returns
  the image, as libjpeg does. And a restart-interval file **truncated** inside
  its scan now decodes partially with `seen_iend = 0`, exactly as a file without
  DRI always has: through 1.1.0 the exhausted span at the next restart point was
  refused as `CHITRA_ERR_JPEG_ENTROPY`, so a partial download of any camera or
  phone JPEG with restart markers was refused outright. A restart point holding
  something other than an RSTn still refuses.
- ✅ **The error path cannot fail silently** — `chitra_err_new` no longer
  returns `0` when its 16-byte allocation fails. It previously stored through a
  null pointer *and* returned 0, which every caller reads as "no error" —
  inverting the failure contract at the exact moment a failure must be
  reported. A BSS-resident fallback `ChitraErr` keeps the contract intact once
  the heap is gone.
- ✅ **The § A.2 scan model is fully implemented (0.8.0), so nothing in it is
  approximated** — interleaved, non-interleaved (§ A.2.2), partially
  interleaved (§ A.2.3), single- and multi-scan all decode. This bullet used to
  describe a refusal, and the refusal is gone: 0.6.0 implemented the `Nf = 1`
  case and 0.8.0 the rest, so **`Ns < Nf` is no longer a rejection at all**.
  What replaced the gate as the bound is the **per-component coverage
  bitmask** — a component may be decoded exactly once, so a file gets at most
  `Nf` scans and every scan must name something new (refused in
  `_chitra_jpeg_parse_sos`, [`src/jpeg.cyr:188`](src/jpeg.cyr), set at `:195`; the
  driver `_chitra_jpeg_decode_scans` at `:1315` reads the mask at `:1429`). That is what makes the scan walk
  terminate; no scan counter and no resume tripwire were added, because neither
  could fire before coverage does. **Within** one scan the components must
  follow frame order (T.81 § B.2.3, refused at `:173` since 1.1.1 — libjpeg
  enforces it and cjpeg will not write anything else; chitra had accepted all
  five permutations of a 4:4:4 scan). The order of the *scans* stays free. The measured reason it was not relaxed
  earlier still stands as the reason it needed its own cut: a naive relaxation
  makes those files **decode to a wrong image with no error raised**. See
  [ADR 0006](docs/adr/0006-defer-jpeg-multiscan-resumption.md), amended.
- ✅ **The amplification denominator excludes bytes the decoder never reads
  (0.6.1).** `CHITRA_MAX_JPEG_RATIO` divided by the whole file length, so an
  attacker bought allowance with padding: a 16,556-byte file, 16,404 bytes of
  which were APPn segments the marker walk skips wholesale, declared 4096×4096
  and **decoded, spending 117,463,728 bytes**. That is the 0.5.3 BMP-RLE
  wrong-denominator defect, live in the JPEG path. The denominator is now a
  structural entropy-span walk that stops at the first marker which is neither
  byte-stuffing nor RSTn, so padding before *or* after the scan buys nothing.
  ⛔ **Until 1.1.1 that held for the verdict but not for the bill.** The
  whole-image bound on the *summed* spans (GATE 2) ran only once every scan had
  decoded — every plane already allocated — and the only gate in front of the
  planes (GATE 0, 1.0.3) measured `len`, which counts padding. So 4,200 bytes of
  APP1 bought a 16,658-byte three-scan file back the full **50,354,832 bytes**
  1.0.3 had retired, and 12,300 bytes before the frame or after EOI did the same
  for a single scan. The sum is byte-structural, so an allocation-free pre-pass
  (`_chitra_jpeg_structural_espan`) now computes it from the scan headers and the
  segment lengths alone and GATE 2 refuses **before any plane exists**
  ([`src/jpeg.cyr:1362-1368`](src/jpeg.cyr)); the post-decode GATE 2 stays as
  the exact backstop. Padding no longer buys the planes back: each of those
  files now refuses for the 22,160-byte per-frame table cost.
- ✅ **The refusal path is cheap (0.6.1).** A JPEG refused for good reason cost
  **22,160 bytes** on every call — the quantization store and eight Huffman
  records, allocated before any check could reject the file, on an allocator
  that never frees. That is ~1,400:1 amplification on the path a consumer under
  attack takes most often. Tables now allocate when a DQT or DHT first defines
  something: **400 bytes**. The `== 0` guard makes it at-most-once per frame,
  which matters because a single DHT segment may carry **3,854 table
  definitions** — allocating per definition would have replaced a flat cost
  with one that scales with file size (9,496,704 bytes from a 64 KB file).
  ⚠ **"First defines something" is true as of 1.1.1, not 0.6.1.** Both parsers
  allocated on segment *entry*, ahead of every table header, so a DQT or DHT
  that defined nothing (`Lq`/`Lh` = 2) or whose first header was malformed paid
  the whole store: the 12-byte `FF D8 FF DB 00 02 FF C4 00 02 FF D9` spent
  22,160 bytes (~1,847:1) and the 7-byte `FF D8 FF C4 00 03 00` 20,112. The
  store is now allocated immediately before the first store into it, once that
  table's header has validated, so an empty segment costs nothing.
- ✅ **A caller can bound one decode (0.6.1).** `chitra_image_decode_budget`
  refuses before beginning any decode whose RGBA8 output would exceed
  `max_bytes`, at a cost of 16 bytes (128 for a BMP file). It bounds the **output**,
  not the peak, and it does not cover sankoch's allocations — all stated on the
  function and in [ADR 0008](docs/adr/0008-byte-budget-as-shipped.md), because
  a memory guarantee that is not exact is not a guarantee.
  ⚠ **Since 1.4.0 the budget also governs size** ([ADR 0015](docs/adr/0015-the-decode-context.md)):
  under it the fixed 4096×4096 pixel cap and 256 MB raw cap give way to
  `max_bytes / 4` pixels and ~`2 × max_bytes` single buffers, so the worst-case
  working set is a multiple of the budget rather than of 16.7 MP — about 4× the
  output for an Adam7 16-bit PNG. **A budget is now a real bound only if the
  caller sets it to what it can spend.** `CHITRA_MAX_DIM` and every
  amplification ratio still apply under any budget, so a small file still
  cannot buy a large decode.
- ✅ **A caller can bound a process (1.4.0).** `chitra_image_decode_budget_via`,
  `chitra_jpeg_decode_cmyk`, `chitra_png_decode_rgba16` (1.5.0) and
  `chitra_ico_decode_at` (1.6.0) take a stdlib `Allocator`: every working buffer
  is returned to it before the call returns (all of them on a refusal), and
  `chitra_image_free` returns the image. Measured by a counting allocator in
  the suites and in the JPEG fuzzer on hostile input: two blocks live after a
  decode, none after the free, none after a refusal. What still leaks per
  decode is the 16-byte `ChitraErr` of a refusal.
- ✅ **Progressive JPEG has a work bound, not just a size bound (1.4.0).** An
  AC scan can cover every block in a few bytes, so a progressive file's cost is
  not proportional to its entropy. chitra refuses a bogus progression (libjpeg
  only warns): a coefficient's first scan only once, each refinement exactly one
  bit below the last, `Al ≤ 13` — at most 14 scans per coefficient — and at most
  **256 scans per file**, counted before any buffer is allocated
  (`CHITRA_ERR_DIMENSIONS`). [ADR 0013](docs/adr/0013-progressive-jpeg.md).
- ✅ **A 3-component JPEG is not assumed to be YCbCr (0.6.1).** The Adobe APP14
  colour transform is read, then the SOF0 component ids, then the JFIF default.
  Guessing produced a silent whole-image colour error on real `cjpeg -rgb`
  output — 1,149 of 1,536 bytes wrong. An undefined transform is declined
  rather than guessed at.
  Since 1.0.3 a JFIF APP0 outranks all three (JFIF *defines* three components
  as Y/Cb/Cr), which is libjpeg's order. **1.1.1 tightened when that evidence
  counts.** An APP0 is JFIF only with a payload of at least 14 bytes (libjpeg's
  `APP0_DATA_LEN`): a bare 5-byte `"JFIF\0"` had outranked an explicit
  `transform=0`, and nine spliced bytes sent a `cjpeg -rgb` file's RGB samples
  through BT.601 again. APP0 and APP14 after the first SOS are skipped, so the
  colour space is fixed by what precedes the first scan — a segment spliced
  between scans had been re-deciding the colour of samples already decoded. And
  the transform is judged once, at the first SOS, where it decides something: a
  3-component frame with no JFIF declines a transform above 1 as
  `CHITRA_ERR_UNSUPPORTED`; a grey or JFIF frame ignores the byte, as libjpeg
  does; and a 4-component YCCK frame now reports `CHITRA_ERR_JPEG_COMPONENTS`
  rather than 4.
- ✅ **The ΣHj·Vj ≤ 10 cap is conditioned, not relaxed (0.6.0)** — T.81 § B.2.3
  conditions it on `Ns > 1`, and it bounds an interleaved MCU. As of **0.8.0 it lives at the scan
  header** ([`src/jpeg.cyr:222`](src/jpeg.cyr)), summed over the *scan's* own
  components rather than the frame's — which is where § B.2.3 puts it, and
  which is required for correctness: applied frame-wide it rejected files
  libjpeg writes, since `cjpeg -sample 4x4,1x1,1x1 -scans` is legal, sums to
  18, and every scan in it is non-interleaved. That position is still ahead of
  every allocation, because planes are allocated per scan by
  `_chitra_jpeg_decode_one_scan` after the scan header parses. Its reachability was proven in **both** directions before release: with
  the condition removed a legal one-component file rejects again, and with the
  cap itself removed a three-component file declaring ΣHj·Vj = 24 decodes to
  garbage. A conditioned cap that quietly became dead code is exactly the 0.5.3
  BMP finding.

> Note on two narrow codes: `CHITRA_ERR_INTERLACE` and `CHITRA_ERR_BIT_DEPTH`
> ([`src/error.cyr:46-47`](src/error.cyr)) are validity rejections, not
> capability limits — chitra decodes Adam7 and every spec-legal bit depth, so
> they fire only on genuinely illegal values (an interlace method outside
> {0,1}, or a bit-depth × color-type pair outside § 11.2.2 Table 11.1, e.g.
> color-type-3 at depth 16). Their enum comments were corrected in 0.3.2, and
> **0.9.0 replaced both `chitra_err_name` strings** for the same reason — they
> read as capability limits ("interlace unsupported" / "bit depth unsupported")
> and now read "illegal interlace method" / "illegal bit depth for color type".
> Error *codes* are frozen at 1.0.0; the human-readable strings explicitly are
> not, so match on `chitra_err_code`. See
> [`docs/audit/2026-06-26-audit.md`](docs/audit/2026-06-26-audit.md).

### BMP (0.4.0)

BMP has **no checksum of any kind** — no per-chunk CRC like PNG, nothing. Every
byte reaching the parser is attacker-chosen with only chitra's own bounds to
turn it away, so the header parser *is* the entire perimeter:

- ✅ **Every header field validated before it derives another**, and every
  derived size capped before allocation: dimensions against
  `CHITRA_MAX_DIM` / `CHITRA_MAX_PIXELS`, `stride * height` against
  `CHITRA_MAX_RAW_BYTES`. Failures → `CHITRA_ERR_DIMENSIONS`.
- ✅ **The pixel-data offset is attacker-controlled.** It is a header field —
  not "wherever the palette ended" — so it can point anywhere in or past the
  buffer. The full `data_off + stride * height` span is validated against the
  input length before a single pixel is read. Failure →
  `CHITRA_ERR_TRUNCATED`. A **zero** offset means "immediately after the
  headers", and since 1.1.1 that inferred start also skips the optional colour
  table a 16/24/32-bpp file declares through a non-zero `biClrUsed` — with no
  palette at those depths it had landed on the table and decoded its entries as
  pixels, with no error.
- ✅ **Palette span and index bounds.** The palette span is validated against
  the input length, and every index is **hard-rejected** against the declared
  entry count rather than clamped — the same posture as the PNG palette path.
  Failure → `CHITRA_ERR_BMP_PALETTE`.
- ✅ **Run-length streams (0.5.1)** decode with the guards carrying the weight,
  not the codec. Termination is **structural** — every opcode consumes at least
  two bytes and the cursor only advances, so the loop cannot spin. Every write
  is bounds-checked **individually**, so a run past the end of a row is
  rejected rather than clipped (clipping would silently decode a different
  image than the file encodes). **Delta** — which moves the write cursor by
  attacker-chosen `(dx, dy)` unrelated to anything written — is checked against
  both dimensions **at the jump**, because a delta past the end followed by no
  writes is still malformed. Failure → `CHITRA_ERR_BMP_RLE`. A top-down RLE DIB
  is rejected outright, and `BI_RLE8`/`BI_RLE4` must match 8/4 bpp.
- ✅ **Channel masks (0.5.2) are validated as attacker input.** The
  `BI_BITFIELDS` masks are four DWORDs that drive every shift and width the
  pixel loop uses, so each must be a single **contiguous** run of bits (a split
  mask names no channel any format produces), channels must not **overlap**
  (two claiming the same bit is a contradiction, not a blend), every mask must
  fit **inside the pixel word** (a 24-bit mask on a 16-bpp image reads bits
  that are not there), and at least one color channel must be present or the
  pixel names nothing. All reject at parse with `CHITRA_ERR_BMP_MASK` — an
  unvalidated width feeds a shift, and an unvalidated shift is how a decoder
  reads outside its own pixel.
  **0.5.3 corrected three defects in that machinery**, none of which a fuzzer
  could see because none crash: the validated masks were then **ignored** at
  32 bpp unless the file also declared an alpha mask (a real file decoded with
  red and blue swapped); masks were honoured under `BI_RGB`, where Microsoft
  states they are *"valid only if compression is `BI_BITFIELDS`"*, so a V4
  file with a stale alpha mask over padding decoded **fully transparent**; and
  `BI_RGB` defaults were injected into bitfields files, which made the
  "at least one colour channel" guard **unreachable dead code** — the defaults
  erased exactly the condition it tests. A guard that cannot fire is worse
  than no guard, because it also documents a protection you do not have.
  **1.1.1 corrected the widening of channels wider than 8 bits.** Bit
  replication (which governed every sub-8-bit field until 1.4.0 made those
  round — [ADR 0011](docs/adr/0011-bmp-samples-mean-what-the-format-says.md)) degenerated there to
  truncation, off by one on about a quarter of samples. chitra now uses
  ImageMagick's mapping — the field placed at the top of a 16-bit sample,
  `x16 = v << (16 − w)` (or `v >> (w − 16)` above 16 bits), then
  `round(x16 / 257)` — which matched ImageMagick on every value of the 9-, 10-,
  11-, 12-, 16- and 24-bit fields measured, where the § 13.13 rescale still
  disagreed in both directions.
- ✅ **RLE amplification cap (0.5.3)** — `CHITRA_MAX_BMP_RLE_RATIO` = 4096
  bounds decoded output against RLE bytes **consumed**. Demonstrated, not
  argued: a **1,082-byte** RLE8 file declaring 4096×4096 decoded into ~64 MB
  the bump allocator never reclaims. Measuring *consumed* rather than *file
  size* is the whole guard — the first version measured the file, and
  appending 512 KB of padding raised the attacker's own allowance. A solid
  4096×4096 image genuinely needs ~137 KB of RLE, so the cap leaves 8.5×
  headroom over the format's own best case. Failure → `CHITRA_ERR_DIMENSIONS`.
- ✅ **Accepted DIB header sizes are an allow-list**, not a lower bound:
  12 / 40 / 52 / 56 / **64** / 108 / 124 — 64 being the OS/2 2.x
  `BITMAPCOREHEADER2` admitted in 0.7.2, whose fields past +40 are
  units/recording/rendering, so its mask fields are deliberately *not* read —
  and whose compression codes diverge from Windows' at 3 (Huffman 1D) and 4
  (RLE24), so since 1.1.1 any compression ≥ 3 on that header is
  `CHITRA_ERR_BMP_COMPRESSION` rather than bitfields read from a header that
  has no mask fields.
  The other OS/2 sizes (16..60) are still refused: their compression and
  clrused fields are absent and would have to be guessed. An unrecognised size
  rejects rather than being treated as "at least an INFO header". **0.7.2 also
  rejects `BI_ALPHABITFIELDS` on a 52-byte V2 header** rather than relocating
  its mask — that header has room for three masks and the compression names
  four, and ImageMagick refuses the combination outright, so there is no
  reference to agree with and guessing where the fourth field lives would be
  the 0.5.3 defect in a new costume. **`BI_JPEG` and `BI_PNG` are refused outright** — honouring them
  would have a decoder re-enter itself, and a recursion surface is better
  declined than bounded.
- ✅ **`planes != 1` is a malformed header, not a feature.** There has never
  been a multi-plane BMP in the wild, so accepting one would only widen the
  parser for no input that exists.

### GIF (0.5.0)

GIF, like BMP and JPEG, carries **no checksum**. It also carries the only
decompressor chitra implements itself: `sankoch` supplies DEFLATE, not LZW, so
there was nothing to delegate to. That makes `src/gif_lzw.cyr` the newest
attack surface in the tree, and it is written against the three shapes a
hostile LZW stream takes:

- ✅ **Unbounded expansion.** LZW is a compressor — a few hundred bytes expand
  without limit. Output is capped at the frame's exact pixel count, so
  expansion past one screenful is a rejection, not an allocation. Failure →
  `CHITRA_ERR_GIF_LZW`.
- ✅ **Cyclic prefix chains.** Emitting a code walks its prefix chain
  backwards; a corrupt dictionary pointing forward or at itself turns that into
  an infinite loop. Entries are only ever added with `prefix < the index being
  written`, so chains strictly decrease and cannot cycle — and the walk is
  **additionally** bounded by the dictionary size, because a guard you can
  reason about is worth less than one you cannot get past.
- ✅ **Out-of-range codes.** A code above `next_code` has no entry and is
  rejected; the single legal exception (`code == next_code`, the KwKwK case) is
  handled explicitly rather than by reading past the dictionary.
- ✅ **A truncated LZW stream never zero-pads** — but note precisely what that
  does and does not mean, because the distinction is the guarantee. The bit
  reader returns exhaustion rather than fabricated bits: JPEG zero-pads past
  end-of-data because a truncated scan still has a well-defined block to
  finish, LZW has no such notion, and padded bits would fabricate dictionary
  entries out of nothing. It does **not** mean the decode rejects. Running out
  of codes is *tolerated as a clean end*, because real encoders in the wild omit
  the End code; chitra returns the partial frame with the unwritten tail
  zero-filled (ADR 0005's posture — decode what is there) and reports the
  shortfall through **`chitra_image_seen_iend() == 0`** (0.7.0). A caller that
  must distinguish a complete frame from a prefix has to read that accessor;
  the error channel will not tell it. Byte-level truncation of the file itself
  — a sub-block chain running off the end — still rejects with
  `CHITRA_ERR_TRUNCATED`. The same tolerance now covers the case it used to
  miss (1.1.1): a **full** frame with no End code, followed only by the last
  byte's padding — fewer than 8 bits — ends there, as ImageMagick and ffmpeg
  end it. Through 1.1.0 that padding read as one more code whenever it was a
  whole code wide, one pixel past the frame, and the file was refused as a bomb:
  34 of 150 such files, depending only on bit alignment.
- ✅ **Sub-block chains** — every length byte is bounds-checked against the
  input, and the gathered payload is capped at the input length, so a chain
  cannot make chitra hold more than the file itself. The same walk skips
  unknown extension blocks, which is what makes an unrecognised extension
  harmless rather than a parse failure.
- ✅ **The frame rect must lie inside the logical screen** it claims to paint.
  A frame hanging off the canvas edge is rejected, not clamped — clamping would
  silently decode a different image than the file describes.
- ✅ **Palette indices hard-rejected** against the table in force (a local
  color table overrides the global one for its image) — across the whole
  decoded index plane, and since 1.1.1 **before the canvas is allocated**. The
  check used to live in the paint loops, which run after the logical-screen
  canvas exists, so a 35-byte file naming a 4096×4096 screen and one
  out-of-range index spent 67,109,120 bytes to be refused.
- ✅ **Amplification cap (0.5.3)** — `CHITRA_MAX_GIF_RATIO` = 16384 bounds
  the decoded frame against the compressed stream, checked **before** the
  allocation it exists to prevent (the first version fired after it). A
  **797-byte** GIF declaring 4096×4096 — 2 LZW bytes — decoded into ~64 MB. The
  cap is deliberately looser than PNG's 1100:1 because **LZW's legitimate
  compression of degenerate content is close to the bomb ratio**, so it bounds
  the extreme case, not the merely aggressive one. Failure →
  `CHITRA_ERR_DIMENSIONS`.
  ⚠ **Its units are frame pixels per gathered LZW byte (corrected 1.1.1).** A
  frame is admitted iff `fw × fh ≤ comp_len × 16384`, where `comp_len` is the
  LZW payload the sub-block walk gathered — so a 4096×4096 frame needs at least
  **1,024** LZW bytes, and ImageMagick's own solid 4096×4096 GIF carries 11,513
  of them (~1,457 pixels per byte): **~11× headroom**. Through 1.1.0 the source
  comment, the CHANGELOG and the 0.5.3 audit did the arithmetic in RGBA bytes
  (a 4 KB floor, ~3× headroom), and this bullet put the solid file at ~13 KB;
  the cap itself has not changed. It still refuses the 797-byte bomb by a
  factor of 512.

  **Scope, stated because 0.6.1 narrowed it**: the ratio bounds the **frame**
  (`fw * fh`), not the RGBA8 buffer chitra returns. 0.6.1 removed the canvas
  check as unsound — an 81-byte GIF declaring a 1920×1080 logical screen and
  painting a small first frame into it is the ordinary shape of an optimised
  animation, and the cap was refusing it. So `screen_w * screen_h * 4` is
  bounded by `CHITRA_MAX_PIXELS` / `CHITRA_MAX_RAW_BYTES` alone. This is the
  same **accepted risk** the PNG bullet carries, for the same reason: at the
  canvas level the bomb and the legitimate file have the same shape.
- ✅ **Graphic Control Extension block size validated (0.5.3)** — it is fixed
  at 4, and every field after it was addressed by a fixed offset. A GCE
  declaring another size had chitra read the packed byte and transparent index
  from bytes that are not those fields. Failure → `CHITRA_ERR_GIF_HEADER`.
- ✅ **The transparent index is per-GCE (0.5.3)** — a GCE governs the graphic
  that follows it, including one that turns transparency **off**. The index
  was only ever set, never cleared, so an earlier GCE's value survived a later
  one revoking it and keyed pixels the file said were opaque. Cyrius `var`
  declarations are function-scoped, and this is what that costs in a long
  function.

GIF's line-by-line audit landed in **0.5.3**
([report](docs/audit/2026-08-24-audit.md)). It found no memory-safety defect
in the LZW decompressor; the one memory finding was a prefix-chain guard set
**one looser than the buffer it protected** (4097 possible stores into 4096
bytes) — unreachable in practice, since the longest real chain is ~4092, but a
guard one looser than its buffer is a latent overflow, not a margin.

### ICO and CUR (1.6.0)

A container without a checksum, whose directory is entirely the file's word
([ADR 0017](docs/adr/0017-ico-and-cur.md)). Its pictures go through the PNG and
BMP guards above; these are the container's own:

- ✅ **One level, never more.** An entry reaches the PNG or the BMP decoder, and
  neither can come back to the container or to the router. An icon in an icon is a
  DIB header that does not exist → `CHITRA_ERR_BMP_HEADER`.
- ✅ **The weak magic is not believed by itself.** `00 00 01 00` is an icon only with
  a whole directory of 1 to 1,024 pictures, one of which begins where it points.
  Else → `CHITRA_ERR_SIGNATURE`.
- ✅ **Where a picture begins is checked before it is read**: in the directory or where
  an earlier entry's does → `CHITRA_ERR_ICO_ENTRY`, past the end →
  `CHITRA_ERR_TRUNCATED`. It ends where the next one in the file begins, or with the
  file. A decoder is handed those bytes and their length, and nothing of the file
  around them.
- ✅ **The pictures of a file share no byte**, so that decoding all of them is held
  to the same output for each byte of the file as decoding one. Without it, 1,024
  entries over one small 4096×4096 PNG would order 64 GB of decoding.
- ✅ **A wrong entry takes nothing from the others**, unless it points at what reads as
  a picture's header inside another one. That picture is then cut off: a file can
  spoil itself, and nothing more.
- ✅ **Size and depth come from the picture's own header**, and the budget is held
  against those. The directory's are not read, nor is its size in bytes.
- ✅ **Choosing costs no memory, and a bounded time**: the longest directory there
  can be, 1,024 pictures, takes about 10 ms to choose from, and about 30 ms in the
  worst order found, the last picture first (measured, x86_64, the decode of a 2×2
  picture included). A PNG's chunks are walked by their lengths: 1.3 million empty
  ones, 16 MB, take about 70 ms. All of it is twice that under a budget, which asks
  first.
- ⚠ **A cursor's hotspot is passed on unchecked.** It may lie outside the picture;
  hold it to the picture's size before using it.

ICO has had no audit of its own yet. What stands for it: the suite
(`tests/tcyr/ico.tcyr`, each guard seen to fail it when removed, but for the one
against an entry past the end, whose answer the decoders repeat; and every file cut
at every length against an unmapped page), and a fuzz harness that holds the count,
the entry, the decode and the router to one story, and the pictures beside a wrong
entry to what they are without it.

## What chitra does NOT do

For threat-modeling clarity, chitra has no:

- **Network access** — no sockets, no fetch of any kind.
- **Filesystem access** — the consumer hands in bytes; chitra never opens,
  reads, or writes a file.
- **Process spawning** — no `exec`, no `system`, no subprocess.
- **stdout / ANSI / terminal emit** — chitra returns an RGBA8 buffer; it has no
  CLI and produces no escape sequences. (The one exception is
  `chitra_err_print_name`, which writes a fixed, decoder-controlled error name
  to stderr — never attacker-derived text.)
- **Persistent state** — no config files, no cache, no global mutable state
  across calls.
- **Crypto / TLS / hashing** — beyond the CRC-32 / Adler-32 integrity checks
  that `sankoch` performs as part of PNG/zlib validation.

This minimal-surface posture is durable; expanding it (e.g. adding a file or
network entry point) requires explicit justification and a re-audit. The
default allocator is the stdlib bump allocator with no per-block free
(`chitra_image_free` is a no-op for its images — see
[`docs/architecture/003-bump-allocator-no-free.md`](docs/architecture/003-bump-allocator-no-free.md)),
which keeps lifetime reasoning simple. A caller decoding many images in one
process passes its own `Allocator` to `chitra_image_decode_budget_via` (1.4.0)
and frees each image with `chitra_image_free`.

## Reporting vulnerabilities

Report vulnerabilities privately to **security@agnos.dev**. Do not open public
GitHub issues for security bugs.

We will:

- Acknowledge receipt within **48 hours**.
- Provide a fix timeline within one week.
- Coordinate disclosure — default **90 days** from acknowledgment, or whenever a
  fix lands and propagates to consumers (mabda, kii), whichever is sooner.

For format-specific issues (e.g. a known libpng / lodepng / stb_image / libjpeg
vulnerability), please cite the CVE ID. If chitra inherits an issue by faithfully
implementing the PNG, JPEG, BMP, GIF or ICO format, the fix may involve hardening
chitra's parser beyond spec.

## Audit history

**2026-10-15** — [P(-1) sweep of all four formats, the sankoch boundary and the
gate stack](docs/audit/2026-10-15-audit.md), gating 1.1.1 — the first since the
dependency boundary moved to the sankoch 2.8.7 `zlib` profile. The repairs it
produced are the items marked **1.1.1** above; the report carries the counts.

**2026-09-10** — [P-1 sweep of all four formats and the gate stack](docs/audit/2026-09-10-audit.md),
gating 1.0.3. Eleven adversarial lenses, every candidate put to two independent
skeptics with opposing jobs: 41 confirmed, 5 split, 2 refuted → **19 distinct
defects**, all repaired with mutation-checked regression tests. **No
memory-safety defect and no wrong-output defect on well-formed input.** What it
found instead: a null dereference on a valid PNG under memory pressure; a JFIF
file whose colour space was overridable by its component ids; a truncated JPEG
scan reporting a clean close; every RLE BMP whose width is not a multiple of 4
refused; four refusal paths that allocated what they were refusing; and seven
gates that could not fire — including the frozen-surface check, which ran in no
CI workflow at all.

- [`docs/audit/2026-06-26-audit.md`](docs/audit/2026-06-26-audit.md) — the PNG
  decode-path audit
  ([`src/png_chunks.cyr`](src/png_chunks.cyr),
  [`src/png_filter.cyr`](src/png_filter.cyr),
  [`src/png_color.cyr`](src/png_color.cyr),
  [`src/png.cyr`](src/png.cyr), [`src/error.cyr`](src/error.cyr)).
- [`docs/audit/2026-06-27-audit.md`](docs/audit/2026-06-27-audit.md) — the
  baseline JPEG decode-path audit
  ([`src/jpeg_huffman.cyr`](src/jpeg_huffman.cyr),
  [`src/jpeg_idct.cyr`](src/jpeg_idct.cyr),
  [`src/jpeg_markers.cyr`](src/jpeg_markers.cyr),
  [`src/jpeg.cyr`](src/jpeg.cyr)); verdict: memory-safe — no reachable
  out-of-bounds, overflow, or divide-by-zero.

- [`docs/audit/2026-08-23-audit.md`](docs/audit/2026-08-23-audit.md) — the
  P-1 sweep of **both** decode paths (ten adversarial lenses, every finding
  put to two independent skeptics), gating 0.3.3. Verdict: **no memory-safety
  defect** — the confirmed findings were correctness, conformance, resource
  and defence-in-depth, and all were repaired in that cut. Introduced the
  in-tree fuzz harnesses.
- [`docs/audit/2026-08-24-audit.md`](docs/audit/2026-08-24-audit.md) — the
  P-1 sweep of **BMP and GIF** ([`src/bmp.cyr`](src/bmp.cyr),
  [`src/gif.cyr`](src/gif.cyr), [`src/gif_lzw.cyr`](src/gif_lzw.cyr)), gating
  0.5.3. Verdict: **no memory-safety defect** — no reachable out-of-bounds, no
  overflow into an allocation, no unterminated loop. **Seven of the nine
  confirmed findings were silent wrong output**, which is the finding about
  the *method* rather than the code: four fuzz harnesses and ~2.2 M cases had
  passed over every one of them, because none of them crash. Each was
  confirmed by decoding the same bytes with ImageMagick. Added the BMP-RLE and
  GIF amplification caps.

  **With this report every decode path of its time has been audited.** ICO and CUR
  (1.6.0) came after the last one.

> Coverage note: as of 0.5.3 every format but ICO (1.6.0) has been audited, and both
> hardening gates have been closed since 0.3.3. The fuzz gap
> is closed — `make fuzz` drives the decode entries of every format and the
> format-sniffing router under `--poison` (29,447,128 assertions, 0 failures),
> including JPEG entropy-segment mutation and the PNG scanline-
> and IDAT-stream-mutation modes added in 0.7.3; it runs in CI as of 0.7.3,
> and asserts the documented
> `(0, *err_out set)` failure contract as well as survival. Since 1.1.1 every
> harness runs under `--poison` — allocator redzones, exit 86 on an overwrite,
> because a small overflow into the next bump allocation does not crash and a
> plain run cannot see it — and CI's fuzz step *is* `make fuzz`, one definition
> rather than two loops over two harness sets. `make bench`
> measures decode latency for all five formats with a committed CSV history. Note
> that benchmarks are a performance signal, **not** a security one — `make
> test-all` and CI only *compile* the harness (`make bench-build`), never run
> it, so a slow host cannot fail a correctness gate. See
> [`docs/development/roadmap.md`](docs/development/roadmap.md).
