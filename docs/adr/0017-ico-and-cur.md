# 0017 — ICO and CUR: a container, one level deep

**Status**: Accepted — lifts a scope guard; extends [ADR 0010](0010-the-v1-surface.md)'s surface by three names
**Date**: 2027-01-01

## Context

"ICO / CUR containers" stood among the roadmap's durable scope guards. Three
things moved it, all on 2026-12-31: voyager, the browser, meets `.ico` files as
pictures and as site icons; kii can show one as soon as something decodes it;
and the AGNOS icon work comes right after the desktop's new pointers.

An `.ico` is a directory — 6 bytes, then 16 for each picture — over pictures
that are each a whole PNG or a BMP without its `BITMAPFILEHEADER`. chitra has
both decoders, so a container anywhere else would have to carry chitra, and
reach into it for the DIB, which no public entry takes.

The guard was there for a reason that still holds: a container in front of
decoders is where a decoder learns to call itself. `BI_PNG` inside a BMP is
refused for exactly that ([roadmap](../development/roadmap.md#out-of-scope-durable-scope-guards)).

## Decision

**chitra reads ICO and CUR, one level deep.** A picture goes to the PNG or to
the BMP decoder. Neither can come back: `BI_PNG` and `BI_JPEG` stay refused, and
an icon, a JPEG, a GIF or a whole BMP file inside an entry is a DIB header that
does not exist. So nothing needs a depth counter.

### Three names

```
chitra_ico_count(src, len) -> pictures, or 0
chitra_ico_entry(src, len, i, w_out, h_out, bpp_out, x_out, y_out) -> 1 icon, 2 cursor, 0
chitra_ico_decode_at(a, src, len, i, max_bytes, err_out) -> ChitraImage* | 0
```

and one code, `CHITRA_ERR_ICO_ENTRY` (36). What is *not* there, in
[ADR 0008](0008-byte-budget-as-shipped.md)'s spirit:

- **No `chitra_ico_check_signature`.** A count of 0 says it.
- **No hotspot function.** It is two more outs of `chitra_ico_entry`, whose
  result says whether the picture is a cursor's.
- **No record for an entry.** It would be a third layout to freeze. Any out may
  be 0 when the caller does not want it.
- **No `chitra_ico_decode(src, len, err_out)`.** `chitra_image_decode` is that.
  The `_at` keeps the plain name free of a signature that the other four do not
  have.

`chitra_ico_decode_at` has the shape and the contract of
`chitra_jpeg_decode_cmyk` and `chitra_png_decode_rgba16`
([ADR 0015](0015-the-decode-context.md)). The image says what its picture is, as
it would on its own: `source_color_type` is a PNG's, or `0x200 | bpp`. Neither
record moves.

### What is trusted

The directory says four things that are nowhere else: how many pictures, where
each begins, which kind of file it is, and a cursor's hotspot. Those are read.
Its width, height, colours, depth and size in bytes are **not read at all**: the
picture says all of it itself, and it is what gets decoded. Real files have them
wrong: LLVM's `bugcatcher.ico` says 0 bits per pixel and is 4.

- **The magic is weak**, so a file is an icon only if its directory bears it out:
  whole, 1 to 1,024 pictures, and at least one that begins where it points, as a
  PNG or as a DIB header. A file that fails this is `CHITRA_ERR_SIGNATURE`, as
  every icon was before. 1,024 is also ImageMagick's bound (`MaxIcons`).
- **An entry is used only if** it points behind the directory and not to the
  picture of an earlier entry (else `CHITRA_ERR_ICO_ENTRY`), and inside the file
  (else `CHITRA_ERR_TRUNCATED`).
- **A picture ends where the next one in the file begins**, or with the file. So no
  byte is in two pictures. That is not about memory: every picture is read within
  its own span. It is about work. A caller may decode all of them, and 1,024
  entries over one small PNG of 4096 × 4096 would be 1,024 decodes of it. This way
  all of them together are held to the same output for each byte of the file as
  one is.
- **An entry that is refused is refused alone.** One that points to where no
  picture begins ends none either, wherever that is. ⚠ One that points into
  another picture, and by chance or on purpose to the four bytes that a DIB header
  begins with, does begin a picture there, and the one around it is cut off.
- **A file that is cut off** keeps the pictures that are whole. A DIB's header says
  that its colours are not all there, and the lengths of a PNG's chunks say the
  same; such a picture has no size (`chitra_ico_entry` answers 0), so the router
  passes over it. Cut off in its mask, or right before a PNG's `IEND`, a picture
  decodes and `chitra_image_seen_iend` is 0.
- **The hotspot is passed on as it is.** Nothing can check it, and it may lie
  outside the picture.

### Which picture the router takes

The largest by area that has a size, which is one whose header can be read and whose
bytes are not cut off; of two that size the deeper one; of two alike the first. The
size comes from the picture's own header, and for a
DIB through the parser that decodes it, so there is no second opinion about what
a header says. The budget is held against that picture's size, and refuses for 16
bytes: it does not go looking for one that would fit. **One call is one decode**:
when the chosen picture turns out to be damaged, that is the answer.

### The DIB in an icon is not a BMP file

One parser reads both, with a flag; these are the differences, and all of them.

- There is no file header, so the bits lie where the layout puts them.
- The height is the colours' and the mask's together: twice the picture's. An
  odd one is refused.
- **At 32 bpp `BI_RGB` the fourth byte is alpha.** [ADR 0011](0011-bmp-samples-mean-what-the-format-says.md)
  reads it as unused in a BMP file, because that is what Microsoft says of a
  file. Both decisions are the same one: a sample means what *its* format says.
  A BMP file stays opaque.
- **The mask** follows the colours: a bit for each pixel, rows padded to 4 bytes,
  set for transparent. It decides where the colours have no alpha: below 32 bpp,
  where declared channels (`BI_BITFIELDS`) name no alpha, and where every alpha
  is 0, which is a writer that left the byte alone and not a picture that
  nobody can see: Windows decides the same way
  ([Raymond Chen](https://devblogs.microsoft.com/oldnewthing/20101021-00/?p=12483)).
  The colour under a set bit is kept. Windows XORs it with the screen, so that
  white there inverts what is below; RGBA has no word for that, but a consumer
  that draws pointers can still see it.
- **A mask that ends early**, with the file or where the next picture begins,
  leaves the rows it does not reach opaque, and `chitra_image_seen_iend` reports 0.
  ffmpeg writes such files: 46 bytes of mask for a 16 × 16 icon that has 64.
  ImageMagick refuses them at the end of a file, Chromium shows them as chitra
  does. Bytes behind such a mask that are no picture's are read as more of it, by
  both.
- Run-length colours are refused. An icon's `biCompression` is `BI_RGB` or, at 16
  and 32 bpp, `BI_BITFIELDS`, and where the mask began would depend on the stream.
  `BI_ALPHABITFIELDS`, four masks and not three, decodes as it does in a file.
- A PNG of any kind is taken, as ImageMagick and Chromium do, though Windows asks
  for 32-bit RGBA; and so is 24 bpp, which Windows does not take and ffmpeg writes.
- The header is a `BITMAPINFOHEADER`, or one that begins with it (52, 56, 108,
  124 bytes). The OS/2 ones (12 and 64) are refused. No real icon with one was
  found, and the one decoder here that reads them, Chromium, applies no mask.

## Where the references are, and where they differ

ImageMagick 7.1.2-39 and headless Chromium. They and chitra agree on 1, 4, 8, 24
and 32 bpp and on PNG. ImageMagick does not follow the format in these, and
Chromium decodes each of them as chitra does. The bytes are the smallest files
that show it, 1 × 1 unless said, from the DIB header on (the directory is 22
bytes of the usual kind):

| | bytes | the format | ImageMagick |
|---|---|---|---|
| 16 bpp | `28000000 01000000 02000000 0100 1000`, 24 zeros, `007c0000`, mask `00000000` | red | "insufficient image data": it asks for a palette of 65,536 colours |
| 32 bpp, no alpha | `28000000 01000000 02000000 0100 2000`, 24 zeros, `01020300`, mask `00000000` | 03 02 01, opaque | the same colour, alpha 0: it never reads the mask at 32 bpp |
| a longer header | `7c000000 01000000 02000000 0100 1800`, 108 zeros, `01020300`, mask `00000000` | 03 02 01, opaque | black: it takes the header's own bytes from 40 on for colours |
| from the top, 1 × 2 | `28000000 01000000 fcffffff 0100 1800`, 24 zeros, `01020300 04050600`, masks | two colours | "image dimension exceeds maximum" |

In the pixels of one picture Chromium differs from chitra in one thing: under
`BI_RGB` it takes the alpha mask of a V3, V4 or V5 header into account, and reads
the fourth byte as unused when that field is 0. Microsoft makes those fields valid
under `BI_BITFIELDS` only, which is how chitra has read them since 0.5.3.

About the directory and the file around the pictures there is more:

| | chitra | Chromium | ImageMagick |
|---|---|---|---|
| the size in bytes is too long, too short or 0 | not read | not read | not read for a DIB, but refused when it leads 100 bytes past the end of the file (20 pass); a PNG gets just those bytes |
| an entry points into the directory | it is refused, the others decode | the whole file is refused | the whole file is refused |
| an entry points past the end, or to no picture | the same | the others are shown | the whole file is refused |
| two entries point to one picture | the first has it | it is shown | both have it |
| the width and height in the directory | not read | **the image has them**: 1 × 1 over pictures of 16, 32 and 48 pixels is an image of 1 × 1 | not read |
| the file ends within the largest picture | the largest that is whole | that picture, as far as it goes | an error |
| a mask is short and another picture follows | the missing rows are opaque | the next picture's bytes are read as mask | the same as Chromium |

1,100 generated icons of 1 to 7 entries hold the first four rows to Chromium: sizes
that are wrong in every way, gaps between the pictures, and entries that point
anywhere. It refuses 69 of them, each with an entry that points into the directory,
and the other 1,031 are pixel for pixel what chitra gives, the colour under a
transparent pixel aside, which a canvas does not hand out.

## Consequences

- **Positive** — favicons, application icons and cursors decode, each picture on
  its own, with the limits and the memory rules the rest of chitra has.
- **Positive** — no output, code or refusal of the four formats moved.
- **Negative** — `chitra_image_decode` and its budgeted forms now decode files that
  they refused. A consumer that must not take icons has to say so: see the
  CHANGELOG's list for what each of them does.
- **Negative** — three more frozen names and a code, and a rule for which of
  several pictures is *the* picture.
- **Negative** — of two entries that name one picture on purpose, to save room, the
  second is refused. The picture is there under the first; what is lost is a second
  hotspot. No such file was found.
- **Neutral** — an animated cursor (`.ani`, a RIFF file) is another format and not
  read. Writing `.ico` is an encoder's work, selah's.

## Alternatives considered

- **Leave the container to a consumer** ("split it and call the decoders"). It
  needs a public entry for a DIB without a file header, with the mask and the
  alpha rule: most of this, and every consumer writing the untrusted part.
- **The first picture, as with GIF.** In three of the seven real files with
  several pictures the first is not the largest, and in two of them it is 16 × 16.
- **Choose by the directory's size and depth**, as Rust's `image` does. It is the
  wrong picture wherever the directory is wrong, and depth before size.
- **Believe the directory's size field**, and refuse an entry that lies over an
  earlier picture by it. It was written so first. One byte too much in an entry's
  size then lost the next picture, and an icon of 16, 32 and 48 pixels came out as
  its 16 × 16 without a word; a size of 0 or a byte past the end lost the picture
  itself. **As an upper bound** it would still lose what is too short, which Chromium
  shows, and ImageMagick where it is a DIB. No real file with a wrong size was found: the 18 icons and
  cursors at hand, 72 pictures, decode the same either way.
- **Take the next one when the chosen picture is damaged.** A search that decodes
  is work an attacker can order, and a damaged file would pass for a whole one.
- **Refuse a file whose directory has one bad entry.** ImageMagick does. A caller
  who wants all or nothing can ask `chitra_ico_entry` for every number.
