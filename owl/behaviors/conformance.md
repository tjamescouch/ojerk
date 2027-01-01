# conformance

The claims each level must pass, written as tests. A level is done only when its claims hold. Later claims assume earlier levels already passed.

`[not-implemented: specification only; no conformance run exists in this repository yet]`

Nothing in this file has been executed. Every claim is **UNVERIFIED**.

## L0

Exit: all of L0-1 through L0-12 hold.

- **L0-1.** Pack then unpack recovers header fields, weight tensors, GOP int8 latents, scales, and audio bytes.
- **L0-2.** A one-bit flip in a packed file fails the file CRC or a section CRC, and unpack refuses.
- **L0-3.** Bad magic, truncated preamble, and unknown version are refused by name.
- **L0-4.** GOP index lookup for every frame `i` returns the GOP whose range covers `i`.
- **L0-5.** The reference decoder run twice on the same L0 fixture yields identical RGB8 bytes.
- **L0-6.** Decode of the L0 fixture produces `frame_count` frames of `width` by `height`.
- **L0-7.** The trusted player in headless Chrome opens the L0 fixture and the canvas is not a single flat colour.
- **L0-8.** With WebGPU disabled, the CPU fallback still paints the L0 fixture.
- **L0-9.** The player refuses a file whose bytes are JavaScript, and does not execute them.
- **L0-10.** An unknown `model_id` is refused.
- **L0-11.** On a declared clip, the suite records `.osnap` size, H.264 size at matched bytes, PSNR, SSIM and bits per pixel for both. No win is claimed unless the numbers show it.
- **L0-12.** The file contains no WASM, JS, or HTML decoder payload.

## L1

Exit: L0 still holds, and L1-1 through L1-7 hold.

- **L1-1.** Reconstructing latents from `z0, v, a, j` and stored residuals matches the encoder’s per-frame latents within residual quantization.
- **L1-2.** A frame with residual energy below the threshold stores no residual.
- **L1-3.** An L0 reader refuses an L1 file.
- **L1-4.** Seek to a mid-GOP frame needs only that GOP’s bytes after the index is known.
- **L1-5.** Order-0, 1, 2 and 3 GOPs each round-trip.
- **L1-6.** On a declared smooth clip, L1 file size and reference PSNR are recorded against the L0 encoding of the same clip.
- **L1-7.** If L1 is not smaller at equal PSNR on that clip, the record says so; the claim is the measurement, not a forced win.

## L2

Exit: L1 still holds, and L2-1 through L2-8 hold.

- **L2-1.** Decoding only spatial and temporal layer 0 yields `frame_count_layer0` pictures of full frame size.
- **L2-2.** Each successive complete layer does not worsen the declared agreement metric against the full decode.
- **L2-3.** A prefix that ends on a layer boundary decodes without the rest of the file.
- **L2-4.** The fixture names at least two bitrate tiers, and selecting each tier changes the bytes read or the layers decoded.
- **L2-5.** With header and index in hand, a Range read of one GOP is enough to decode that GOP.
- **L2-6.** Tiny and large decoder hashes both decode the fixture latents within the declared tolerance of their own reference paths.
- **L2-7.** An L1 reader refuses an L2 file.
- **L2-8.** A file may carry a model content hash; a mismatch between hash and weights is refused.

## L3

Exit: L2 still holds, and L3-1 through L3-8 hold.

- **L3-1.** With generative stages off, decode of an L2 fixture matches L2 decode.
- **L3-2.** With generative stages on, the player marks frames as synthesized.
- **L3-3.** Splice of two fixtures that share `model_id` yields a file whose GOP count is the sum of the kept ranges, and unpack succeeds.
- **L3-4.** Blend of two aligned latent sequences decodes without a shape error.
- **L3-5.** Content seek on a declared query returns a frame index inside the file.
- **L3-6.** Fabric decode of the L0 fixture returns a Witness that is AGREE against the reference decoder, or DISAGREE with a named discrepancy; unverified is not reported as AGREE.
- **L3-7.** A 2D file with no volumetric box still plays.
- **L3-8.** An unknown volumetric kind is refused or skipped according to the reader level, and does not execute.

## How a claim is checked

Each claim becomes an automated test when that level is implemented. Raw test output is committed. A claim that was not run stays **UNVERIFIED**. Planted faults (flipped CRC, JavaScript payload, unknown model id) must fail the suite if they are not caught.
