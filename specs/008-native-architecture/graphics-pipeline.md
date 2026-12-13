---
title: Graphics pipeline
status: validated
track: architecture
depends_on:
  - specs/008-native-architecture/protocol-v1.md
  - specs/008-native-architecture/session-core.md
  - specs/008-native-architecture/benchmark.md
affects:
  - internal/framebuffer/
  - internal/codec/
  - internal/encoder/
  - internal/stream/
  - protocol/
  - client/
  - client/occamy-web/src/protocol/
effort: large
created: 2026-10-29
updated: 2026-12-13
author: Changkun Ou
dispatched_task_id: null
---

# Graphics pipeline

## Design Problem

Turn backend damage into the smallest set of tiles each viewer can decode
quickly, in pure Go. That means choosing:

- the framebuffer format and tile size;
- how damage is tracked;
- how tiles are classified;
- which codecs to use, given that the server must stay `CGO_ENABLED=0`
  and clients are browsers and a Go core under Swift;
- how quality adapts per viewer.

## Context

- Pure-Go encoders without cgo, as surveyed on 2026-10-30:
  - the standard library's `image/png`, `image/jpeg` (rewritten in Go
    1.26) and `compress/flate` (faster in Go 1.27, which speeds up PNG
    too);
  - `github.com/klauspost/compress` for flate and zstd;
  - `github.com/deepteams/webp` and `github.com/gen2brain/vpx/webp`,
    lossless and lossy WebP encoders with SIMD;
  - `github.com/gen2brain/jpegn`, JPEG with SIMD;
  - `github.com/zeebo/xxh3` for hashing: xxh3-64 for scroll detection's
    row hashes, xxh3-128 for the tile cache.

  Their speed figures are the projects' own, several measured against
  the older standard library, so the measurement compares them on Go
  1.27. The WebP encoders and jpegn are months old. libwebp and
  libjpeg-turbo would bring cgo back.
- Browsers decode PNG, JPEG and WebP natively (`createImageBitmap`, in a
  Worker), and inflate with `DecompressionStream('deflate-raw')` (Chrome
  103, Firefox 113, Safari 16.4). No engine ships a native zstd decoder,
  and Chrome has no brotli one, so zstd on the wire needs a decoder in
  the client.
- libguac's approach, for reference: a 64-pixel heat map on each surface
  picks lossy encoding for frequently updated regions and PNG otherwise.
- Backends: VNC delivers rectangles, already decoded, plus CopyRect. The
  guacd bridge delivers decoded image streams plus `copy` operations.
  Both write into the framebuffer that [session-core](session-core.md)
  owns.
- The measurement of 2026-10-30 compared these encoders on frames
  recorded from the bench desktop:
  [docs/benchmarks/codecs.md](../../docs/benchmarks/codecs.md).

## Proposed shape

- **Framebuffer:** RGBA pixels, one buffer per session, tiles of 64×64
  with a version each. A change gives the tiles it touches a new version
  from one counter for the screen, so a viewer's dirty tiles are those
  above the versions it last sent, and the tiles changed since an input
  are those above the counter's value when the input was applied. A
  CopyRect from the backend is forwarded as
  `copy-rect` when every viewer's last frame contains the source region;
  otherwise it degrades to damage.
- **Classification per tile: content picks the codec, motion picks the
  quality.** Count distinct colours with an early exit: at the 257th, or
  at the 17th for a moving tile, which goes lossy past 16. Up to 16 colours
  (text, UI, flat gradients) the tile is always lossless. From 17 to 256
  (antialiased text, smooth gradients) it is lossless while still and
  lossy while it moves. Above 256 it is photographic and lossy. A lossy
  tile's quality is set by its motion (a heat counter decayed per
  second) and the viewer's link: low while it moves, high once it
  stops. guacd 1.6 chooses PNG or JPEG by timing alone
  (`src/libguac/display-worker.c`), so the same photograph cost 0.4 to
  2.2 MiB between runs of the baseline's G6.
- **Lossy rectangles:** a frame's adjacent lossy tiles are encoded
  together as one rectangle, a run of tiles along a row, so that the
  lossy format's headers are paid once per rectangle. Tiles stay 64
  pixels for damage and classification. (The Codecs task merges runs
  along rows only; blocks are not built, see its notes.)
- **Refinement (build to lossless):** when a region stops changing for a
  short delay, it is resent at its final quality: exact for tiles of up
  to 256 colours, so text and UI always end up exact, and a high lossy quality
  for photographic tiles, set by a perceptual score (SSIM against the
  framebuffer) rather than bit-exactness, which would cost PNG's size.
  (Built 2026-10-31, after 300 ms still by default, in background frames
  that give way to input: see Implementation notes: Refinement.)
- **Scroll and move detection:** the framebuffer keeps a hash per row of
  each tile column. When a large region changes, the encoder looks for a
  vertical or horizontal offset at which most row hashes match the
  previous frame, and sends `copy-rect` for the matched part and tiles
  for the exposed strip only. The baseline's G3 sends 71 KiB a frame
  over VNC and 516 KiB over RDP for a one-line scroll; the target is
  7.1 and 52 KiB. Backend CopyRect is used directly when it exists.
  (Built 2026-10-31 for vertical offsets, with the hashes kept per
  viewer against what its client shows rather than by the framebuffer,
  and backend CopyRect not yet forwarded: see Implementation notes:
  Scroll detection.)
- **Client tile cache:** the server mirrors a bounded LRU of tiles that
  each client holds, keyed by a content hash (xxh3). A tile whose
  content the client already has is sent as a `tile` with the `cached`
  codec and the slot number, a few bytes instead of the pixels.
  Repeated content (toolbars, desktop backgrounds, a window moved back)
  then costs nothing to resend. (Built 2026-10-31 with xxh3-128 under
  a secret seed for each viewer and 1024 slots by default, storing only tiles sent alone and exact: see
  Implementation notes: Tile cache.)
- **Adaptive quality per viewer:** the lossy quality and the frame
  interval follow each viewer's frame-ack round trips and decode times
  (additive increase, multiplicative decrease), as
  [session-core](session-core.md) describes under Input to display. Only
  the visible viewport is encoded.
- **Encode cache:** keyed by (tile, version, codec, quality), shared by all
  viewers at the same quality (see session-core pacing). (Built
  2026-10-31, keyed by the viewers' codecs, the tile, its version and
  its motion, and a run of lossy tiles by its tiles' versions, its
  quality and its lowest: see Implementation notes: Encode cache and
  workers.)
- **Parallelism:** encode the tiles of one frame across a worker pool
  sized to `GOMAXPROCS`, bounded per session so one busy session cannot
  starve others. (Built 2026-10-31 with two workers a session, or half
  the cores below four, which encode a frame's rows after the writer's
  once the writer has a tile to encode: more cost CPU and sent text no
  sooner. See Implementation notes: Encode cache and workers.)

## Options

### Lossless codec

- **A. Palette or raw pixels plus `deflate-raw` (chosen; decision 7).**
  The tile becomes a palette with indexed pixels (≤256 colours), or raw
  pixels otherwise, deflated at a fast level.
  - Pros: `compress/flate` on the server; native `DecompressionStream` in
    browsers; trivial in the Go client core; text and UI compress very
    well.
  - Cons: worse than PNG filters on gradients; needs a small custom
    container format.
- **B. PNG.**
  - Pros: universal decoding.
  - Cons: `image/png` encoding is slow compared with A at equal
    compression; each tile pays header and CRC overhead.
- **C. QOI.**
  - Pros: very fast to encode and decode.
  - Cons: no native browser decoder (needs about 100 lines of JS or WASM);
    compresses UI content less well than palette plus deflate.
- **D. Lossless WebP (VP8L).**
  - Pros: browsers decode it natively; smaller than PNG on screen
    content, by the encoders' own figures.
  - Cons: the pure-Go encoders are young; encoding costs more than
    palette plus deflate.

### Lossy codec

- **A. JPEG via `image/jpeg` (the fallback, from `gen2brain/jpegn`;
  decision 10).** Native decoding everywhere. Quality is adjustable per
  viewer.
- **B. WebP lossy (chosen; decision 10).** Better quality per byte than
  JPEG, and decoded natively by browsers. Pure-Go encoders appeared in
  2026 (`deepteams/webp`, `gen2brain/vpx/webp`); the measurement compared
  them with JPEG (standard library and jpegn) for speed and size at
  equal SSIM.

### Pixel layout

- **A. RGBA (Go `image.RGBA`, browser `ImageData`; chosen, decision
  9).** No swizzle in the web client or in Go.
- **B. BGRX little-endian.** Matches the common RFB true-colour format and
  CoreGraphics' native order, so VNC and Swift avoid a swizzle.

### Video tier (after 1.0)

A video codec for high-motion regions with WebCodecs decoding.
`github.com/gen2brain/vpx/vp8` is a pure-Go VP8 encoder with inter
frames whose output libvpx decodes, and WebCodecs decodes VP8 in Chrome
and Firefox; Safari's support needs a runtime check. It has no rate
control and no published realtime speed, so it needs a benchmark before
it is a candidate. H.264 without cgo would mean OpenH264 loaded through
purego, downloaded by the user under Cisco's binary licence, or the
operating system's hardware encoders. Kept out of beta; protocol v1 reserves
codec IDs 0x80 to 0xFF for it.

## Decisions

Settled on 2026-10-30. Items 1 and 2 were the owner's calls.

1. **Codecs stay pure Go.** Palette or raw pixels with deflate, PNG
   where it wins, and JPEG, all encoded in Go. The video tier stays after
   1.0, so the G5 bytes target (about 5 KiB a frame) is expected to be
   missed, and it will be revised to what adaptive JPEG reaches, with the
   measurement as evidence. Latency and frame-rate targets stay.
   (Amended 2026-10-30 by the measurement: PNG wins only on still tiles
   of 17 to 256 colours with smooth gradients, by 3 % (2 % over that
   class, 3.28 bits a pixel against 3.35), and loses on all other
   content sent lossless, so occamyd does not send it in beta; the lossy
   codec is WebP with JPEG as the fallback, decision 10. The G5 proposal
   is in the implementation notes.)
2. **Quality adapts per viewer in beta,** as above, rather than a fixed
   quality per session: motion loses detail or rate before input loses
   responsiveness.
3. **Content picks the codec and motion picks the quality**, with
   refinement to exact pixels for low-colour tiles and to a perceptual
   quality for photographic ones. (Amended 2026-10-30: content and
   motion together pick the codec for tiles of 17 to 256 colours, which
   are lossless while still and lossy while they move. The motion scene
   has at most 256 colours in every tile, and sent lossless it costs 388
   KiB a frame against 26 KiB as lossy WebP at an SSIM of 0.989. Tiles
   of up to 16 colours are always lossless, where lossy is 5 to 10 times
   larger.) (Built 2026-10-31: a tile in motion goes at the pacer's
   lowest quality, a still photographic one at the lowest quality whose
   SSIM reaches 0.91 on each tile, and refinement raises what motion
   lowered; see Implementation notes: Refinement.) (Built 2026-11-03:
   to a client that agrees to the scaled codec, a lossy tile in motion
   also goes at half its width and height, and refinement sends it again
   at full size; see Implementation notes: Scaled motion.)
4. **Scroll and move detection and the client tile cache are in beta,**
   since G3 and G4's targets need them. (Built 2026-10-31: on the
   corpus the tile cache takes a window switched back and forth over
   the desktop to an eighth of the bytes, but saves nothing on G3 and
   G4's scenes, whose changed tiles go as `copy-rect` or hold content
   new each frame; see Implementation notes: Tile cache.)
5. **No server-side downscaling in beta.** Encoding only the visible
   viewport covers small screens; scaling can come later as a capability.
   (Amended 2026-11-03: this concerns fitting a session to a smaller
   screen, which stays out of beta. Tiles in motion are scaled down to
   save bytes, as the scaled codec (codec 7), a capability as this
   foresaw; see Implementation notes: Scaled motion.)
6. **The lossless codec, the tile size and the pixel layout** (questions
   1 to 3 below) are decided by the first task's measurement on recorded
   frames from the bench desktop's scenes, not in advance. Lossless and
   lossy WebP join that measurement (added 2026-10-30), since pure-Go
   encoders for them now exist; any of them keeps decision 1. (Done
   2026-10-30: the answers are decisions 7 to 10, from
   [docs/benchmarks/codecs.md](../../docs/benchmarks/codecs.md).)
7. **Lossless is palette or raw pixels with deflate** (option A), with
   `compress/flate` at level 1, as codec 2 (`deflate`). On the tiles the
   pipeline sends lossless it is 40 to 48 % of PNG's size on
   the desktop, the bitmap terminal and the dragged window, and 5 to 10
   % smaller on antialiased text, at two fifths to all of PNG's encode
   time, with 12 bytes for a solid tile against 88. Level 6 saves 3 to 6
   % for 30 % more time. Lossless WebP is 27 to 35 % smaller on
   antialiased text but takes 38 to 95 ms a frame where A takes about 4,
   so it is left for refinement, after its own measurement; QOI's output
   is 1.4 to 3.9 times the size of A's.
8. **Tiles are 64 pixels, and lossy tiles are merged into rectangles.**
   At 64 a key costs 0.1 to 1.7 KiB against 0.2 to 2.9 at 128, a
   scrolled line after a copy 4.6 KiB against 8.7 (G3's target is 7.1),
   and the browser page sends 6 % of its area lossy against 42 %. Full
   frames cost more at 64: 1.5 to 2.2 times the bytes on the desktop,
   the terminals, the browser and the drag (the desktop 15.1 KiB against
   6.9), and 1.06 to 1.3 times on the scroll, the photograph and the
   plasma. That cost is lossless, since every tile carries its own
   palette and starts deflate afresh, and merging lossy tiles does not
   recover it; 64 is chosen for damage, which a session mostly sends.
   Merging is still worth it for lossy tiles, whose headers are paid per
   tile, about 650 bytes a JPEG: the motion scene at JPEG quality 30
   takes 137 KiB as tiles and 33 KiB as rows of tiles. The `tile`
   message already carries any size up to the maximum texture size.
9. **Pixels are RGBA** (option A), in the framebuffer, in raw codec 1
   and in what the `stream.Encoder` interface takes. x11vnc sends RGBX
   when asked, the Go encoders take `image.RGBA`, browsers' `ImageData`
   is RGBA, and a swizzle would cost 3.3 µs a 64-pixel tile. The native
   VNC backend asks for this order and makes the padding opaque alpha. A
   native RDP backend would receive blue-first bitmaps and swizzle as it
   draws, once per changed pixel rather than per encode; that is for its
   design to weigh, not a reason to change the layout.
10. **Lossy tiles are WebP from `gen2brain/vpx/webp` at method 0** on one
    goroutine, as codec 5, and JPEG from `gen2brain/jpegn` (baseline,
    4:2:0) as codec 4 for a viewer that lists JPEG but not WebP. At
    equal SSIM WebP takes 0.35 to 0.54 of JPEG's bytes on 64-pixel tiles
    (110 against 233 KiB for the photograph at 0.90) and 0.65 on
    128-pixel ones, with 53 bytes of fixed cost a tile against 656. At
    that SSIM it takes about twice `image/jpeg`'s encode time (1.9 to 2.1
    times) and 6.5 to 7 times jpegn's: 18 ms of one core for the
    photograph's full screen at 0.90, against 9.2 and 2.7. `jpegn` writes
    the same quality as `image/jpeg` within 5 % of its bytes in a third
    of the time. What would flip this: CPU becoming the server's limit
    before bandwidth, or browsers' WebP decoding proving slower than
    JPEG on low-end clients, which the measurement did not cover.

## Open Questions

1. ~~Lossless codec A, B or C? Benchmark A against B on a corpus of
   recorded VNC frames (desktop, terminal, browser, photo) before
   deciding.~~ Answered 2026-10-30: A, palette or raw pixels with
   deflate at level 1 (decision 7).
2. ~~Tile size 64 or 128? Smaller tiles mean finer damage but more
   per-tile overhead.~~ Answered 2026-10-30: 64, with adjacent lossy
   tiles encoded as one rectangle (decision 8).
3. ~~Pixel layout A or B? The swizzle happens once per decoded tile in
   one place either way.~~ Answered 2026-10-30: A, RGBA (decision 9).

## Task Breakdown

| Task | Delivers | Needs |
|------|----------|-------|
| Framebuffer | `internal/framebuffer`: RGBA pixels in square tiles, versions from one counter, a lock per row of tiles, drawing and CopyRect for backends, tile reads and a change signal for writers; the tile size is a parameter | — |
| Measurement (done 2026-10-30) | A corpus of frames recorded from the bench desktop's scenes (desktop, two terminals, browser, photograph, drag, scroll, motion), and benchmarks on Go 1.27 that settle questions 1 to 3 and the lossy codec: palette or raw pixels with deflate, PNG, QOI, lossless WebP, JPEG (standard library and gen2brain/jpegn) and lossy WebP, scored for size, encode and decode time and SSIM; results in [docs/benchmarks/codecs.md](../../docs/benchmarks/codecs.md) | — |
| Codecs (done 2026-10-30) | `internal/encoder`, an implementation of `stream.Encoder`: classification by colour count (up to 16, 17 to 256, above 256); the palette or raw container with `compress/flate` at level 1 as `deflate` (2); raw RGBA (1); lossy WebP from gen2brain/vpx/webp at method 0 (5), and JPEG from gen2brain/jpegn (4) for viewers that list JPEG but not WebP; adjacent lossy tiles of a frame encoded as one rectangle. Fixes the deflate container, including alpha for cursors, in [docs/protocol.md](../../docs/protocol.md), which marked it provisional. Adds vpx and jpegn to occamyd's `go.mod`, with the Go 1.26.4 they need, and their licence and PATENTS notices to the image's `licenses/` | Measurement |
| Refinement (done 2026-10-31) | Motion heat per tile, and refinement after a still delay: exact for tiles of up to 256 colours, which go lossy while they move if they have more than 16, and a quality chosen by SSIM for photographic ones; gives `stream.Encoder` the tile's motion. Built with SSIM 0.91 on each tile and background frames paced by `pacer.Background`; the plasma takes 13.8 KiB a frame against 392.4 while it moves, and the photograph 121.8 KiB against 150.8, under G6's 139 ([notes](#implementation-notes-refinement)) | Codecs |
| Scroll detection (done 2026-10-31) | Row hashes per tile column (xxh3-64), the offset search, and `copy-rect` with tiles for the exposed strip. Built per viewer against a shadow of what its client shows, vertical offsets only, verified pixel for pixel; the corpus's scroll takes 5.0 KiB a frame against 58.5 ([notes](#implementation-notes-scroll-detection)) | Framebuffer |
| Tile cache (done 2026-10-31) | Content hashes (xxh3-128 from zeebo/xxh3, under a secret seed for each viewer), the server's mirror of each client's cache, and the `cached` codec. Built with 1024 slots by default in occamyd, the Go client and the web client's protocol core, storing tiles sent alone and exact; a window switched back and forth over the desktop takes 9.4 KiB a frame against 79.7, and the mirror 70 KiB a viewer ([notes](#implementation-notes-tile-cache)) | Codecs, protocol v1 Messages |
| Encode cache and workers (done 2026-10-31) | Encoded tiles cached by tile, version, codec and quality and shared by viewers; a worker pool bounded per session. Built with a cache of 32 MiB a session, keyed by the viewers' codecs, the tile, its version and motion, and for runs of lossy tiles their versions, quality and lowest; two workers a session that a writer wakes once it has a tile to encode, and `encoder.Encoder.Still` galloping from where the session's last search ended. A photograph shown once reaches a viewer in 44 ms against 96, and four viewers take 163 ms of CPU for it against 374; one viewer pays 9 to 21 % more CPU on the scenes that encode, the browser page shown once excepted, and occamyd always runs the cache and two workers, with no switch yet ([notes](#implementation-notes-encode-cache-and-workers)) | Codecs |

## Affects

New `internal/framebuffer`, `internal/codec` and `internal/encoder`.
Fixes the provisional codec layouts of [protocol-v1](protocol-v1.md)
(raw's channel order, the deflate container, whether WebP is sent) and
the decoders in [client-core](client-core.md) and
[009](../009-react-web-client.md). The measurement fixed raw's order as
RGBA and chose WebP for lossy tiles; the Codecs task fixed the deflate
container in [docs/protocol.md](../../docs/protocol.md#the-deflate-container),
with golden payloads of every codec in
`protocol/testdata/codecs.json`.

## Implementation notes: measurement

Done on 2026-10-30. The results, the method and the full tables are in
[docs/benchmarks/codecs.md](../../docs/benchmarks/codecs.md).

**What was built.**

- `bench/internal/rfb`, the RFB 3.8 client that `bench/vncprobe` used,
  shared, with a choice of RGBX or BGRX and the cursor pseudo-encoding,
  so that x11vnc does not paint the cursor into frames.
- `bench/vnccapture` and `make corpus`, which start the bench desktop
  image with dillo and xterm added, drive each scene over VNC, and save
  13 frames at 1024×768 as PNG to `bench/testdata/corpus` (2.5 MiB):
  desktop, terminal (bitmap font), terminal-aa (antialiased font),
  browser (a documentation page in dillo), photo, three consecutive
  updates each of drag and scroll, and two of motion. A sequence's frames
  are held in memory until it ends, so they are consecutive updates.
- `bench/codecs`, a Go module of its own: tile classification, the
  palette container, QOI, SSIM and the candidates, with unit tests, and
  the measurement behind the `measure` build tag, which `make codecs`
  runs and which writes `codecs.json`, `codecs-tables.md` and
  `codecs-load.log`, the host's load average every 30 seconds. CI's go
  job vets it with the tag and runs its tests.

**Decisions** are 7 to 10 above, with decision 3 amended for moving
tiles of 17 to 256 colours.

**Deviations from the task.**

- The corpus has three scenes more than planned: antialiased text,
  because xterm's bitmap font and the browser are not the same content
  class; the drag; and the motion, which turned out to decide decision
  3's amendment.
- QOI and `klauspost/compress` (flate and zstd) were measured alongside,
  and the lossy codecs were also measured on whole frames and rows of
  tiles, which is what decided the tile size.
- `bench/codecs` has its own `go.mod` (module
  `changkun.de/x/occamy/bench/codecs`, with a `replace` of the root to
  `../..`, so it still imports `internal/framebuffer`). Its dependencies
  (`deepteams/webp`, `gen2brain/jpegn`, `gen2brain/vpx`,
  `klauspost/compress`) are pure Go, and gen2brain's need Go 1.26.4, so
  occamyd's `go.mod` keeps its Go version and gains nothing until the
  Codecs task links vpx and jpegn. The first version of this work bumped
  the root module instead; review moved it out, since every builder of
  occamyd would have needed the newer Go and its image build fetched
  about 54 MB it never linked.

**Surprises.**

- Colour count alone sends the motion scene lossless at 388 KiB a frame,
  eight times guacd's baseline, because its plasma draws from 256
  colours.
- A JPEG's tables cost about 650 bytes a tile, so lossy tiles are
  merged into rectangles. Full frames still cost 1.5 to 2.2 times as much
  at 64 as at 128 on most screen content, from the per-tile palette
  and deflate context; the first version of these notes put that on the
  lossy headers, which review corrected.
- Lossless WebP from `gen2brain/vpx` at method 0 is unusable on
  gradients (168 KiB for the desktop against 19 at method 4), and
  `deepteams/webp`'s method 4 is worse than its method 0 at equal SSIM.
- x11vnc sends red-first pixels on request, identical to its own
  blue-first ones, so BGRX saves VNC nothing.

**Follow-ups.**

- `stream.Encoder` takes pixels, size and quality only. Decision 3's
  amendment needs the tile's motion as well, or a quality that already
  encodes it; the Refinement task adds it. (Done 2026-10-31: `Tile`
  takes `moving`.)
- The measured container stores palette entries and raw pixels as RGB
  without alpha, while cursors use the same codecs with straight alpha.
  The Codecs task fixes the container in docs/protocol.md with a form
  for alpha. (Done: forms 2 and 3.)
- The Codecs task ships the licence and PATENTS notices of
  `gen2brain/vpx` and `gen2brain/jpegn` in the image's `licenses/`, as
  docker/Dockerfile does for Guacamole's. (Done.)
- Decision 9 assumes VNC and the guacd bridge as sources. A native RDP
  backend receives blue-first bitmaps; its design should measure the
  swizzle on drawing before it asks for another layout.
- Encoding a full frame's adjacent lossless tiles together, where their
  union keeps to 256 colours, could recover part of what 64-pixel tiles
  cost on full frames; not measured.
- Lossless WebP for refining still antialiased text, and the vp8 video
  tier, each need a measurement of their own.
- Browsers' decode times (WebP, JPEG, and inflating plus expanding the
  palette in JavaScript) are not measured; the Go client's are.
- Classification takes 6 to 14 µs a 64-pixel tile, 1.2 to 2.7 ms a full
  frame on one core, as much as encoding simple content; it should run
  once per tile version and be shared by viewers, like encoded tiles.
- SSIM was measured on luma only, so chroma subsampling's cost to
  coloured text is not in the scores.
- G4 needs move detection: without it, a drag update costs 12 KiB at 64
  pixels with WebP for its lossy tiles (36 with JPEG), against a target
  of 3.9.

**G5's bytes, a proposal.** [docs/benchmarks.md](../../docs/benchmarks.md#targets)
sets 4.9 KiB a frame for G5 over VNC, 10 times below guacd's 49, and
decision 1 expected it to be missed. Measured on the motion scene, the
best pure-Go result is lossy WebP at quality 30: 11 KiB a frame as one
image and 14 KiB as rows of tiles, at an SSIM of 0.989; JPEG from
`jpegn` at the same SSIM (quality 50) takes 32 and 38 KiB. The proposal
is to revise G5's bytes target
to 14 KiB a frame over both VNC and RDP, what rows of WebP tiles reach,
since occamyd's encoding of the same scene does not depend on the
backend. The targets table stays unchanged until the owner decides.
G6's 139 KiB stands at equal SSIM: on the photograph's 64-pixel tiles
JPEG at quality 70 scores 0.871 in 175 KiB, over the target, and WebP
reaches 0.871 at about quality 78 in about 75 KiB.

**Review fixes, 2026-10-30.** An independent review reproduced every
byte and SSIM and found the method sound; it led to these changes,
measured again on 2026-10-30 at 19:31 UTC (same bytes and SSIM; times
within 5 % for 95 % of the sums per codec and class, within 10 % for
98 %):

- `bench/codecs` became its own module, with `make codecs` and a CI
  step; occamyd's `go.mod` is master's again.
- PNG decoding expands the palette through a table instead of
  image/draw, which had cost more than the decoding; Go decodes A in a
  quarter to 95 % of PNG's time, depending on the colours.
- The damage figures use WebP, the chosen codec, and JPEG from jpegn
  beside it; the browser's key tile at 128 has 257 colours and goes
  lossy.
- Times are quoted at equal SSIM where bytes are: WebP takes about
  twice image/jpeg's encode time there, not 1.6 to 1.8 times, which
  holds only at equal settings.
- The raw layouts take turns going first, and the measurement logs the
  load average itself.
- Decisions 1, 7, 8, 9 and 10 and the G6 claim were corrected as above;
  docs/protocol.md says occamyd sends only `raw` until the Codecs task
  lands. (It has: docs/protocol.md now says what occamyd sends in each
  codec.)

## Implementation notes: Codecs

Done on 2026-10-30.

**What was built.**

- `internal/codec`, with the standard library only, so that a client
  decodes without linking the lossy encoders: raw pixels both ways; the
  palette, counted with an early exit at the 257th colour; and the
  deflate container, written at `compress/flate` level 1 with a
  compressor reused between tiles and read by `Inflater.Decode`, which
  inflates straight into the destination image, row by row, and refuses
  anything the protocol does not allow: a form other than 0 to 3, a
  container longer or shorter than the rectangle, an index beyond the
  palette, bytes after the DEFLATE stream. It inflates at most one byte
  past the rectangle's longest container, `max(1 + 4wh, 1026 + wh)`
  bytes (raw pixels with alpha, or 256 colours with alpha and a byte an
  index), and allocates nothing once warm. Three fuzzers (any payload,
  counting the bytes inflated; any payload against a plain decoder
  written from docs/protocol.md; round trips of any pixels) found
  nothing in 30 to 60 seconds each.
- `internal/encoder`, `stream.Encoder`'s implementation. `New` takes the
  codecs a viewer agreed to and picks deflate or else raw for lossless
  tiles, and WebP or else JPEG for lossy ones. `Tile` counts a tile's
  colours (`Classify`: up to 16, 17 to 256, more), encodes it lossless
  or reports it lossy; `Lossy` encodes a lossy tile, or a run of them,
  with `gen2brain/vpx/webp` at method 0 on one thread or `gen2brain/jpegn`
  at 4:2:0, opaque whatever its alpha; `Cursor` takes the cursor as an
  `image.RGBA` holds it, premultiplied, and encodes it exactly with
  straight alpha, converted as `color.NRGBAModel` converts.
- `internal/stream`: `Config.NewEncoder` gives each viewer its own
  encoder for the codecs it agreed to, internal/encoder's by default,
  and the server offers `webp`, `jpeg`, `deflate` and `raw` unless told
  otherwise. A graphical viewer that agrees to none of them is closed
  with `unsupported`. The writer merges a frame's lossy tiles into runs:
  consecutive dirty tiles in one row of tiles, at most
  `encoder.MaxRun` (16) of them, at most the client's texture size wide,
  and halved until the message fits the agreed message size. The
  lossless tile that ends a run is encoded once, kept, and sent as the
  next message, unless an input's effect takes the frame's turn first or
  a newer version of the tile was seen since. In an input's frame a run
  ends where a drawing operation does, so that the frame can end before
  one that would take it past its 16 KiB budget. The cursor goes in the
  viewer's codecs too. The debug log gives each frame's encode time.
- docs/protocol.md fixes the deflate container (forms 0 to 3: palette
  or raw, opaque or with alpha) and says what occamyd sends in each
  codec; its two container examples are checked by `go test ./protocol`.
  `protocol/testdata/codecs.json` holds 20 payloads, of each codec
  occamyd sends and each container form, with their pixels, three of
  them containers occamyd does not send but a receiver takes (one at the
  cap, padding bits set, a colour listed twice), and 21 deflate payloads
  a receiver refuses; `go test ./internal/encoder -run TestGoldenCodecs
  -update` writes it. Lossless vectors decode exactly.
  Lossy ones carry a floor on PSNR 3 dB under what the reference
  decoders reach (vpx's for WebP, which decodes as libwebp does, and
  `image/jpeg`), since decoders differ in rounding and in upsampling
  chroma.
- `go.mod` needs Go 1.26.4 and gains `gen2brain/vpx` v0.2.1 and
  `gen2brain/jpegn` v0.6.2, both pure Go: every package builds with
  `CGO_ENABLED=0` for the release's Linux, macOS and Windows on amd64
  and arm64, for Linux on 386, arm, ppc64le, riscv64 and s390x, for
  FreeBSD, and with `-tags noasm`. The image's `licenses/` carries
  vpx's COPYING, COPYING.webpkit and PATENTS, jpegn's LICENSE, and
  jpegli's BSD-3 notice from `third_party/jpegli`, since jpegn's adaptive
  quantisation and progressive scans are ported from jpegli;
  `THIRD_PARTY_LICENSES` now takes PATENTS files, Go's and
  golang.org/x's among them, and jpegli's notice after jpegn's once
  occamyd links jpegn. Since vpx v0.4.1, which takes VP8 tables from
  libvpx, the image's `licenses/` also carries vpx's COPYING.libvpx.

**Decisions.**

- **Rows, not blocks.** The writer sends tiles in index order, so a run
  along a row needs one tile of lookahead, while a block needs the rows
  below classified before the first is sent. Rows already reach the
  measurement's numbers (below); blocks would save a few headers more
  on large photographic areas.
- **At most 16 tiles a run,** 1024 pixels: rows of 16 were what the
  measurement measured, and the cap bounds the pixels a lossy encode
  takes at once (256 KiB) and the time a frame's first message waits.
- **Quality is the pacer's** (30 to 90, starting at 90) for both WebP
  and JPEG, though the two scales differ (WebP scores lower at 30 and
  70 and higher at 90). Choosing a quality by SSIM is the Refinement
  task's.
- **A viewer's order of preference is ignored**: the measurement ranks
  the codecs of each kind. A viewer with no lossy codec gets every tile
  lossless, photographic ones as deflate's raw form; one with no
  lossless codec gets every tile lossy. The cursor is deflate, else
  raw, else lossless WebP; a viewer that agrees only JPEG gets no
  cursor and draws its own pointer.
- **Tiles of 17 to 256 colours are lossless** until the Refinement task
  gives the encoder a tile's motion, so the motion scene costs 388 KiB
  a frame for now, as the measurement found. (Done 2026-10-31: they go
  lossy while they move, and the plasma takes 13.8 KiB a frame.)
- **Classification is per viewer**: each writer counts its tiles'
  colours. Sharing it, and the encoded tiles, is the Encode cache's.
  (Done 2026-10-31: a tile's encoding, and whether it goes lossy, is
  made once for the viewers that share a session's encode cache.)
- **`internal/codec` is a package of its own** rather than part of
  internal/encoder, so that `client/` imports the decoders without vpx
  and jpegn.

**Deviations from the task.**

- `stream.Encoder` changed shape. It was one `Encode(dst, pix, w, h,
  quality)` shared by every viewer, with raw as the default; it is now
  `Tile`, `Lossy` and `Cursor`, one encoder per viewer from
  `Config.NewEncoder`, since the codecs depend on what the viewer
  agreed and the encoder keeps buffers and compressors.
- Lossy tiles are merged along rows only, as above, not into blocks.
- CI's licence check (`go-licenses check`) covers `./...` instead of
  occamyd's main package: occamyd does not link `internal/stream` until
  it serves protocol v1, so vpx and jpegn are not yet in its binary or
  in the release archives' `THIRD_PARTY_LICENSES`, and a check of `.`
  would not see them. The image ships their notices already, copied from
  the module cache in the build stage. (The Sessions and Streams tasks,
  #111, serve protocol v1 with this encoder, so occamyd links them now,
  and `scripts/third-party-licenses.sh` lists them.)

**Measured encode times.**

One core (`GOMAXPROCS=1`), at quality 70, classification included:
the median of five passes over each frame, summed over a scene's frames
and divided by their number (`go test ./internal/encoder -run
TestCorpusTimes -corpus.runs 5`), on 2026-10-30 at 22:29 under a load
average of 9.8 over a minute (18 over five) on 18 cores. The
measurement ran under 5 to 9, and left classification out of its encode
times.

| Scene | KiB a frame: WebP rows · JPEG rows | ms a frame: WebP rows · WebP tiles · JPEG rows | Measurement, WebP tiles: KiB · ms |
|---|---|---|---|
| desktop | 15.1 · 15.1 | 3.0 · 2.8 · 3.0 | 15.1 · 1.4 |
| terminal | 17.4 · 17.4 | 2.7 · 2.8 · 2.6 | 17.4 · 1.5 |
| terminal-aa | 103.2 · 103.2 | 5.1 · 4.8 · 4.8 | 103.2 · 3.9 |
| browser | 138.8 · 144.2 | 7.1 · 7.1 · 5.8 | 140.1 · 6.1 |
| photo | 31.1 · 70.7 | 12.4 · 13.2 · 2.9 | 44.1 · 12.4 (rows: 31 · 9.8, jpegn 71 · 1.8) |
| drag | 22.0 · 30.0 | 4.5 · 5.0 · 3.1 | 24.5 · 3.7 |
| scroll | 55.4 · 55.4 | 4.4 · 4.5 · 4.6 | 55.4 · 3.6 |
| motion | 388.1 · 388.1 | 9.4 · 9.0 · 8.7 | 388.1 · 8.0 |

- The bytes are the measurement's: to the 0.1 KiB on lossless content,
  31.1 KiB against 31 for the photograph as rows of WebP, and 70.7
  against 71 as rows of JPEG. Rows take 29 % less than single tiles on
  the photograph and 10 % less on the drag; on the browser, whose 12
  lossy tiles are a small part of the frame, 1 % less.
- The times are the measurement's plus 0.8 to 2.6 ms a frame, about
  what classification cost it (1.2 to 2.7 ms a frame); the photograph
  as rows of WebP, 2.6 ms over, is more than its classification, which
  stops early, explains, and is not accounted for. Scenes without
  lossy tiles take the same time in every mode within 8 %, as they
  should.
- `BenchmarkFrame -cpu 1`, which times whole frames with their pixel
  copies, gives medians over five counts from 4 % below these to 24 %
  above (antialiased text). Seven runs earlier, under load averages of
  15 to 35, gave medians up to 30 % higher (the photograph as WebP
  rows: 16.0 ms), so these times are indicative; the bytes are exact.
- A viewer encodes on one core at most: a full-screen photograph
  changing 30 times a second would take 37 % of a core as WebP and 9 %
  as JPEG, and the plasma, lossless for now, 27 %.
- A viewer's warm encoder holds about 870 KiB (WebP and deflate, after
  a text tile, a photographic tile and a run of 16), and its writer
  about 0.5 MiB more of run buffers: 16 tiles' pixels and the run's
  assembled pixels.

**Surprises.**

- vpx unpremultiplies every pixel of an `image.RGBA`, with a division;
  tiles are opaque, so the encoder hands it the same pixels as an
  `image.NRGBA`, which it copies as they are.
- The photograph at the pacer's starting quality of 90 takes 151 KiB a
  frame as rows of WebP (175 as JPEG), over G6's 139; at 70 it takes 31.
  G6 depends on the quality the pacer settles at, or the one refinement
  picks.
- The first golden vectors' floors on PSNR were 10 dB too low: the
  tests decoded WebP with `golang.org/x/image/webp`, which reads VP8's
  limited-range colours as full-range, as the guacd bridge's
  conformance work found at the same time. They decode with vpx now,
  as the measurement did, so its scores stand.
- The measured container needed only its form byte widened for alpha:
  opaque tiles cost the same bytes as in the measurement.
- Two of the run's conditions, a gap in the dirty tiles and the end of
  a row, survived a mutation check against the first tests; the tests
  now cover both.
- An independent review found four bugs the tests missed, each with a
  regression test now that fails without its fix. The tile read ahead at
  the end of a lossy run went out as an input's effect, though the input
  had repainted it since. An input's frame carried a whole drawing
  operation past its budget when a run crossed into it (320 KiB raw
  against 16). Cursors arrive premultiplied and went out labelled
  straight, so guacd's white at half alpha drew grey. The documented cap
  on inflation, `1 + 4wh`, was wrong: a palette of 256 colours exceeds
  it, and so did occamyd's own container of a 1×64 edge tile of 64
  colours (258 bytes against 257). Framebuffer.Resize, which the review
  took for transparent black, was already opaque (`draw.Draw` with
  `image.Black`); a test pins it.
- A mutation check after the fixes killed 16 of 21 mutants. The five
  that survive change no output: the end-of-frame lookahead reset, the
  reset where an input's effect starts, and the version check each
  cover for the others (removing the version check with either reset
  fails a test); a run's check of the screen's bounds, beside its check
  of the tile's rectangle, matters only for a tile that a resize leaves
  in place, which the client draws again after the resize; and a
  container longer than the rectangle is refused by the next case when
  its own is removed.

**Follow-ups.**

- Refinement: `stream.Encoder` gains the tile's motion, `Tile` sends 17
  to 256 colours lossy while they move, and a still tile is resent
  exact, or at a quality chosen by SSIM. Lossless WebP for still
  antialiased text needs its measurement first. G6: the photograph at
  quality 90, where the pacer starts, takes 151 KiB a frame as rows of
  WebP against G6's 139; picking the quality by SSIM is how Refinement
  meets it. (Done 2026-10-31: 121.8 KiB at SSIM 0.91 on each tile.
  Lossless WebP is still unmeasured.)
- jpegn's repository does not carry the notice of jpegli, from which its
  adaptive quantisation (`adaptive.go`) and progressive scans are ported;
  occamy ships jpegli's notice itself, and asking jpegn to add it is the
  owner's.
- Tile cache: `cached` (6) is not in `encoder.Codecs()`. A cached tile
  is looked up before classification, and a run of lossy tiles is
  broken at a cached one. (Done 2026-10-31: `encoder.Codecs()` lists
  `cached` last, and the writer looks each tile up before it encodes
  it.)
- Encode cache and workers: classification and payloads keyed by tile,
  version, codec and quality, shared across viewers; a run's payload
  depends on which neighbours are dirty, so the cache holds single
  tiles, or runs keyed by their tiles' versions. Today a viewer encodes
  on its writer's goroutine, one core at most, with no bound per
  session. (Done 2026-10-31: tiles by their version, runs by their
  tiles' versions, and two workers a session.)
- client-core (#107, merged meanwhile): wiring these decoders in as
  `client`'s default `Options.Decoders` is a PR of its own, not this
  one, since it changes what a client with default options offers and
  links vpx into the public client package; client-core's follow-ups
  describe it. `codec.Inflater.Decode(dst *image.RGBA, payload)` and
  `codec.DecodeRaw` decode `deflate` and `raw` straight into a
  `SubImage` of the client's screen, one Inflater per decoding
  goroutine. `gen2brain/vpx/webp` decodes WebP as libwebp does (with
  `ToRGBA` for lossy images; lossless ones, cursors, come back as
  `image.NRGBA`), and `image/jpeg` decodes JPEG; `golang.org/x/image/webp`
  drawn as it is gets VP8's colour range wrong and fails the golden
  vectors. Before it decodes WebP or JPEG, the client checks the size
  the header claims against the rectangle (`DecodeConfig`, or vpx's
  `FrameSizeLimit`), as docs/protocol.md now requires and the tests'
  `decodeLossy` helpers do. A tile message may cover up to 16 tiles of
  a row. A cursor's pixels are straight alpha, so the client views them
  as `image.NRGBA`. Its tests run `protocol/testdata/codecs.json`.
- 009: inflate with `DecompressionStream('deflate-raw')`, read the
  container as docs/protocol.md describes, in a Worker, and decode WebP
  and JPEG with `createImageBitmap`; its tests run `codecs.json` too,
  exact for lossless vectors, above `min_psnr` for lossy ones, refusing
  every invalid one.
- Browsers' decode times are still unmeasured.

## Implementation notes: Scroll detection

**Status.** Built and measured on 2026-10-31, and revised the same day
after review: the search's cost is bounded after a copy is found, copies
keep track of lossy quality, and a copy is applied to the shadow only
once written. occamyd serves protocol v1 through `internal/stream` since
the Sessions and Streams tasks (#111), so every graphical viewer's
writer has it. `stream.Config.NoScroll` turns it off; occamyd does not
set it.

**What was built.**

- **The previous screen is each viewer's own.** A `copy-rect` copies the
  pixels a client already has, so each writer keeps a *shadow* of what
  its client shows (`internal/stream/scroll.go`). It holds:
  - the pixels of every tile the writer sent, taken when the tile's
    message is written;
  - every copy the writer sent, applied in the order the client applies
    them;
  - which tiles the client has drawn since the last resize, before which
    its screen is undefined;
  - the quality of each tile's pixels on the client: lossless, or the
    lowest lossy quality of the messages and copies that drew its rows;
  - each tile's row hashes, xxh3-64 from `zeebo/xxh3`, computed when a
    search first needs them and dropped when the tile is sent again.

  The shadow takes the buffers the tiles were read into and gives back
  its old ones, so no pixels are copied. Versions cannot stand in for
  it: the framebuffer holds only the current pixels, and in a scroll the
  source rows have changed as well. With a shadow, three cases need
  nothing of their own:
  - a viewer that skipped frames, on a slow link or by stalling;
  - a viewer that was hidden;
  - a viewer whose tiles outside its viewport are stale.
- **The search, once a frame** (`scroller.find`):
  - **Quick reject.** The frame's dirty tiles are split into runs down
    each tile column. Only runs of at least two tiles are searched, so a
    key, a caret or a button never reaches the hashing. The longest
    runs go first.
  - **Vote.** Every eighth row of a run, starting four rows in, is hashed and
    looked up in an open-addressing table of the shadow's row hashes for
    that column. Each row found votes for its distance. Three kinds of
    row do not vote: one that has not changed, one found at its own
    place, and one whose hash occurs twice in the column, such as a
    blank line. The offset with the most votes wins if it has at least
    two. A plurality is enough, because two panes in one column may
    scroll by different amounts and every offset is verified anyway.
  - **Verify.** `try` finds the longest span of the run's rows that equal
    the shadow's rows at that offset, pixel for pixel (`bytes.Equal`).
    It also finds the tiles the copy completes: those whose rows outside
    the span already equal what the client has, in a tile the client
    has drawn. A hash collision can cost a search but never a wrong
    pixel.
  - **Hint.** The offset of the last copy found is tried first in the
    next run, so a scroll of the whole screen votes once.
  - **Miss limit.** The search stops once it has searched three runs
    more without a copy than it found copies in: at most 2h+3 runs for
    h copies. Motion with no scroll costs three runs' hashing; a sidebar
    scrolling beside motion, five.
  - **Order.** Within a column, a copy must not read rows that an
    earlier copy wrote, in the order they are sent.
  - **Merge.** Copies of adjacent columns with the same rows and offset
    are merged into one `copy-rect`.
- **Emission** (`writer.sendFrame`):
  - The search runs before the first tile of the frame's order. It runs
    again when an input's effect takes the frame over.
  - Its copies go out before the tiles of the order they were found in.
    They are unpaced, as `frame-end` is, since each is 20 bytes.
  - A copy is written directly, not through the writer's `write`, which
    drops a message larger than the client takes and reports nothing. A
    copy the client would not take is neither sent nor applied to the
    shadow, and nor are the copies after it. No client allowed to
    connect refuses 20 bytes, so this guards the shadow rather than
    anything seen.
  - A tile a copy completes is marked sent at the version read during
    the search, if its pixels end up lossless or at least at the
    pacer's current quality. In an input's frame it is also marked as
    the input's effect. The frame skips such tiles, and a run of lossy
    tiles ends before one. A tile the copy draws right but at a lower
    quality stays dirty and is sent again, as it would be without the
    copy; the copy still goes, for the few bytes it costs.
  - In an input's frame, a copy that completed tiles carries the input's
    effect: the frame reports the input, and the copy's bytes count
    toward the frame's 16 KiB budget. A wheel whose effect is a copy
    alone is therefore resolved by it.
  - The debug log gives each frame's copies and search time.
- **Tests:**
  - **Detection** (`scroll_test.go`):
    - offsets of 1, 13, 63, 64, 65, 100 and 300 rows up, and of 1, 13,
      64 and 200 down;
    - partial widths;
    - repeated rows, as stripes, which must not vote;
    - a hash forced to collide (the first pixel only);
    - edge tiles smaller than 64;
    - resizes, and sources and destinations the client has not drawn;
    - copies that conflict within a column, and adjacent columns with
      the same rows but different offsets, which must not merge;
    - the bounds, counted as rows hashed, runs searched and offsets
      tried, against literal figures, including a sidebar that scrolls
      beside a new page;
    - the quality a copy leaves its tiles at, against the target;
    - a property test: 40 seeds of a scrolling sidebar and pane, after
      which the client must equal the server and the shadow the client.
  - **Through the writer** (`scroll_writer_test.go`), each compared
    exactly with the server's screen, and the shadow with the client's
    in every tile it holds lossless:
    - remote copies and repaints;
    - a client that stalled, was hidden, or has a viewport;
    - two viewers on links of different speeds;
    - a wheel, including one that arrives in the middle of a frame of
      motion;
    - a resize that keeps the grid;
    - a lossy run beside a copy, and the lossless tile read ahead after
      a lossy run, then scrolled;
    - a photograph sent at quality 30 and scrolled at 90, whose tiles
      are sent again, and one sent at 90 and scrolled at 30, which the
      copy completes;
    - a copy the client would not take, which neither goes nor moves
      the shadow;
    - a screen that scrolled again after its tiles were collected;
    - 8 seeds of random panes, copies, paints, resizes, hidden spells,
      viewports and stalls.
  - **The shadow against the wire** (`scroll_property_test.go`, from
    the review): random screens, scrolls by copy and by repaint,
    resizes, viewports, stalls, wheels and viewers joining, served to
    one to four viewers of random codecs over links of random rates.
    Every message is decoded into a model of the client as it is
    written, and each frame-end checks that the shadow is what the
    client shows (exactly where it holds a tile lossless), that each
    tile marked sent shows the server's pixels, and that copies stay on
    the screen and move vertically. CI runs it for 3 seconds;
    `OCCAMY_SCROLL_PROPERTY_BUDGET` runs it longer, and 150 seconds ran
    1,409 seeds and 137,888 frames, 47,007 of them with copies, without
    a failure.
  - **On the corpus** (`scroll_corpus_test.go`): the bytes, below, and
    the timing.
- **Mutation check.** 55 mutants: the review's 41, which include the
  first round's 24, rebuilt against this code, and 14 of the revision's
  (the miss bound, quality through copies, the dropped copy). The tests
  without the property test kill 53. Of the eight the first round's
  tests missed, they now kill six: three only the review's property
  test had killed (the lookahead's buffer lost, the shadow given the
  wrong buffers, columns of different offsets merged) and three nothing
  had (every row voting, apply marking a partly drawn tile defined, a
  copy outside an input marked as its effect). The two left survive 30
  seconds of the property test as well, and neither can draw a wrong
  pixel:
  - `try` also comparing the row below the screen's bottom edge, in the
    buffers' spare rows, on a screen whose height is not a multiple of
    the tile: this can only refuse a completion it should make, at the
    cost of a tile;
  - a resize during the search keeping the copies found before it, which
    copy rows of the old screen just before the resize makes the
    client's screen undefined.
- **Licences.** `go.mod` gains `zeebo/xxh3` v1.1.0 (BSD-2-Clause), which
  links `klauspost/cpuid/v2` (MIT) into amd64 builds. The image's
  `licenses/` carries both, copied from the module cache as vpx's and
  jpegn's are. `scripts/third-party-licenses.sh` now lists every
  release platform's architectures as well as its systems, so cpuid's
  licence reaches `THIRD_PARTY_LICENSES` whichever host runs it; since
  occamyd links `internal/stream`, both are listed there. xxh3 v1.2.0
  detects CPU features with `golang.org/x/sys/cpu` instead, so occamyd
  no longer links cpuid, and the image carries xxh3's licence alone.

**Measurements.** Results, method and load are in
[measurements/scroll.md](measurements/scroll.md). The
figures are medians, on one core of the bench host, under a load average
of 2.9 to 4.5:

| Scene | KiB a frame: without · with | encode ms a frame: without · with | search ms |
|---|---|---|---|
| scroll | 58.5 · **5.0** | 3.59 · **0.54** | 0.234 |
| scroll, skipping one | 58.6 · **5.0** | 3.62 · **0.53** | 0.233 |
| drag | 9.8 · 9.8 | 2.32 · 2.30 | 0.044 |
| motion | 393.8 · 393.8 | 8.35 · 8.62 | 0.068 |
| browser, whole | 143.0 · 143.0 | 6.97 · 6.82 | 0.062 |
| photo, whole | 31.3 · 31.3 | 10.96 · 11.21 | 0.065 |

- **Scroll.** Each update of the corpus's scrolled text is one copy and
  15 tiles. That is under G3's target of 7.1 KiB a frame, measured
  without the WebSocket's framing; G3 itself, measured end to end
  through occamyd, has not been run on protocol v1 yet. The revision
  after review left these bytes and tiles unchanged.
- **Other scenes** send the same bytes, and the search costs 0.6 to 1.9 %
  of their encode time.
- **The search alone** (`BenchmarkScrollFind`, after the revision,
  under a load average of 3.2 to 9.1) costs, at 1024×768, 1080p and 4K:
  - 39, 45 and 101 ns for a change of one tile;
  - 137 ns, 323 ns and 1.1 µs for a line across a row of tiles;
  - 58, 86 and 178 µs for a new page, given up after three runs, and
    57, 83 and 170 µs for flat motion;
  - 223 µs, 636 µs and 4.00 ms for a scroll of the whole screen;
  - 128, 187 and 385 µs for a sidebar that scrolls beside a new page,
    after five runs. Before the revision it searched every run and
    took 415 µs, 1.14 ms and 6.40 ms.

**Decisions.**

- **The shadow costs memory: 4·W·H bytes a viewer,** with 8 bytes a row
  of each tile column for the hashes, a buffer for one run's rows (a
  column's height in 64-pixel tiles) and a vote table for one column's
  hashes. Measured with the screen sent whole and scrolled once:

  | Screen | Pixels | Hashes | Run buffer | Vote table | A viewer |
  |---|---|---|---|---|---|
  | 1024×768 | 3.00 MiB | 96 KiB | 192 KiB | 24 KiB | 3.3 MiB |
  | 1920×1080 | 7.97 MiB | 255 KiB | 272 KiB | 48 KiB | 8.5 MiB |
  | 3840×2160 | 31.88 MiB | 1020 KiB | 544 KiB | 96 KiB | 33.5 MiB |

  The alternatives fail as follows:
  - Versions cannot locate moved content.
  - The frame last sent to everyone is wrong for a viewer that skipped
    it.
  - Recomputing what a client shows from its history would cost more
    than keeping it.
- **Vertical offsets only.** Row hashes find vertical moves cheaply.
  Horizontal ones would need column hashes, or a 2-D search per region,
  and the corpus has no horizontal scroll. The dragged window moves
  diagonally, so G4 is not helped.
- **Whole tile columns.** A copy spans whole tile columns. A column that
  straddles a pane's edge has pixels that do not move, so its tiles go
  as tiles, unless the part that does not move is uniform; a uniform
  part is the same at any offset and is rightly copied too.
- **Lossy pixels are copied as the client has them, and keep their
  quality.** The shadow holds the pixels that were encoded, while a
  client holds the decoder's approximation. A copy moves that
  approximation, which is what sending the same pixels lossy again would
  show at the same quality. The shadow records the quality each tile
  was drawn at, and a copy completes a tile only if the pixels it ends
  up with are lossless or at least at the pacer's quality now, so a copy
  never keeps a viewer at a quality the pacer has since raised. A
  photograph of 12 tiles sent at quality 30 and scrolled by 16 rows at
  90 (`TestScrollLossyQuality`):

  | | dB after the scroll | tiles | KiB |
  |---|---|---|---|
  | without detection | 39.8 | 12 | 147.9 |
  | with it, before the review | 34.9 | 1 | 8.9 |
  | with it, now | 39.8 | 12 | 147.9 |

  The same photograph sent at 90 and scrolled at 30 is completed by the
  copy: 39.1 dB from one copy and one tile in 0.7 KiB, against 34.6 dB
  in 13.6 KiB without detection.
- **The search reads whole runs.** It reads the run's tiles, not only
  the rows it samples, because `try` compares every row and the
  framebuffer hands out tiles. The reads are most of a miss's cost.

**Deviations from the task.**

- **Hashes are kept per viewer, not by the framebuffer** as Proposed
  shape describes. They must be hashes of what each client has, and
  hashing a run only when it is searched costs less than hashing every
  drawing operation.
- **Backend copies are not forwarded.** The framebuffer's `CopyRect`
  still records damage, so a VNC CopyRect or a guacd `copy` reaches the
  writer as changed tiles, and the search finds it again (the writer
  tests do both). Forwarding a backend's copy needs every viewer's
  shadow to hold its source, which the shadow now makes checkable.
- **Horizontal scrolls are not detected**, as above.

**Surprises.**

- **The miss limit can hide a scroll.** A scroll beside a larger area of
  new content goes as tiles: the new content's columns are searched
  first, either as longer runs or further left, and the frame gives up
  before reaching the scroll. A writer test found this when two paints
  split across frames by chance. The limit stays, since motion would
  otherwise hash every column of every frame.
- **The miss limit stopped applying after the first copy** (found in
  review). It counted misses only while no copy had been found, so a
  sidebar scrolling beside a new page or beside flat motion searched
  every run: 16 at 1024×768 and 60 at 4K, 6.4 ms a frame there. Driven
  through a writer at 1024×768 by the review's own test, which is not
  kept in the tree, the search was 31 % of a frame's encode time beside
  flat motion and 8 % beside a new page. With the limit raised by one
  run for each copy found, it is 8.7 % and 2.2 %. `BenchmarkScrollFind`
  keeps both sidebar scenes.
- **Copies kept lossy pixels after the pacer's quality rose** (found in
  review). A tile a copy completed was marked sent whatever quality its
  source was drawn at, so a photograph sent at quality 30 and scrolled
  at 90 stayed at 30: 34.9 dB against 39.8 without detection. The
  shadow now records each tile's quality, as above.
- **A dropped copy would have moved the shadow** (found in review). The
  writer's `write` drops a message larger than the client takes and
  returns no error, so a dropped copy would have been applied to the
  shadow and its tiles marked sent. No client allowed to connect
  refuses 20 bytes, so it never happened; copies are now written
  directly, and a test lowers the limit to check.
- **The first conflict check was too strict.** It compared each copy's
  whole reads and writes, and refused two copies of one column that the
  client applies safely one after the other. It now checks in the order
  the copies are sent.
- **The corpus harness's pacer cut frames under the race detector.** It
  measured a rate from acknowledgements that came at once, and could cut
  the first full frame, which left tiles undefined and no copy to find.
  The harness now never acknowledges, and fails if a frame leaves
  anything unsent. That check then failed on CI's first run: the test
  backend's first paint could land after the harness's first frame. The
  harness now waits for that paint.
- **Some mutants survived only because a flaky test killed them.** Before
  that test was fixed, it was killing them by chance. Those three
  mutants needed tests of their own:
  - a span that starts inside a tile the client has never drawn;
  - two coincidental rows that vote for two offsets;
  - a screen that moved between collection and search.
- **Two writer tests counted a scroll the writer read half drawn**
  (found on CI, 2026-10-31). Their test backend scrolled as VNC does,
  by a CopyRect and then a paint of the exposed rows, and the writer
  could read the screen between the two, or between two tiles of the
  paint. Its frame then showed the copy with some of the exposed rows'
  tiles, and the next the rest: `TestScrollWheel` found 3 of 5 tiles in
  the input's frame, and `TestScrollSkippedFrames` two copies where the
  client's last row of tiles was half updated. The copies were right
  for the screen the client had, and the client ended with the server's
  screen. Both tests now scroll in one paint, and `TestScrollTorn` reads
  scrolls half drawn on purpose, both ways, and checks that the client
  ends with the server's screen and copies go only by the scroll's
  offset.

**Follow-ups.**

- **Horizontal and 2-D moves**, for G4's dragged window.
- **Forward backend copies**, a VNC CopyRect or a guacd `copy`, as
  `copy-rect` when every viewer's shadow holds the source, which saves
  the search.
- **Refinement can read each tile's quality from the shadow.** A tile a
  copy completes may hold lossy pixels moved from elsewhere; the shadow
  records their quality, which a refinement pass can raise. (Done
  2026-10-31: refinement reads it, and pixels that reached the SSIM
  score are recorded as `final`, so that copies of them complete
  tiles.)
- **Share the shadow, or its hashes,** between viewers that are caught
  up, and with the Encode cache. Today each viewer keeps its own: 8.5
  MiB at 1080p and 33.5 MiB at 4K, above.
- **Search more cheaply:**
  - read only the sampled rows until an offset wins, to make a miss
    cheaper;
  - keep a scroll frame's 168 allocations (the copies' tile lists) in
    the scroller.
- **One copy per column when columns differ.** Copies of adjacent
  columns merge only when their rows and offset are equal. A scroll
  whose span ends at a different row in each column, because content
  differs, sends a copy per column.
- **A remote's update can reach a frame half drawn.** A backend draws
  an update in several calls, such as a VNC CopyRect and the rectangles
  it exposes, and the writer reads tiles as it goes, so a frame can
  carry part of an update and the next the rest: an input's frame then
  shows only part of its effect. A sink call that ends a remote's
  update, such as VNC's FramebufferUpdate or RDP's frame marker, would
  let the writer wait for the whole of it.
- **A frame the pacer cuts after a copy** shows the copied rows before
  the exposed strip's tiles. Tiles that a copy only partly covers show
  shifted rows above stale ones until the next frame. A frame without
  copies that is cut shows tearing of the same kind.

## Implementation notes: Refinement

**Status.** Built and measured on 2026-10-31. Every graphical viewer's
writer has it. `stream.Config.RefineDelay` sets the delay (300 ms by
default), and `stream.Config.NoRefine` turns refinement off, and motion
with it; occamyd sets neither. Nothing changes on the wire: a frame of
refinement is a frame of `tile` messages, which any v1 client takes.

**What was built.**

- **Heat per tile** (`internal/stream/refine.go`). The writer takes a
  snapshot of the versions at most once per `activeWindow` (100 ms).
  At each one, a tile that changed since the last gains one unless the
  change went out as an input's effect, and every heat halves each
  refine delay, or each 150 ms if the refine delay is shorter
  (`minHalfLife`). A tile at 2 or more is in motion: one that changes
  more often than the refine delay, after three snapshots in a row
  while they are less than about 0.7 refine delays apart. A tile that
  changes less often is not in motion and goes at its final quality:
  refinement would raise it between its changes anyway, so the two
  ranges do not overlap. The heat cools only while the writer is
  between frames: it takes no snapshot while it sends one, so content
  that changes in every snapshot is in motion however long the frames
  take. The writer adds up the time between frames since the last
  snapshot, before each frame of tiles or of refinement, and the next
  snapshot cools the heat by all of it, however many frames went
  meanwhile. The time a writer waits for acks counts as time between
  frames; it takes a snapshot every `activeWindow` meanwhile. An
  input's effect is never in motion, so typing and what a click redraws
  go at the pacer's quality, as before.

  The refine delay sets both ranges, and the snapshots, 100 ms apart at
  the least, bound how finely motion is told. At the default 300 ms the
  ranges meet without overlap. A refine delay under the 150 ms half-life
  makes content that changes between the refine delay and about 100 ms
  apart both in motion and refined between its changes; a long one
  keeps content that changes more often than it at the lowest quality
  for as long as it changes, a clock included. From the review's probe
  and `TestBlink`, a 64-pixel tile of a gradient changing for 8
  seconds:

  | RefineDelay | Change period | Changes | WebP (in motion) | Deflate (exact) |
  |---|---|---|---|---|
  | 50 ms | 33 ms | 241 | 230 | 11 |
  | 50 ms | 100 ms | 80 | 78 | 80 |
  | 50 ms | 150 ms | 54 | 30 | 54 |
  | 300 ms (default) | 100 ms | 80 | 78 | 2 |
  | 300 ms (default) | 530 ms | 16 | 0 | 16 |
  | 2 s | 1 s | 8 | 6 | 2 |
  | 2 s | 1.5 s | 6 | 3 | 3 |
- **Motion picks the quality, and content still picks the codec.**
  `stream.Encoder.Tile` takes the tile's motion, and a tile of 17 to 256
  colours goes lossy while it moves (`encoder.Many`). A run of lossy
  tiles ends where motion changes. Moving tiles go at the pacer's lowest
  quality (30), an input's effect at its quality now, and other still
  tiles through `Encoder.Still`.
- **`Encoder.Still`** encodes at the lowest quality, from the pacer's
  lowest to its current one, at which each tile of the run, decoded as a
  client decodes it, scores `encoder.StillSSIM` (0.91) or more. WebP is
  decoded with vpx and `ToRGBA`, JPEG with `image/jpeg`. The score is
  SSIM on BT.601 luma over 8×8 windows, as the codec measurement scored,
  computed with sliding column sums that allocate nothing once warm. It
  tries qualities 3 apart and the highest, starting where its last
  search ended, so most rows cost two encodes and two decodes. A run is
  scored tile by tile and must pass on its worst tile, not on the mean.
- **What the client has.** The writer records each tile's quality as the
  client drew it: the scroll shadow's `qual` when there is a shadow, its
  own record otherwise. It also records the tile's goal:
  - lossless for a tile of up to 256 colours;
  - `final` (254, just under lossless) for pixels whose SSIM reached the
    score, so that a copy of them completes a tile, as lossless pixels
    do;
  - a lossy quality above the pacer's, when the search ran out, for when
    the link allows;
  - unknown for a moving tile or an input's effect, which refinement
    looks at again. Where the search finds that the client has the
    pixels at the quality the score needs or above, as an input's effect
    at the pacer's quality usually is, they are `final` as they are, and
    nothing is sent.

  A copy carries the goal of the pixels it moves as it carries their
  quality: the tiles it lands in take the lowest goal of the tiles their
  rows come from. A copy of `final` pixels stays `final`, and one of
  pixels whose goal is unknown has none, so refinement raises it even
  where the tile's own goal was beyond the pacer's reach.
- **Refinement frames** (`writer.refinement`). A frame of refinement
  goes only when nothing is dirty, no input awaits its effect and no
  frame awaits an ack. It takes the tiles the client has, unchanged
  since, in its viewport, still for the delay and below their goal, and
  sends them one tile a message: exact if the tile has up to 256
  colours, through `Still` otherwise. Before each tile it gives way to a
  pending input, and after the first it tried, sent or not, to any
  change on the screen. `pacer.Background` admits the frame's bytes: the
  first message always, then up to what the link carries in the pacer's
  target delay (5 ms), or 16 KiB before a rate is known, while pacing
  allows. The message it turns away goes first in the next frame of
  refinement, as it was encoded, unless the tile or the pacer's quality
  changed. A frame of refinement is acked like any other, so the next
  waits for its ack, and a hidden viewer is refined nothing. An input
  that shows nothing, such as a key-up, holds refinement back only until
  the writer gives it up, `inputTimeout` (1 s) after it came: the writer
  wakes then.

**Measured.** On the codec measurement's frames, against the encoder as
it was before, from `go test ./internal/stream -run TestRefineCorpus`
(bytes, checked) and `-run TestRefineTimes -refine.runs 15` (one core,
the median of three runs under a load average of 8 to 13 on 18 cores).
The full tables and the method are in
[measurements/refinement.md](measurements/refinement.md).

| Scene | KiB a frame: before · after | encode ms a frame: before · after | refinement once still: KiB · messages |
|---|---|---|---|
| motion (G5) | 392.4 · 13.8 | 9.53 · 11.65 | 391.0 · 192, then exact |
| drag (G4) | 30.6 · 5.2 | 4.25 · 2.13 | 17.9 · 30 |
| scroll (G3) | 5.0 · 5.0 | 0.62 · 0.66 | none |
| photo, once (G6) | 150.8 · 121.8 | 21.99 · 66.68 | none |
| browser, once | 147.3 · 140.1 | 7.93 · 15.99 | none |
| terminal-aa, once | 103.5 · 103.5 | 4.62 · 5.12 | none |

- G6's photograph goes under its 139 KiB. G5's plasma takes 13.8 KiB a
  frame against a target of about 5, which decision 1 expected to miss
  without a video tier. The dragged window takes a sixth of what it did;
  moving it by copies, which needs horizontal moves, is scroll
  detection's follow-up.
- No tile ends under SSIM 0.91, or under what it scored before where
  that was lower: the photograph's and the dragged window's worst tiles
  score 0.910, against 0.939 and 0.956 at quality 90.
- The search costs three times an encode on the photograph, 66.7 ms of
  one core for the screen against 22.0. `BenchmarkStill -cpu 1` gives
  5.39 ms a row of 16 tiles against 1.75 at quality 90. vpx allocates
  each decode, 713 KB a row in garbage.
- Input: `TestRefineYieldsToInput` presses 40 keys while a screen of
  photograph is refined, in fake time. On N1 every key shows in 20.0 ms,
  as without refinement, with 56 tiles refined meanwhile. On N2 the
  median is 50.0 ms, as without, and the worst 50.9 against 50.0, with
  158 tiles refined. On a real writer a key can also wait for the encode
  of the one message under way: at most 2.6 ms of one core on the
  corpus.
- Memory: 13 bytes a tile in the writer, 14 without a scroll shadow (26
  KiB at 4K); a searching encoder holds 62 KiB more than one that only
  encodes for WebP, and 339 KiB more for JPEG.

**Decisions.**

- **SSIM 0.91 on each tile.** The photograph's rows reach it at quality
  87 (the median) in 121.5 KiB, under G6's 139. 0.92 takes 141.9, 0.90
  takes 110.9, and 0.95 is beyond quality 90 on 78 of the 192 tiles.
  Scored on a run's mean, 0.92 cost the bytes that 0.91 costs on each
  tile but left a tile at 0.909.
- **Quality steps of 3**, starting where the last search ended. Steps of
  10 took 150.6 KiB for the photograph, and the hint makes most searches
  two encodes.
- **Moving tiles at the pacer's lowest quality, and an input's effect at
  its current one.** Motion loses detail before input loses
  responsiveness (decision 2). An input's effect also skips the search,
  which would delay it, and is refined like motion.
- **One tile a message.** An input waits on the writer for one message
  of refinement at most, 2.6 ms of encoding on the corpus. A merged run
  would make it wait for 16.
- **A frame of refinement waits for the previous frame's ack** and for
  `pacer.Background`, so it never adds more to the link's queue than
  the pacer's target delay allows.

**Testing.** Unit tests of the heat, the candidates, the qualities and
the waiting (`refine_test.go`, `refine_corpus_test.go`); synctest rigs
for exact refinement with scroll detection on and off, a photograph
refined to the SSIM's quality, a photograph shown once, the viewport,
resizes, and input while refining on N1 and N2; the corpus against the
encoder as it was; in internal/encoder, `Still` from every starting
point and limit with WebP and JPEG, its fallbacks, and the scorer
against the measurement's summed-area SSIM, whole and in blocks, with a
fuzzer (`FuzzSSIMScore`, 30 seconds and 3.5 million inputs without a
failure). The scroll property test ran 120 seconds, 717 seeds and
70,878 frames, without a failure.

**Mutation check.** 36 mutants of the new code. The tests killed 31,
nine of them only after tests were added for them: motion from exactly
the threshold; a lossless tile with an unknown goal; refinement while an
input awaits its effect, or after a change mid-frame, or of a tile that
changed after it was chosen, or one message a frame; runs that mix
moving and still tiles; a lossy quality clamped to `final`; and the
scorer's empty blocks, whose NaN the comparison let through. Two
survivors were code that did nothing, now removed: a check that a tile
was ever sent, which its version already implies, and a reset of the
heat on an input's effect, which `warm` already does not count. Three
survived; the review found two of them reachable, and tests now kill
them:

- the goal reset of a tile a copy completes. A tile whose search ran
  out at 90 has goal 91; on a congested link a copy can complete it with
  pixels at 30, which without the reset would never be refined. The
  copy now carries the goal of the pixels it moves, and
  `TestCopyCarriesGoal` kills the reset's removal and a copy that takes
  the highest goal;
- `Still`'s fallback to lossless when an encode fails after one at
  another quality succeeded, which the encoders never do, since they
  fail on size alone. It survives;
- a frame of refinement ending at a change before its first message
  rather than after it. That was microseconds apart only when the first
  tile it tried was sent; tiles that send nothing are each a search of
  about 0.5 ms, and a change waited behind all of them. The frame now
  ends after the first tile it tried, and `TestRefineYieldsWithoutSending`
  kills the old condition.

**Review fixes.** An independent review of the pull request found the
following, each fixed with a test that fails without it (13 mutants of
the fixes, all killed):

- An input that showed nothing, such as a key-up after motion stopped,
  kept refinement waiting with no timer, so tiles stayed at 30 until the
  next change. The writer now wakes when the input times out
  (`TestRefineAfterSilentInput`).
- Heat halved each second of wall time, so a writer whose frames took a
  second, on a loaded host, at 4K or on a slow link, found no motion.
  It now cools only between frames (`TestMotionSlowWriter`).
- A tile changing every 0.3 to 1 s, a caret at 530 or 600 ms, was in
  motion and also refined between its changes, so it went lossy and then
  exact on each change. Heat now halves each refine delay, so it goes
  exact once a change (`TestBlink`).
- Refinement sent an input's photographic effect again at the quality
  the search found, below the pacer's quality it went at: 24 tiles and
  16,250 bytes, mean SSIM 0.9489 to 0.9202. The search's agreement now
  makes it `final` with nothing sent (`TestInputEffectNotResent`). On the
  corpus, the dragged window's refinement drops from 35 messages and
  18.9 KiB to 30 and 17.9: five moving tiles that reach the score at 30
  went again at 30.
- Tiles a copy completed from `final` pixels were searched again for
  nothing, 48 of them and about 25 ms of a core after a 32-pixel scroll
  at 512×512; see the copy's goal above (`TestCopyCarriesGoal`).
- `Still` called a rectangle smaller than SSIM's window, the 4-pixel
  bottom row of a 900-line screen, reached at whatever quality it went,
  so it stayed there; it is now not reached, and rises with the pacer
  (`TestStill`).
- The message `pacer.Background` turned away was searched again in the
  next frame; it is kept (`TestRefineKeepsTurnedAway`: 192 searches for
  192 tiles, against 203).

**Second review fixes.** A review of the fixes found the following,
each fixed with a test that fails without it (10 mutants of the fixes,
all killed, one only after `TestHeatCountsIdle` was added for it):

- Each frame's end restarted the heat's cooling, and the idle time
  before it was lost, so while anything else on the screen animated, a
  tile changing every 530 ms barely cooled and went lossy in 13 of 16
  changes at 30 and at 60 frames a second, and a 1 s clock in 3 and 5 of
  8. The writer now adds up the idle time before each frame, and the
  next snapshot cools by all of it: 0 of 16, and the clock 0 of 8 at
  30 frames a second (`TestBlink`,
  beside an animation at 30 and at 60 frames a second;
  `TestHeatCountsIdle`). Counted in full, idle time made a half-life of
  the 100 ms between snapshots too short for anything to reach motion,
  so a 50 ms refine delay found none; the half-life is now 150 ms at
  the least (`TestBlink` at 50 ms).
- A tile searched while congestion held the pacer below the quality the
  client had, as an input's effect at 72 searched at 46, took the
  client's quality as its goal, and was never refined once the link
  recovered. Its goal is now one above what the client has
  (`TestRefineAfterCongestion`).
- An input whose effect showed, but whose frame was cut short before
  any of it went, as when the viewer hid, and whose effect a new
  viewport left out, kept refinement waiting with no timer. The writer
  now gives such an input up `inputTimeout` after it came, and wakes
  then (`TestRefineAfterEffectLeftView`).
- The refine delay's range and the motion it finds were coupled without
  a word; the heat's description above now says how, with a table.
- A stream of inputs that show nothing, such as pointer moves at 20 Hz
  over an idle window, holds refinement back while it lasts and for
  `inputTimeout` after. That is bounded, and stays as it is.

**Surprises.**

- The first SSIM-chosen quality, 87 for the photograph, sat below the
  pacer's 90. The scroll shadow, which completes a tile only with pixels
  at the pacer's quality or above, then stopped completing tiles from
  copies of a still photograph. Pixels that reached the score are now
  recorded as `final`, above every quality the pacer sets.
- Motion at quality 30 would never be raised without refinement, so
  `NoRefine` now turns motion off too. The before-and-after harness
  found it: the dragged window cost the same with refinement off as on.
- Scored on a run's mean, the photograph shown once ended with a tile at
  0.909 under a score of 0.92. The search now scores each tile.
- The scroll property test's viewers take longer to settle on its
  slowest links, up to 15 seconds of its fake time, while their random
  screens are refined. It waits up to 60.

**Follow-ups.**

- **Refinement on a long round trip is slow**: about 30 to 50 seconds
  for a 1080p screen of photograph at 10 Mbit/s and 100 ms, since a
  frame of refinement waits for the last one's ack and takes the
  pacer's 5 ms of bytes.
- **A paused video can stay at 30** while something else on the screen
  animates, since refinement goes only when nothing is dirty; see the
  next item but one.
- **A pointer drag is an input's effect**, never motion, so a window the
  viewer drags goes at the pacer's quality, not its lowest. Telling a
  drag's motion from a click's effect needs the pointer's history.
- **Refinement waits while anything moves** anywhere on the screen,
  since it goes only when nothing is dirty: a clock or a spinner keeps
  the rest of the screen at its moving quality. Refining still tiles
  between the moving tiles' frames would fix that, paced as now.
- **The search costs CPU and garbage**: three times an encode for a
  still photographic run, on the writer's goroutine, and vpx's decodes.
  The Encode cache and workers task can share searched payloads between
  viewers and run them on its pool; decoding into a kept buffer needs
  vpx's decoder to take one. (Done 2026-10-31: a search is made once for
  the viewers that share it, on a worker when one gets there first, and
  starts where the session's last ended, galloping when that is far;
  the decodes still allocate.)
- **Lossless WebP for still antialiased text**, the refinement of
  exact tiles, still needs its measurement.

## Implementation notes: Tile cache

**Status.** Built and measured on 2026-10-31. occamyd offers the
`cached` codec and 1024 cache slots (`stream.DefaultCacheSlots`) to
every graphical viewer. `stream.Config.NoCache` offers neither, and
`Config.Capabilities.CacheSlots` another number of slots. The Go client
(`client.Options.CacheSlots` and `NoCache`) and the web client's
protocol core (`cacheSlots`) offer 1024 by default. A viewer that agrees
to the codec and to slots gets a mirror; any other is served as before.

**What was built.**

- **The wire** (`protocol`). A tile that names a slot covers at most
  4096 pixels (`protocol.MaxCachedPixels`), so a client's cache is
  bounded by its slots times 16 KiB. The Go and TypeScript decoders
  refuse a larger one as invalid, and new golden vectors pin it. No
  server had named a slot before, so no valid traffic became invalid.
  [docs/protocol.md](../../docs/protocol.md) now states the cache's
  rules.
- **The mirror** (`internal/stream/cache.go`). A slot's key is the
  xxh3-128 hash of its tile's pixels under the mirror's secret seed,
  with the tile's width and height, since the same bytes at two sizes
  are two tiles. The slots sit in an
  array, linked in the order of use, beside a map from key to slot. The
  slot to store in next is one never used, or the one used least
  recently.
- **Lookups and stores** (`encode.go`, `refine.go`). The writer hashes
  each tile it reads before encoding it, and sends it as `cached` if a
  slot holds its key. Otherwise it encodes the tile. A tile that goes
  alone and exact (raw, deflate or PNG) names the next slot in its
  message. The mirror records a store, and marks a slot drawn from as
  used, once the message is written: a message the pacer holds back
  changes nothing in it. A run of lossy tiles ends before a tile that a
  slot holds. Refinement looks up and stores as a frame does. A tile
  sent as `cached` is exact, so the writer records it as lossless for
  refinement and the scroll shadow.
- **Only single, exact tiles are stored.** A lossy tile's pixels are
  the client's decode, which the server does not have, and a run is
  more than 4096 pixels. So a slot holds pixels that the server's
  screen held, and a cached tile draws them exactly.
- **The clients** (`client/read.go`; `session.ts` in
  `client/occamy-web/src/protocol`). A tile that names a slot is stored
  in it as the message is read: a raw tile's pixels, or the tile's
  decode, whose pixels the slot shares once decoded. The Go client
  keeps a copy of a raw tile's pixels, sized to them: their message's
  buffer has room to spare, 18,432 bytes for the 16,407 of a 64×64
  tile, which would have made 18 MiB of 1024 slots rather than 16. The
  web core keeps the raw tile's message, an `ArrayBuffer` of its own,
  23 bytes over the pixels. The slot holds the tile
  whatever becomes of the frame, so a cached tile later in the same
  frame draws it, and so does one after a resize that dropped the frame.
  Slots survive resizes and hidden spells. A cached tile of an empty
  slot, or of one that holds another size, ends the session as invalid.
  Neither client chooses slots: it does what the messages say.
- **Agreement.** Both clients offer `cached` after raw, and agree to
  the fewer slots of theirs and the server's, as `protocol.Agree` does.

**Choices.**

- **1024 slots by default.** That is five screens of 1024×768 in
  64-pixel tiles, or two of 1080p: up to 16 MiB on the client and 70.4
  KiB of mirror a viewer. A window switched over the desktop needs two
  screens' worth.
- **Every tile is hashed.** The hash costs 0.53 µs a 64×64 tile, 31
  GB/s on one core, so 0.1 ms for the 192 tiles of 1024×768. Any test of
  whether a tile could hit would cost about as much as the hash.
- **xxh3-128 under a secret seed for each viewer.** The mirror trusts
  the hash: a collision would show the viewer the wrong tile until the
  tile next changed, and scroll detection and refinement would take
  those pixels as exact. 128 bits put an accidental collision out of
  reach, but not a crafted one: xxh3 is no cryptographic hash, and
  with its public default secret two 64×64 tiles that differ in two
  pixels share a hash after a search of under a second (the review of
  2026-10-31 built such a pair; `TestCacheKeySeeded` builds one). The
  remote host draws the pixels, so a program there could draw such a
  pair. Each mirror therefore draws a 64-bit seed from `crypto/rand`
  and keys with `xxh3.Hash128Seed`, from which xxh3 derives its secret.
  The threat model: the remote host chooses pixels, but never sees the
  seed or the occamyd→client leg, so it cannot learn the seed or test
  whether a pair collided, and a pair built for one seed is none for
  another. The seed costs nothing measurable: 0.56 µs a tile seeded or
  not (medians of ten interleaved runs, at a load of 15).
- **A store, or a use, counts once the message is written**, not once
  its frame is acknowledged, nor once the tile is looked up. The client
  stores as it reads, whatever becomes of the frame, and reads messages
  in order. A failed write ends the connection, and the cache with it.
  A message the pacer holds back reaches the client in no form, so the
  mirror records nothing of it: its tile is stored again in the next
  frame rather than drawn from a slot the client never filled, and a
  slot it would have drawn from is not made the one used last.

**Measurements** (on the codec measurement's corpus;
[measurements/tile-cache.md](measurements/tile-cache.md)
has the method and every scene):

| Scene | KiB a frame: without · with | cached tiles a frame | encode ms a frame: without · with |
|---|---|---|---|
| switch, browser | 79.7 · 9.4 | 186 | 6.20 · 1.61 |
| switch, terminal | 12.1 · 2.4 | 108 | 1.57 · 0.20 |
| switch, photo | 70.6 · 63.1 | 96 | 35.40 · 33.67 |
| motion (G5) | 13.8 · 4.3 | 192 | 11.44 · 0.32 |
| drag (G4), scroll (G3), photo once (G6) | the same | 0 | the same, within the runs' spread |
| browser, once | 140.1 · 139.2 | 26 | 16.49 · 15.28 |
| terminal-aa, once | 103.5 · 102.5 | 37 | 4.57 · 4.28 |

- A window switched back and forth over the desktop takes an eighth of
  the bytes once the cache holds both. On N2, the switched browser page
  reaches the client in 30.5 ms against 63.8 (encode, bytes at the
  link's rate, and its 25 ms one-way delay).
- The motion scene's gain is the corpus's: it shows two recorded frames
  of the plasma in turn, so every tile repeats. A real plasma never
  repeats, and its moving tiles are lossy, so the cache gives G5 nothing
  but costs it 0.1 ms a frame of hashes.
- No scene takes more bytes, and each ends with the client showing what
  it showed without the cache (`TestCacheCorpus`).

**Testing.**

- `TestTileCacheModel` runs the mirror against a plain model of a cache
  that replaces the slot used least recently, for one to 16 slots and
  20 seeds of 2000 steps: a lookup, and a store on a miss and now and
  then on a hit. Each lookup's slot and each slot chosen to store in
  must match the model's.
- `TestCacheConverges` sends a writer with four slots random screens of
  repeating tile patterns, with resizes and hidden spells, eight seeds
  of 40 frames. The test's client is a model of its own, written from
  the protocol rather than from the mirror. After every frame its
  screen is the server's, byte for byte, and the run must hit a slot,
  replace one, and draw a tile stored earlier in the same frame. The Go
  client's `TestCacheConverges` does the same with `stream.Serve` and
  the real client, four seeds of 30 steps.
- `TestCacheGolden` records `protocol/testdata/cache.json`: six frames
  that store and draw tiles in one frame and across frames, replace the
  slot used least recently, keep slots across resizes, and tell the
  same bytes at two sizes apart. The Go client and the web core replay
  it and check the SHA-256 of each screen.
- Unit tests of both clients: a slot drawn in the frame that stored it,
  including a tile still being decoded; a slot kept across a frame that
  a resize dropped; a slot stored again; and cached tiles of an empty
  slot, of another size and of the transposed size, which end the
  session.
- Tests of the writer (`cache_writer_test.go`): a run of lossy tiles
  that ends before a tile a slot holds; a run sent exact, stored only
  when it is one tile; the tile encoded ahead of a run, stored;
  refinement that draws a tile from a slot, and stores what it sends
  exact; a message of refinement that the pacer holds back, which
  stores nothing; and what the server offers and agrees to, with
  `NoCache`, with fewer slots, and to a client that offers the codec
  without slots or slots without the codec.
- `TestCacheHeldBack` sends frames whose pacer lets only their first
  message go. A tile held back from a frame goes stored in the next,
  not drawn from the slot it would have filled; and a cached tile held
  back does not make its slot the one used last, so the next store
  replaces it.
- `TestCacheKeySeeded` builds two 64×64 tiles that unseeded xxh3-128
  hashes alike, by the review's search: it checks that they collide
  unseeded, that a mirror keys them apart, and that two mirrors draw
  different seeds.
- The Go client's `TestCacheRawSlotSize`: a raw tile's slot holds no
  more than the tile's pixels. Both clients refuse as unsupported a
  graphical session whose only codec in common is `cached`, which
  draws only what another codec stored.
- The web core's interop test runs against `internal/stream` through
  `client/internal/webinterop`, and checks that the server sent cached
  tiles and the client drew them.
- The client's fuzzer gets a welcome with `cached` and four slots, and
  a seed of cached tiles: 60 seconds, 4.49 million inputs, no failure.
- The refinement and scroll tests' clients now keep a cache, so those
  tests run with it.

**Mutation check.** 42 mutants of the new code: 34 in Go (the mirror,
the writer, `Serve`'s agreement, the Go client and the protocol's
rule) and 8 in the web core. The tests killed 39, eight of them only
after tests were added for them: a run that ends before a tile a slot
holds; a run sent exact, which names no slot; the tile encoded ahead of
a run, stored; refinement's lookup and store; a message of refinement
the pacer holds back; `NoCache`'s offer; and a Go client without a
cache offering the codec. The 42 missed one that the review found: a
frame's store recorded before the pacer's verdict, rather than once
the message is written, survived every test, since only refinement's
held-back message had one (`TestCacheHeldBack` now kills it). Two
survivors were taken for code that did nothing and removed: both
clients copied a raw tile they stored out of its message. That holds
for the web core, whose transport hands over a buffer of the message's
size, but not for the Go client, whose buffer has room to spare; the
review had its copy put back, with a test that the slot does not keep
the buffer. One survives: the second lookup of the tile encoded ahead
of a run, which differs only when the run, one tile sent exact, stored
the same content. That takes an encoder that sends the same pixels
lossy, then exact, which `internal/encoder` never does.

**Review fixes.** An independent review of the pull request found the
following, each fixed with a test that fails without it. 15 mutants of
the fixes, 11 in the mirror and the writer, 3 in the Go client and 1
in the web core: 14 killed, and one survivor, a field cleared that
every message sets anew, was removed.

- The mirror keyed tiles by unseeded xxh3-128, so a program on the
  remote host could draw two tiles that hash alike and show a viewer
  one for the other. Each mirror now hashes under a secret seed of its
  own (`TestCacheKeySeeded`; see Choices).
- A lookup marked its slot used before the pacer's verdict, so a cached
  tile held back still counted, and the test of a store held back
  covered refinement only. A slot drawn from, like one stored in, now
  counts once the message is written, and `TestCacheHeldBack` holds
  back a frame's stored and cached tiles.
- docs/protocol.md said occamyd stores tiles sent `raw` or `deflate`,
  but it stores `png` ones too, which are as exact; it says so now.
- The Go client's raw slot kept its message's buffer, 18,432 bytes for
  16,384 of pixels, beyond the 16 KiB a slot that the protocol states.
  It keeps a copy (`TestCacheRawSlotSize`).
- Both clients took `cached` for a codec in common, so a session that
  agreed to it alone would start, and could draw nothing. They now end
  it as unsupported (`TestBadWelcome`, and the web core's handshake
  test).
- occamyd has no switch to turn the cache off: a follow-up below.

**Surprises.**

- The record of `cache.json` differed from run to run, since a
  frame-end carries the server's time. The recording sets it from the
  frame's number. Deflate's bytes can change with Go's version, so the
  test compares what the file says and shows, not its bytes.
- Painting a tile with what it already shows still makes it dirty, and
  it is sent again, from its slot. The golden script paints only the
  tiles that change, so that each frame says what it means to.
- The corpus's motion scene came out at a third of the bytes with the
  cache, which a real plasma would not. Its two recorded frames repeat.

**Follow-ups.**

- **Lossy tiles are not stored**, so a photograph switched back comes
  again in full: 63.1 KiB a frame of the switched photograph's 70.6.
  Storing them would need the mirror to keep each slot's quality, for
  refinement to raise a lossy tile drawn from a slot, and the photograph
  sent in single tiles where it repeats rather than in runs.
- **A tile of more than 4096 pixels is never cached**, so the cache
  takes only 64-pixel tiles, the size occamyd uses; a framebuffer of
  larger tiles would cache only its smaller edge tiles.
- **The cache does nothing for G3 and G4** on the corpus: the scroll
  goes as `copy-rect`, and a dragged window's changed tiles hold content
  at offsets that are new each frame. Horizontal and 2-D move detection
  is what G4 needs.
- **Each viewer hashes its tiles itself.** Two viewers of a session at
  the same quality hash, look up and encode the same tiles twice. Each
  hashes under its own seed, so the hashes cannot be shared; the Encode
  cache and workers task can share the encoded tiles. (Done 2026-10-31:
  the encodings are shared; each viewer still hashes and looks up its
  tiles.)
- **occamyd has no switch to turn the cache off.** It never sets
  `stream.Config.NoCache`, so only a client can decline the cache, by
  offering no slots. An operator's kill switch belongs in the v1 config
  schema, with the other settings of a session's stream, rather than in
  a flag of its own.

## Implementation notes: Encode cache and workers

**Status.** Built and measured on 2026-10-31. The graphical viewers of a
session whose encoders are internal/encoder's, which all of occamyd's
are, share the session's encode cache, of 32 MiB at most
(`stream.DefaultEncodeCacheBytes`), and its workers, two by default, or
half the cores where there are fewer than four (`stream.DefaultEncodeWorkers`).
`stream.Config.NoShare` turns both off, `EncodeWorkers` sets the
workers, none if negative, and `EncodeCacheBytes` the budget. occamyd
sets none of them, so it always runs the cache and two workers, with no
switch to turn them off yet: a trade of CPU for latency, which costs
one viewer 9 to 21 % more CPU on the scenes that encode (Measurements).
Nothing changes on the wire, and a viewer's messages
are what they were, save that a shared run of photographic tiles is the
encoding of whichever viewer or worker made it (see Choices).
`encoder.Encoder.Still` now gallops: it takes fewer tries far from
where its last search ended, and on the corpus chooses what the walk
chose, so that every scene sends the same bytes as before.

**What was built.**

- **The share** (`internal/stream/share.go`). The first viewer of a
  framebuffer that `Serve` starts makes what the session's viewers
  share, and the last to leave stops the workers. Viewers share with
  those whose encoders send in the same codecs: the lossless and lossy
  codecs that `encoder.Encoder.Kinds` reports, the encoder's profile.
  Any other `stream.Encoder` encodes alone.
- **The encode cache.** A tile's encoding by `Tile` is keyed by profile,
  tile and whether the tile moves, and holds the tile's version. A run's
  lossy encoding is keyed by profile, first tile, length, `Still` or
  `Lossy`, quality and lowest quality, and holds each of its tiles'
  versions. The framebuffer's versions come from one counter, and a
  resize changes them all, so a version names a tile's pixels, and
  nothing is hashed. The first to ask for an encoding makes it, and the
  others wait for it. Newer versions replace an encoding; a viewer whose
  pixels are older than the cache's encodes them alone. An encoding
  that could not be made, or whose maker panicked, is made again by the
  next to ask: whoever the cache hands an encoding to does all its work
  for it, from asking for a worker to gathering a run's pixels, in
  `make`'s callback, so that a panic anywhere after the lookup
  publishes it failed rather than leaving the others waiting. Once the bytes held pass the budget, the oldest encodings
  go, each counted as its payload and 256 bytes.
- **The writers** look each tile and each run up in the cache before
  they encode it (`encodeTile` and `encodeRun`), in frames and in
  refinement alike, so that refinement's SSIM search of a still tile is
  made once for all the viewers.
- **The session's search hint.** Each `Still` search of a profile
  starts where the session's last one ended, whichever writer or worker
  made it, and leaves where it ended for the next (`encodeCache.still`,
  with `encoder.Encoder.Hint` and `SetHint`). Without it, each worker's
  encoder walked from where its own last search ended, often on other
  content.
- **The workers.** Once a frame's copies are known, and the writer
  first has a tile to encode itself, it hands the rows of its order
  after its current row to one worker (`startFetch`, `prefetch`). A
  frame whose tiles all go cached, or whose encodings another viewer
  made, wakes none. The worker takes the rows one at a time, and asks
  for one more worker each time it begins an encoding, up to the
  session's (`recruit`), so a frame with much to encode soon has them
  all. A worker encodes a row as the writer then will: it skips the
  tiles the client's tile cache held when the frame began, looked up in
  a copy of the mirror's keys under the mirror's seed, and a tile whose
  content a worker found going exact earlier in the order, which the
  writer will have stored by then; encodes each other tile; and encodes
  each run of lossy tiles, ended where the writer ends one, at a tile
  that is exact, cached, not next in the order, moving otherwise, or
  past the client's widest texture. The writer finds those encodings in
  the cache, waits for one being made, and encodes itself what no
  worker has begun. Once the frame is sent, or an input's effect ends
  it, the workers drop what is left of it. An input's frame goes to no
  worker: its runs end at each drawing operation, and it is small.
- **The workers' lifecycle.** The last viewer to leave closes the
  session's queue of jobs and waits for the workers to finish theirs; a
  job still running may yet ask for another worker, and gets none, since
  queueing a job and closing the queue take one lock. A job that panics
  is logged, the encoding it was making is published failed, so that
  the next to ask makes it, and its worker goes on with new encoders.
- **`encoder.Encoder.Still` gallops.** From where its search starts it
  walks three steps of the ladder one at a time, as before, then goes
  two steps, four and so on, and halves the gap it finds. On a
  rectangle near its start it tries what the walk tried; far from it,
  about twice log2 of the steps, where the walk took one a step: an
  encoder's first search on a browser page, from 80 to the foot of 30,
  went from 18 tries to 7. `Tries` counts them.
- **`encoder.Encoder.Kinds`** reports the codecs tiles go in.

**Choices.**

- **Versions, not content.** The task said (tile, version, codec,
  quality). The key holds the profile rather than the codec, since the
  codec is the encoder's choice for the pixels; whether the tile moves,
  since a tile of 17 to 256 colours goes lossy while it moves; and a
  quality for runs only, since `Tile` gives a lossless encoding or none.
  A content hash would find a tile's encoding wherever it moved, but
  the tile cache does that for the client, and the version costs
  nothing.
- **One encoding a key, the newest.** Viewers that keep up with the
  screen ask for the same versions. One that lags behind encodes its
  older pixels alone rather than replacing the newer encoding, which
  would send the others back to encode it again.
- **A shared run is its maker's.** `Still` starts its search where the
  session's last search ended, so two encoders may settle on qualities a
  step apart for the same run, both reaching the SSIM score. The
  viewers that share a run send the same bytes; a viewer alone might
  have sent another quality. Tiles and runs of `Lossy` are the same
  bytes whoever makes them.
- **Two workers a session.** The task's bound per session was half the
  cores, nine on the measurement's host. With nine, a photograph shown
  once reached one viewer in 28 ms against two workers' 44, but took
  126 ms of CPU against 106; four took 30 ms and 118. A browser page
  came no sooner with four or nine, 10.5 and 10.1 ms against 9.4, for
  36 to 47 % more CPU, and text and switched windows came within the
  rounds' spread. Two give most of the wall time for the least CPU, and
  leave a busy host's other sessions their cores.
- **Workers on demand.** The first version handed each row to the
  workers as a job of its own as soon as the frame began. Every frame
  then woke as many workers as it had rows, whether or not they found
  anything to encode, and the plasma, whose frames all come from the
  tile cache, took 42 % more CPU than a viewer alone. Waking one
  worker when the writer first has to encode, and another for each
  encoding begun, leaves a frame of cached tiles to the writer alone and
  still puts every worker on a photograph.
- **Repeats within a frame.** The workers' copy of the mirror is the
  one of the frame's start, but the writer stores tiles as it sends
  them, and the same content later in the frame then goes cached. The
  workers encoded such repeats for nothing: on the desktop, 178 tiles
  where the writer encodes 13. They now note each content they find
  going exact at its first place in the order, and skip it after; a
  worker that finds it earlier than the noted place encodes it again,
  since the writer reaches that one first.
- **Galloping, not halving.** The first fix halved the whole ladder on
  a worker's first search. It cut the browser page's cold searches, but
  the photograph shown once took more CPU than with the walk: its runs
  settle at 84 to 90, a step or two from the first search's start of
  80, where halving the ladder takes five tries for the walk's two or
  three. Walking three steps before galloping tries what the walk tries
  near its start, and gallops only beyond.
- **A row at a time, the writer's row its own**, so that the writer
  starts at once and meets the workers' rows as it gets there. A worker
  reads its tiles from the framebuffer, as the writer does; it works
  from the writer's quality, lowest quality, order and motion as they
  were when the writer handed the rows over.
- **A copy of the mirror's keys a frame**, since the mirror changes as
  the writer writes and the workers run meanwhile: `maps.Clone` of at
  most 1024 keys, made only once the writer has a tile to encode.
- **32 MiB a session**, times the sessions: no bound covers them all.
  A run's encodings are kept one a quality and lowest quality, so as a
  viewer's pacer moves, its runs at the qualities it left stay until
  the budget takes them. The 438 KiB that the plasma's two frames held,
  and the photograph's 173 KiB, are the peaks of the measurement's
  short passes, a few frames of a scene in a new session; a long
  session at changing qualities fills more of the budget. The budget
  leaves room for viewers at other qualities, whose runs are kept
  apart, and for a 4K screen, ten times the corpus's pixels.

**Measurements.** The corpus's scenes sent to 1, 2 and 4 viewers of
a session, before this task and with the defaults, at a load of 8 to
11: the median of nine rounds, in milliseconds a frame, wall · CPU
([measurements/encode-cache.md](measurements/encode-cache.md)).

| Scene | 1 viewer: before · now | 4 viewers: before · now |
|---|---|---|
| motion (G5) | 0.78 · 0.78 → 0.74 · 0.74 | 1.16 · 4.10 → 1.15 · 4.22 |
| drag (G4) | 4.02 · 4.14 → **2.19** · 4.22 | 4.33 · 16.34 → **2.37 · 9.75** |
| scroll (G3) | 1.51 · 1.35 → 1.25 · 1.23 | 1.63 · 6.16 → 1.55 · 5.23 |
| photo, once (G6) | 96.46 · 95.10 → **43.65** · 105.93 | 95.72 · 374.30 → **44.35 · 162.54** |
| browser, once | 21.45 · 22.44 → **9.43 · 21.09** | 22.50 · 88.91 → **11.76 · 45.33** |
| terminal-aa, once | 7.33 · 7.30 → **4.52** · 8.83 | 7.77 · 29.65 → **4.47 · 20.20** |
| switch, browser | 2.71 · 2.72 → **1.63** · 2.97 | 3.14 · 11.72 → **2.05 · 7.84** |
| switch, terminal | 0.42 · 0.42 → 0.43 · 0.40 | 0.64 · 2.19 → 0.64 · 2.24 |
| switch, photo | 45.39 · 44.87 → **21.20** · 48.87 | 47.65 · 185.75 → **21.05 · 77.82** |

- **Every scene that encodes reaches its viewers sooner**, in 38 to
  56 % less time, and every scene sends the same bytes.
- **Several viewers take less CPU**: each encoding is made once, so
  four viewers take 32 to 58 % less on the scenes that encode.
- **The plasma, the scroll and the switched terminal are unchanged**:
  their frames come from the tile cache or go as `copy-rect`, and wake
  no worker. The first version's 42 % on the plasma is gone.
- **One viewer pays 9 to 21 % more CPU** on the scenes that encode, for
  the time it saves, the repeated window switches among them: against
  before, 21 % on the antialiased terminal shown once (7.30 → 8.83 ms;
  the rounds ranged 6.5 to 9.1 and 7.4 to 9.3), 11 % on the photograph
  shown once, 9 % on the switched browser page and photograph, and 2 %
  on the drag. The browser page shown once is the exception, at 6 %
  less, since the gallop saves more than the workers cost; against the
  cache alone, the workers cost 27 % on it. `EncodeWorkers: -1` keeps
  the cache and drops the workers, within the rounds' spread of before
  or below it on every scene.
- **Refinement of the dragged window** takes 29.0 ms of CPU against
  40.5: the gallop, since its tiles settle far from where the search
  starts.
- **A saturated host was not measured.** The load was 8 to 11 on 18
  cores. Where every core is busy, the workers' CPU is taken from other
  sessions, and the time they save may shrink while what they cost
  does not.

**Testing.**

- `TestEncodeCacheEntries`, `TestEncodeCacheRuns` and
  `TestEncodeCacheBudget`: an encoding made once and waited for; older
  pixels sent away and newer ones replacing it, for tiles and for runs
  by each tile's version; motion, profile, quality and lowest quality
  keeping encodings apart; an encoding that failed, or whose maker
  panicked, made again; the budget, oldest first; and an encoding
  replaced while it was made, which never counts.
- `FuzzEncodeCache` runs the cache against a model of it: lookups of
  three tiles and runs of one and two tiles at versions the input
  picks, encodings made, failed or panicking in any order, and budgets
  from nothing to 64 KiB. Each lookup must find what the model finds,
  and the cache must hold the model's keys, entries and bytes, within
  its budget. Each fuzz target ran for 60 s with `-parallel 4`, one at
  a time: `FuzzEncodeCache` 1.18 million inputs, and `FuzzStill`
  200,000, with no failure.
- `TestEncodeCacheHint`: a new encoder's search after another's starts
  where that one ended, two tries at most where it would take three
  from its own start; with no search in the session, an encoder starts
  where its own ended.
- `TestStill` now also checks each search's encoding against `Lossy`'s
  at the quality it chose, that the next search starts there, and its
  tries against the gallop's bound, from seven starts on four ladders;
  `TestHint` checks a search two tries from where the last ended, a
  walk of a try a step from up to three steps below, and from ten below,
  seven tries short of the quality and a halving of the gap. `FuzzStill`
  checks the same of any rectangle of the photograph, ladder and start:
  on the ladder, `Lossy`'s encoding, the next search's start, the score
  reached there and not a step below, or not at all at the top, and the
  tries within the gallop's bound.
- `TestShareRelease`, `TestProfile`, `TestShareConfig` and
  `TestDefaultEncodeWorkers`: the viewers of a session share, those of
  two sessions do not, and the last to leave stops the workers; only
  internal/encoder's encoders share, by their codecs; `Serve` shares by
  default with the default workers, with those `EncodeWorkers` sets,
  none when it is negative, and not at all with `NoShare`; and the
  default is two, or half the cores below four.
- `TestShareMoving` and `TestShareRunQuality`: a tile of 100 colours
  goes lossy moving and exact still, and a run at one quality, or
  searched from one lowest, is not another's.
- `TestShareReleaseRecruit`, `TestShareReleaseRace` and
  `TestShareWorkerPanics`: a job still running when the last viewer
  leaves asks for another worker and gets none; workers asking while
  the last viewer leaves, two hundred times over, never send on the
  closed queue; and a job that panics leaves its worker running, with
  new encoders, its encoding made again by the next to ask, and the
  panic logged. `TestShareHandedOutPanics` panics after the cache hands
  an encoding out and before it is made, as a worker asks for another
  worker for a tile or a run, as it gathers a run's pixels, and as a
  writer hands its rows over for a tile or a run: each time the next to
  ask is handed it to make.
- `TestPrefetchMatchesWriter` hands a frame's rows to a worker, then
  sends the frame with no workers: every encoding the worker made, of
  tiles and of runs that a pattern, a clean tile or a cached tile ends,
  is one the writer then finds, and none is of the writer's first row.
  So it is where motion starts and stops inside runs, where the
  client's widest texture is two tiles, and where a copy completed
  tiles of the order. `TestFetchEndsWithFrame` goes through
  `sendFrame`: the workers look nothing up once the frame is sent, nor
  once it has turned to an input's effect, and a frame of an input's
  effect hands them no rows.
  `TestPrefetchSkipsCached`: the one worker of a frame of tiles the
  client has encodes none and asks for no other. `TestPrefetchStops`:
  once the frame is sent, it encodes none of it. `TestPrefetchRecruits`:
  a photograph's frame takes one worker and then as many as the
  session has, and so do a frame of exact tiles and one whose tiles the
  cache has but not its runs; a frame of one row after the writer's
  takes one. `TestPrefetchSeen`: a content goes cached after the first
  place a worker found it going exact, whichever found it first. `TestPrefetchRepeats`: four patterns repeated over
  eleven rows take four encodings, a lossy tile repeated in each row
  one in each, and the writer finds every one, whichever rows the
  workers take first. `TestFetchStartsWithWork`: a frame to encode
  hands its rows to one worker, and neither a frame another viewer
  encoded nor one of cached tiles hands any.
- `TestShareConverges` sends three viewers that share, with and
  without two workers, random screens of tiles of eight patterns and of
  the corpus's photograph, moving and still, with a resize and
  refinement: four seeds of ten frames. The viewers send the same
  drawing messages, byte for byte; where the screens hold only
  patterns, the same as a viewer alone; and each client ends with the
  pattern tiles exact and the photographic ones at an SSIM of 0.85 or
  more.

**Mutation check.** 55 mutants of the new code: 26 of the cache, the
share, the writers' lookups and the workers' rows; 3 of the session's
search hint; 4 of the repeats within a frame; 6 of the workers'
recruitment and their default; 4 of when a writer hands its rows over;
and 12 of the galloping search. The tests killed 53, eight of them only
after tests were added for them: a writer's run kept in the cache in
the writer's own buffer, which its next run overwrote; a worker going on
with its row once the frame is sent; a later place of a repeat
replacing the first; a worker asking for no other on a tile, or on a
run, or asking with no rows left, each of which the other cases had
covered; a walk of two steps, which a quality at the top of the ladder
hid; and the gap searched down a step at a time. Two survive: a worker
taking rows after the frame is sent, which the row's own check stops
before it encodes anything, so it changes nothing; and `Still`'s
fallback to lossless when an encode fails partway up the ladder, which
the encoders never do, since they fail on size alone, as the
Refinement notes found.

The review found six mutants of the writer's side that survived:
dropping the stop once a frame is sent, or once it turns to an input's
effect; handing an input's frame to the workers; and a worker's prefetch
taking tiles a copy completed, or its runs crossing motion or the
client's widest texture. With the tests above, those six are killed, and
so are seven mutants of the review's fixes, 13 of 13: `submit` sending
on the closed queue, checking it outside the lock, or the close not
marked; a job's panic not recovered, reported as no panic, not logged,
or leaving its worker the encoders it broke. The check outside the lock
is killed by `TestShareReleaseRace`, by its panic, or under `-race` by
the race. The delta review found that a panic between a lookup and
`make` left the encoding waited for forever; six more mutants, each
putting back work between the two or publishing only when `make`'s
callback returns, are killed, 6 of 6.

**Surprises.**

- **The workers' copy of the mirror needs its seed.** The tile cache
  gained a secret seed for each mirror while this task was built; the
  workers' copy, made before, keyed tiles unseeded, so it held none of
  them, and the workers encoded every cached tile for nothing.
  `TestPrefetchSkipsCached` caught it.
- **Workers cost CPU where they found nothing to do.** Measured first
  with nine workers and a job a row, at a load of 10 to 14, they cost
  the plasma 42 % more CPU for frames that the tile cache sends whole,
  the browser page shown once 2.4 times the CPU, and the switched
  terminal two thirds more. Counting the encoder's work frame by frame found three
  causes, each fixed above: every worker's first search walked from 80
  to the browser page's 30, eighteen tries where the writer alone pays
  them once; the workers encoded repeats that the writer sends cached;
  and every frame woke every worker.
- **More workers cost more on this host.** Its 18 cores are 6
  performance cores and 12 efficiency cores, and the workers past the
  first few run on the slower ones, which take longer for the same
  work: two workers took 106 ms of CPU for the photograph shown once,
  four 118 and nine 126.
- **A worker finds its own encodings.** Gathering a run, a worker
  encodes the tile after it to learn whether it goes lossy; an exact one
  ends the run, and the worker asks for it again as the next message's
  first tile. The cache's hits therefore count more than the writers'
  finds.
- **Viewers' messages differ** in their session messages, such as who
  joined, so `TestShareConverges` compares the drawing messages only.
- **A worker could end occamyd as the last viewer left** (found in
  review). A job still running asked for another worker as it began an
  encoding, and the send on the closed queue panicked, in a goroutine
  that recovered nothing: a session of two viewers ending during a
  photograph's frame could do it. Queueing and closing now take one
  lock, and a worker recovers each job.
- **A panic before `make` left an encoding pending forever** (found in
  the delta review). `make` publishes what its callback could not
  make, but a worker asked for another worker, and gathered a run's
  pixels, and a writer handed its rows over, after the lookup and
  before `make`; a panic there left every later asker of the encoding
  waiting, a writer that never returned and a worker that held up the
  last viewer's leaving. That work now runs in the callback.

**Follow-ups.**

- **A session's first photographic frame still costs a search a
  worker.** Each worker's encoder starts its first search at 80 while
  the others' run, before any has ended, so the workers cost one
  viewer of the browser page shown once 27 % more CPU than the cache
  alone (16.6 → 21.1 ms). Starting a worker's first search after the
  writer's first has ended, or seeding it from the session's last
  quality kept across frames that need none, would cut it.
- **At one viewer, the workers cost CPU for their time**: 9 to 21 %
  more than before on the scenes that encode, the repeated switches
  among them, the browser page shown once excepted. A worker reads and
  hashes each tile it takes, which the writer reads and hashes again,
  and the efficiency cores take longer for the same work.
- **A saturated host was not measured**, where the workers' CPU comes
  from other sessions.
- **Viewers at different qualities share tiles but not runs.** Each
  viewer's pacer sets its quality from its own acknowledgements, and a
  run's encoding is keyed by it. The measurement's viewers share one
  pacer's defaults.
- **An input's frame has no workers**, though its writer still finds
  what the other viewers' writers made.
- **occamyd has no switch** for `NoShare` or the workers, so it always
  runs the cache and two workers a session; like the tile cache's, the
  switch belongs in the v1 config schema.
- **No bound covers all sessions.** Each holds up to 32 MiB of
  encodings, so a host's sessions hold up to that many times it. A
  budget shared by the sessions, or one that shrinks as they grow,
  would bound it.
- **The search hint is one a profile, not a quality.** Viewers whose
  pacers sit at different qualities share it, so a search may start
  from another viewer's quality, clamped to its own ladder, and take
  more tries than from its own.
- **A failed encode after a step reached the score counts as falling
  short.** The walk down and the halving keep the encoding that reached
  it rather than falling back to lossless; the encoders fail on size
  alone, so the first try fails first.
- **The gallop and the halving take SSIM to rise with quality.** Where
  it does not, a search still ends at a quality that reaches the score
  with the step below short of it, but not always the lowest such, nor
  the walk's; on the corpus, every scene chose what the walk chose.
- **Each viewer still hashes its tiles and searches for scrolls
  itself**, and a worker reads and hashes the tiles it skips, as the
  writer does again: the tile cache's hashes are seeded for each
  viewer, and the scroll shadow is the viewer's.
- **vpx's decoder allocates each decode**, 256 KiB for a run of a
  row, which the search pays on every try; zeroing it is a fifth of a
  worker's time on the browser page. Decoding into a kept buffer needs
  vpx's decoder to take one.

## Implementation notes: Classifying motion

**Status.** Built on 2026-11-03, from a profile of occamyd during G5
over VNC without delay on the bench host: of 6.37 s of CPU in 10 s,
encoding WebP took 49%, decoding x11vnc's Tight 27% (zlib's inflate
1.14 s of it), and counting tiles' colours (`codec.Palette.Build`) 11%.

- **What changed.** A moving tile goes lossy past 16 colours, whatever
  its count beyond, so `Encoder.Tile` counts a moving tile's colours
  with `Palette.Exceeds`, which stops at the 17th, and builds the
  palette only for a tile of 16 or fewer, which goes lossless. The
  plasma's tiles have 17 to 256 colours, on which `Build` read all
  4,096 pixels of every tile of every frame. The bytes are unchanged,
  and the golden tests pass.
- **Measured.** `BenchmarkTileMotion` classifies the corpus's motion
  frames' tiles while they move: 2.16 ms a frame on one core before,
  0.033 after. On the bench host, three runs of G5 without delay each,
  occamyd's CPU a frame over VNC was 19.5 ms (19.3 to 19.9) before and
  17.6 (17.4 to 20.0) after, at the same frame rate and bytes; the run
  at 20.0 showed 27.8 frames a second. Over RDP it was 20.1 and 20.2: a
  profile of RDP's G5 has the classifier at 0.2%, since RemoteFX's
  lossy pixels likely exceed 256 colours, where the old count already
  stopped (not checked).
- **What remains.** Moving tiles go at the pacer's floor, quality 30,
  so G5's 14 KiB a frame is WebP's floor at full resolution, and
  encoding it about 10 ms a frame. Fewer pixels while a tile moves is
  the lever left for both, which a tile whose payload is smaller than
  its rectangle needs a capability for: `docs/protocol.md` has a
  receiver refuse a WebP or JPEG whose size differs. (Built the same
  day as the scaled codec: Implementation notes: Scaled motion.)
  Server-side, vpx's
  input conversion (`toARGB`, `argbToYUVA` and `alphaFromARGB`, 13% of
  the profile) could give way to one pass from RGBA to YUV 4:2:0 with
  libwebp's rounding, which vpx takes as it is, and a faster inflate to
  part of the Tight decode.

## Implementation notes: Scaled motion

**Status.** Built on 2026-11-03: the lever that Classifying motion left,
and the first design made under principle 7 of
[realtime-transport](realtime-transport.md), which ranks the link's
bytes and the client's work above the server's CPU.

- **The protocol.** Codec 7, `scaled`: a factor from 2 to 4, the
  image's codec (`jpeg` or `webp`, agreed), then the image at
  `⌈w/f⌉ × ⌈h/f⌉`, which the receiver draws scaled up by exactly the
  factor from the tile's top left (`docs/protocol.md`, The scaled
  codec). It is additive: a client lists it to receive it, so older
  clients never do. Cursors cannot use it. Unassigned codecs now start
  at 8.
- **A codec rather than a field or a capability.** Wrapping the image's
  codec keeps the `tile` message as it was, and listing the codec is
  the agreement. Each tile carries its own factor, so a factor chosen
  per tile or per viewer later needs no change to the protocol.
- **The server.** `Encoder.Scaled` takes each pixel of the small image
  as the mean of the pixels it stands for (`codec.Downscale`, 1.1 ms for
  a 1024×768 frame at factor 2), then encodes it in the viewer's lossy
  codec, and falls back to `Lossy` where that fails. A run of tiles in
  motion goes through it at `encoder.MotionScale`, 2, for a viewer that
  agreed to the codec; an input's effect goes at full size, since the
  user is looking at it. The encode cache's run key includes the
  factor. A scaled tile is recorded at quality 0 (`scaledQuality`),
  below every lossy quality, so refinement sends it again at full size
  whatever quality it picks once the tile stops: recorded at its
  quality 30, a tile whose SSIM search stops at 30 would stay half size,
  which `TestRefineScaledSmooth` shows. With refinement off no tile is
  in motion, so none goes scaled.
- **The clients.** The Go client core lists `scaled` after its own
  codecs when JPEG or WebP is among them, and decodes it with
  `client.Scaled`: the image with the plugged decoder, then
  `codec.Upscale`, bilinear at pixel centres in integers, 2.05 ms for a
  1024×768 frame at factor 2. The bench plugs it with its timed
  decoders, so the client's decode time includes the upscale. The web
  client lists it after JPEG and draws the decoded image on a canvas of
  the tile's size, smoothed, from its source rectangle of `w/f × h/f`.
  In headless Chrome its scaled golden vectors reach a PSNR of 34.1 and
  37.5, against the 31 and 34 they require.
- **The factor.** 2, fixed. On the plasma of the codec corpus (two
  motion frames at quality 30, the pacer's floor, WebP runs as G5
  sends them):

  | Size | KiB a frame | Encode, ms | SSIM |
  |---|---|---|---|
  | Full | 13.6 | 8.57 | 0.988 |
  | Half | 6.9 | 2.58, and 1.1 to scale down | 0.986 |
  | A third | 6.3 | 1.77 | 0.983 |
  | A quarter | 4.2 | 0.91 | 0.979 |

  The photograph's SSIM falls from 0.824 to 0.804 at half size, and the
  dragged window saves less, 17.4 to 14.7 KiB, since its lossless tiles
  dominate. A quarter takes a third of the bytes for detail that shows;
  a factor that adapts to the content or the link waits for a
  measurement on more content than the plasma.
- **Measured.** On the bench host, three runs of G5 without delay on
  each image, medians, the branch's client against each server (it
  offers `scaled`, which the old server leaves out of the agreement):

  | G5, N0 | VNC before | VNC after | RDP before | RDP after |
  |---|---|---|---|---|
  | KiB a shown frame | 14.2 | 8.0 | 14.1 | 7.7 |
  | occamyd's CPU, ms a frame | 19.3 | 12.7 | 24.7 | 14.6 |
  | Frames shown a second | 29.1 | 28.8 | 24.2 | 24.2 |
  | The Go client's decoding, ms a frame | 3.8 | 4.3 | 4.3 | 4.2 |
  | Key latency p50 / p95, ms | 25.4 / 50.5 | 21.1 / 54.7 | 46.5 / 84.0 | 42.0 / 58.5 |

  The bytes fall by 44 and 45%, a little less than the corpus's half;
  the input's effect and tiles of 16 colours or fewer still go at full
  size, and how much each accounts for was not counted. The Go client
  decodes a quarter of the pixels and scales them up on the CPU, 2 ms
  for a full screen, which over VNC costs half a millisecond a frame
  more than it saves; a browser scales as it draws the image
  (`drawImage`), whose cost was not measured here. Latency moves
  within the runs' spread. The first RDP run after the change was
  disturbed (23.7 ms of CPU, 22.5 frames a second, a p95 of 141 ms) and
  is in the medians as it fell.
- **What the first measurement found.** It showed 13.1 KiB a frame over
  VNC rather than 8: a count of the codecs the client decoded found
  about four fifths of the moving pixels at full size. The encode
  cache's workers made their encoders from the profile's lossless and
  lossy codecs alone, so their `Scaled` fell back to `Lossy`, and the
  writers sent those runs from the cache. A worker's encoder of a lossy
  profile now scales (`TestShareWorkerRunScaled`, which fails without
  it); a run's key asks for scaled tiles only for a viewer that agreed
  to them.
