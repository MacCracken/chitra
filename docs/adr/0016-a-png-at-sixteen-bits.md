# 0016 — A PNG at 16 bits per channel, through its own entry

**Status**: Accepted — extends [ADR 0010](0010-the-v1-surface.md)'s surface by one name
**Date**: 2026-12-29

## Context

PNG is the one format here that stores 16 bits per channel, and every entry
rescales them to 8 (§ 13.13): one value in 257 survives. For a picture that is
right. For **data in a picture** it is a loss that shows: hada, which makes game
textures, reads height maps, and a gentle slope of 8-bit heights comes out as a
staircase in the normal map made from it.

ADR 0010 froze `chitra_image_source_depth` so that a consumer could *learn* that
precision was discarded and "choose a higher-precision path". There was no such
path.

## Decision

**A new entry, `chitra_png_decode_rgba16(a, src, len, max_bytes, err_out)`,
returns every sample of a PNG at 16 bits**: a `ChitraImage` with eight bytes per
pixel, R G B A, each a **little-endian** u16 (PNG's own are big-endian), 65535
being full.

- **Depth 16**: the file's samples, unrounded. A tRNS key compares at full width,
  as it always has.
- **Every other depth, and palettes**, decode too, scaled by § 13.12's exact
  integer factor, so a consumer needs one path and not two.
  `chitra_image_source_depth` still says what the file had.
- **PNG only.** Anything else is `CHITRA_ERR_SIGNATURE`: no other format has more
  than 8 bits to give, and 8 bits dressed as 16 would hide that.
- **It refuses what the 8-bit entry refuses, with the same code.** Both run on one
  parser; below depth 16 it *is* the 8-bit color pass, and a widening.

It has the shape of `chitra_jpeg_decode_cmyk` ([ADR 0014](0014-cmyk-samples-not-colours.md)):
the caller's `Allocator` (0 for the global one), and a budget on the output, here
`w * h * 8`, with `chitra_image_decode_budget_via`'s contract
([ADR 0015](0015-the-decode-context.md)).

## Consequences

- **Positive** — nothing a PNG holds is out of reach any more, and nothing moved
  for the existing entries: their output, codes and costs are 1.4.2's.
- **Positive** — a depth-16 file decodes *faster* here than to 8 bits, which has to
  divide for every sample.
- **Negative** — the frozen surface grows by a name, and a second kind of
  `ChitraImage` has pixels that are not RGBA8 (CMYK is the first). Which it is
  depends on the entry that made it; the record does not say. Pixels are
  `chitra_image_channels` × 2 bytes apart here.
- **Negative** — the working set is larger: at most about 3× the output plus the
  compressed size, and the output is twice as large. Measured: a 97.4 MB
  4096×4096 RGBA16 Adam7 file peaks at 500 MB for its 134 MB.
- **Neutral** — colour management stays out of scope: gAMA, sRGB, iCCP and sBIT
  are skipped here as everywhere.

## Alternatives considered

- **A flag, or 16 bits from the existing entries for 16-bit files.** Every existing
  consumer would read twice as many bytes as it expects.
- **A field in `ChitraImage` for the bytes per sample.** Append-only, so it could
  be added; it would say what the caller has just asked for. It can still come if
  an entry ever returns either.
- **Gray in, gray out: one u16 per pixel for a height map.** A quarter of the
  memory for its one user, and a second output layout to freeze.
- **The file's big-endian samples as they lie.** No swap, and every consumer on
  every target would have to do it.
