# 003 — Bump allocator: no per-block free; `*_free` are no-ops

Non-obvious constraint a reader cannot derive from the API shape: chitra's
public `*_free` functions look like deallocators but reclaim nothing. This note
records *how the world is* — not a decision (the allocator choice lives in
[`../adr/`](../adr/)) and not a how-to (see [`../guides/getting-started.md`](../guides/getting-started.md)).

## The fact

chitra allocates every heap object through the stdlib `alloc()` bump allocator
(included once in [`../../src`](../../src) via `lib.cyr`). A bump allocator hands
out memory by advancing a cursor; it has **no per-block reclamation**. There is
no `free()` counterpart in chitra's call graph — grep the source and the only
allocation primitive in use is `alloc()`. There are **30 call sites across 9
domain modules** as of 0.6.0:

- `src/png_filter.cyr` — the PNG parse path: the concatenated IDAT buffer, the
  inflated scanline buffer, the reconstructed pixel buffer, the Paeth/Up filter
  work rows, and the `ChitraPngRaw` record itself.
- `src/png_color.cyr` — the canonical-RGBA8 output buffer.
- `src/jpeg_markers.cyr` — the `ChitraJpegFrame` record plus its quant-table and
  Huffman-table side allocations.
- `src/jpeg.cyr` — the per-component MCU planes, the zig-zag/IDCT scratch, and the
  RGBA8 output buffer.
- `src/png.cyr` — the `ChitraImage` record (shared by every decoder; `src/ico.cyr`
  allocates nothing of its own).
- `src/error.cyr` — the 16-byte `ChitraErr` record.
- `src/bmp.cyr` — the palette span copy, the RLE index plane, and the RGBA8
  output buffer (0.4.0 / 0.5.1).
- `src/gif.cyr` — the index plane, the color-table copies and the RGBA8 output;
  `src/gif_lzw.cyr` — the LZW prefix / suffix dictionaries and the chain
  scratch (0.5.0).

None of these are ever returned to the allocator during a decode.

### The rejection path allocates too

Worth stating separately, because it is the least intuitive consequence and it
is measurable — though **0.6.1 fixed the worst of it**, and the before/after is
the point.

**Through 0.6.0**, a JPEG that was refused still cost **22,160 bytes** (ADR 0007
measured 22,096 before that release's own APP14 repair grew the frame record
from 320 to 384). A 15-byte file whose SOF0 declares 12-bit precision is
rejected correctly — but by then `_chitra_jpeg_scan_markers` had already
allocated the frame record, the quantization store (2,048 B) and eight Huffman
table records (19,712 B), none of which come back, and none of it memoized: every
call paid it again. A consumer fed hostile input paid for the files it *refused*,
at roughly 1,473:1 against a minimal one.

**Since 0.6.1** the table stores are allocated lazily — `_chitra_jpeg_alloc_quant` and
`_chitra_jpeg_alloc_huff` fire only when a DQT or DHT first defines something, each
guarded `== 0`, and **per frame rather than per definition** (a single DHT may
carry thousands of definitions, so per-definition allocation would trade a flat
cost for one that scales with file size). A refused JPEG now costs the frame
record plus the `ChitraErr`. ⚠ *"First defines something" became exact only in
1.1.1*: the allocation sat at segment entry, so an empty or malformed DQT/DHT
still paid the whole store (the 12-byte `FF D8 FF DB 00 02 FF C4 00 02 FF D9`
spent 22,160 bytes); it now waits until a table header has validated. The same
cut moved three more refusals in front of the allocations they used to follow —
PNG's chunk-list verdicts, GIF's palette check and JPEG's summed-span gate (see
SECURITY.md). For contrast: a JPEG rejected at the **signature**
costs 16 bytes, and a malformed PNG costs ~16.5 KB once — that one is sankoch's
table setup, memoized — then ~120 B per call.

Reducing this was the named prerequisite for the byte-budget surface, and both
halves shipped in 0.6.1: [`../adr/0007-byte-budget-surface-deferred.md`](../adr/0007-byte-budget-surface-deferred.md)
decided the shape, [`../adr/0008-byte-budget-as-shipped.md`](../adr/0008-byte-budget-as-shipped.md)
records what it became — two names rather than eight, with a refusal costing 16
bytes (128 for BMP).

## The `*_free` no-ops

Three "free" functions exist purely for API symmetry, and all are verified
no-ops that return `0`. Only **one is public**: `chitra_image_free`, frozen at
1.0.0. The other two are internal, visible in `dist/chitra.cyr` solely because
`cyrius distlib` strip-concatenates
([`../development/public-surface.md`](../development/public-surface.md)):

- `chitra_image_free(img)` — `src/png.cyr`. Body is `return 0;`. The header
  states it plainly: *"The stdlib `alloc` is a bump allocator with no per-block
  free, so this is a documented no-op kept for API symmetry (matches
  `_chitra_raw_free`) and a future arena-backed allocator. Safe on a 0 ptr."*
- `_chitra_raw_free(raw)` — `src/png_chunks.cyr`. Body is `return 0;`. Same
  rationale.
- `_chitra_jpeg_frame_free(f)` — `src/jpeg_markers.cyr`. Body is `return 0;`. The
  `ChitraJpegFrame` and its side allocations (quant / Huffman storage, the MCU
  planes) live in the same bump arena; same no-op rationale, safe on a 0 ptr.

Because the bodies ignore their argument entirely, **all three are safe to call on a
`0` pointer** — calling `chitra_image_free(0)` after a failed decode is a no-op,
not a crash. They are kept (rather than deleted) so that:

1. Consumer code that pairs a decode with a free reads naturally and stays
   forward-compatible.
2. If chitra ever swaps the bump allocator for an arena/region allocator that
   *can* reclaim, the call sites already exist — only the bodies change, the ABI
   does not.

## Consequence for consumers

A `ChitraImage`'s `pixels` (and every intermediate buffer the decode touched)
live until **the process exits or the underlying arena is reset** — not until
`chitra_image_free` returns. There is no way, through chitra's API, to release
one image's memory while keeping the process alive.

Therefore a long-running consumer that calls `chitra_png_decode` (or
`chitra_png_decode_rgba8`) in a loop **accumulates memory monotonically** — each
decode bumps the cursor further and nothing walks it back. This affects any
consumer doing repeated decodes (batch conversion, a server decoding many
uploads, a test loop).

### The intended pattern: decode → use → drop the arena

chitra is built for *decode-then-use-then-reclaim-the-whole-region*, not
per-image free:

- **mabda** (`gpu_texture_load_png`) decodes once, uploads the RGBA8 pixels to a
  GPU texture, and then the arena backing that decode is reclaimed wholesale —
  the CPU-side `pixels` were only ever a staging buffer, so a bump allocator with
  a region reset is exactly the right shape.
- A consumer that genuinely needs to decode many images in one long-lived
  process should drive the lifetime at the arena boundary rather than expecting
  `chitra_image_free` to give memory back.

> ⭐ **"Reset the region between batches" is safe advice again as of 1.0.2.**
> It was **unsafe for PNG through 1.0.1**: calling the stdlib's global
> `alloc_reset()` corrupted memory and broke the next PNG decode, because
> sankoch memoized its CRC-32 table as a raw pointer into the arena and could
> not see the reset — so chitra's per-decode `crc32_init_table()` call wrote
> 16 KB through a dangling pointer. BMP and JPEG were never affected. Fixed
> upstream by sankoch 2.7.10's arena canary and vendored here at the `6.6.2`
> pin (sankoch **2.7.14**); the reproduction was re-run, and both it and the
> negative control are recorded in
> [`005-alloc-reset-sankoch-hazard.md`](005-alloc-reset-sankoch-hazard.md).
> ⚠ The fix lives in gitignored `lib/`, so `tests/tcyr/alloc_reset.tcyr` pins
> it — a future pin bump could withdraw it with no diff in this repo.

Do **not** treat `chitra_image_free` / `_chitra_raw_free` / `_chitra_jpeg_frame_free`
as memory-pressure relief. They are markers, not collectors.

## Since 1.4.0: a decode can take the caller's allocator

The fact above still holds for every entry point that takes no allocator —
`chitra_image_decode`, `chitra_image_decode_budget` and the per-format decodes:
they allocate from the global bump allocator, and `chitra_image_free` is a no-op
for their images. But two entry points now take a stdlib `Allocator`
([ADR 0015](../adr/0015-the-decode-context.md)):
`chitra_image_decode_budget_via` and `chitra_jpeg_decode_cmyk`.

- Every allocation of such a decode goes through `_chitra_alloc(ctx, n)` (every
  call site in `src/` does, so a new one must too) and is **zeroed**, because
  the decoders were written against the global allocator's zeroed memory.
- The decode context records each block, and the entry point returns every one
  but the image record and its pixels before it returns — all of them on a
  refusal. So the peak across calls is one decode's working set plus the
  outputs the caller still holds, not a running sum.
- The record's `alloc`@56 names the allocator, and `chitra_image_free` returns
  the pixels and then the record to it. Call it once, after the last use.
- Two allocations still go elsewhere: the 16-byte `ChitraErr` (from the global
  allocator — `chitra_err` takes no allocator and has no free), and sankoch's
  one-time tables.

The "do not treat `chitra_image_free` as memory-pressure relief" advice above
stands for every image the global allocator made.

## See also

- [`../adr/0003-mabda-abi-compatibility.md`](../adr/0003-mabda-abi-compatibility.md) — why the
  `ChitraImage` / `ChitraErr` layouts (and thus the free no-ops' ABI) are pinned.
- [`002-flat-modules-distlib-concatenation.md`](002-flat-modules-distlib-concatenation.md) — why
  stdlib includes (`alloc.cyr` among them) live only in `lib.cyr`.
- [`005-alloc-reset-sankoch-hazard.md`](005-alloc-reset-sankoch-hazard.md) — why
  the arena-reset pattern above is unsafe for PNG today.
- [`../adr/0007-byte-budget-surface-deferred.md`](../adr/0007-byte-budget-surface-deferred.md)
  — the bounded-allocation entry point this note motivates.
- [`../audit/2026-06-26-audit.md`](../audit/2026-06-26-audit.md) — the audit
  that recorded the refusal-path allocation cost (a dated record of what was
  true then, not a current-state claim).
- [`../audit/2026-08-24-audit.md`](../audit/2026-08-24-audit.md) — the most
  recent audit.
- [`../development/state.md`](../development/state.md) — volatile state (versions, sizes, counts).
