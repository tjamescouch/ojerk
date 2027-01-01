# tasks

One-PR slices that build osnap from a first playable `.osnap` file up through L3, with volumetric work last.

Every task is **UNVERIFIED** and **not started**. This file is a plan. No encoder, decoder, player, or test named here exists in the repository yet.

The L1 work keeps the name **jerk model**: velocity, acceleration and jerk of the latent path. The project name is osnap; snap is the next derivative, left to the residual ([jerk-model](components/jerk-model.md) lines 37–39).

## Layout, when code starts

Match the o-suite split used by [ocompute](https://github.com/tjamescouch/ocompute): a `src/osnap/` package of small modules, `tests/`, `player/` as plain ES modules, and thin adapters at the edges.

Core modules are pure functions: bytes, arrays, headers in; bytes, arrays, frames out. File I/O, ffmpeg, GPU training, WebGPU, WASM, network Range requests, and the DOM live in adapters (`osnap.media`, `osnap.train`, `player/io.mjs`, `player/gpu.mjs`, `player/paint.mjs`).

## Summary

| ID | Level | Module | Depends on | Test |
|---|---|---|---|---|
| T0.1 | L0 | `osnap.model` | — | `python -m pytest tests/test_model.py -q` |
| T0.2 | L0 | `osnap.container` | T0.1 | `python -m pytest tests/test_container.py -q` |
| T0.3 | L0 | `osnap.latent` | — | `python -m pytest tests/test_latent.py -q` |
| T0.4 | L0 | `osnap.vae` | T0.1 | `python -m pytest tests/test_vae.py -q` |
| T0.5 | L0 | `osnap.reference` | T0.2, T0.3, T0.4 | `python -m pytest tests/test_reference.py -q` |
| T0.6 | L0 | `osnap.metrics` | — | `python -m pytest tests/test_metrics.py -q` |
| T0.7 | L0 | `osnap.media` | — | `python -m pytest tests/test_media.py -q` |
| T0.8 | L0 | `osnap.encode` | T0.2, T0.3, T0.4, T0.7 | `python -m osnap.encode --fixture toy --out /tmp/toy.osnap` |
| T0.9 | L0 | `player/container.mjs` | T0.2 | `node --test tests/player_container.test.mjs` |
| T0.10 | L0 | `player/decode_cpu.mjs` | T0.4, T0.9 | `node --test tests/player_cpu.test.mjs` |
| T0.11 | L0 | `player/gpu.mjs` | T0.10 | `node --test tests/player_webgpu.test.mjs` |
| T0.12 | L0 | `player/paint.mjs` | T0.8, T0.10 | `node --test tests/player_chrome.test.mjs` |
| T0.13 | L0 | `osnap.bench` | T0.5, T0.6, T0.8 | `python -m osnap.bench --fixture toy` |
| T1.1 | L1 | `osnap.jerk` | T0.13 | `python -m pytest tests/test_jerk.py -q` |
| T1.2 | L1 | `osnap.container` | T0.2, T1.1 | `python -m pytest tests/test_container_l1.py -q` |
| T1.3 | L1 | `osnap.reference` | T0.5, T1.2 | `python -m pytest tests/test_reference_l1.py -q` |
| T1.4 | L1 | `osnap.encode` | T0.8, T1.2 | `python -m osnap.encode --level 1 --fixture toy --out /tmp/toy-l1.osnap` |
| T1.5 | L1 | `player/decode_cpu.mjs` | T0.10, T1.3 | `node --test tests/player_l1.test.mjs` |
| T1.6 | L1 | `osnap.bench` | T0.13, T1.4 | `python -m osnap.bench --fixture toy --compare l0,l1` |
| T2.1 | L2 | `osnap.layers` | T1.6 | `python -m pytest tests/test_layers.py -q` |
| T2.2 | L2 | `osnap.reference` | T1.3, T2.1 | `python -m pytest tests/test_progressive.py -q` |
| T2.3 | L2 | `osnap.layers` | T2.1 | `python -m pytest tests/test_tiers.py -q` |
| T2.4 | L2 | `player/io.mjs` | T0.12, T2.1 | `node --test tests/player_range.test.mjs` |
| T2.5 | L2 | `osnap.model` | T0.1, T0.5 | `python -m pytest tests/test_model_hash.py -q` |
| T2.6 | L2 | `player/wasm.mjs` | T0.10 | `node --test tests/player_wasm.test.mjs` |
| T3.1 | L3 | `osnap.generative` | T2.6 | `python -m pytest tests/test_generative.py -q` |
| T3.2 | L3 | `osnap.edit` | T2.6 | `python -m pytest tests/test_edit.py -q` |
| T3.3 | L3 | `osnap.edit` | T3.2 | `python -m pytest tests/test_content_seek.py -q` |
| T3.4 | L3 | `osnap.fabric` | T2.6 | `python -m pytest tests/test_fabric.py -q` |
| T3.5 | L3 | `osnap.volumetric` | T3.4 | `python -m pytest tests/test_volumetric.py -q` |

## Critical path to a first playable `.osnap`

A first playable file is an L0 `.osnap` that a trusted player can open and paint. The shortest chain is:

**T0.1 → T0.2 → T0.3 → T0.4 → T0.7 → T0.8 → T0.9 → T0.10 → T0.12**

T0.5 is the referee and should land before anyone trusts a player frame, but a first paint can compare against T0.4 directly. T0.6, T0.11 and T0.13 finish L0; they are not required for the first paint. T0.11 is required before L0 is done, because L0 prefers WebGPU and still requires the CPU fallback ([constraints](constraints.md) lines 16–18).

L0 is done only when T0.1 through T0.13 have passed. Do not start T1.1 in a change that still fails L0 ([constraints](constraints.md) lines 30–34).

## L0 — container and trusted playback

### T0.1 `osnap.model`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Low difficulty, low risk: the tensor table is small; a wrong endian or shape check would silently accept a truncated blob.

**Module.** `osnap.model`

**Pure interface.** `pack_weights(tensors: dict[str, ndarray]) -> bytes` and `unpack_weights(data: bytes) -> dict[str, ndarray]`.

**Side effects.** None. Callers pass and receive bytes.

**Depends on.** Nothing.

**Implements.** [model-block](components/model-block.md) lines 9–11, 16–18, 27–32, 36–45. Conformance L0-10 is later, at the player; this task only round-trips the table.

**Acceptance.** `python -m pytest tests/test_model.py -q` exits 0. Expected shape: pack then unpack recovers names, shapes and float32 values; a truncated table raises; a zero dimension raises.

### T0.2 `osnap.container`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: offset arithmetic in the index is easy to get one field wrong, and a seek would then read the wrong GOP.

**Module.** `osnap.container`

**Pure interface.** `pack(header, weights, gops, audio=b"") -> bytes`, `unpack(data: bytes) -> (header, weights, gops, audio)`, `gop_for_frame(header, index, i) -> entry`.

**Side effects.** None. File read and write belong to T0.8 and the player adapters.

**Depends on.** T0.1.

**Implements.** [container](components/container.md) lines 7–20, 22–35, 39–43, 51–65. [constraints](constraints.md) lines 5–8. Conformance L0-1, L0-2, L0-3, L0-4, L0-12 ([conformance](behaviors/conformance.md) lines 13–16, 24).

**Acceptance.** `python -m pytest tests/test_container.py -q` exits 0. Expected shape: round-trip recovers header, weights, int8 GOP latents, scales and audio; a one-bit flip fails a CRC; bad magic, truncation and unknown version raise by name; `gop_for_frame` covers every `i`; the packed bytes contain no `JS`, HTML or WASM decoder payload.

### T0.3 `osnap.latent`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Low difficulty, low risk: a scale of zero or a non-finite latent must be refused rather than packed.

**Module.** `osnap.latent`

**Pure interface.** `quantize(z: ndarray) -> (q: int8 ndarray, scale: float)` and `dequantize(q, scale) -> ndarray`. GOP helpers `pack_gop(q, scale) -> bytes` and `unpack_gop(blob, shape) -> (q, scale)`.

**Side effects.** None.

**Depends on.** Nothing.

**Implements.** [latent-codec](components/latent-codec.md) lines 11–15, 21–22, 32–33. [container](components/container.md) line 57.

**Acceptance.** `python -m pytest tests/test_latent.py -q` exits 0. Expected shape: `dequantize(*quantize(z))` is within `scale` of `z`; an all-zero GOP uses scale `1`; pack/unpack of a GOP blob is identity on `(q, scale)`.

### T0.4 `osnap.vae`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: architecture drift between Python and the later JS decoder would make every player test fail for the wrong reason.

**Module.** `osnap.vae`

**Pure interface.** `decode(weights, latent) -> rgb8` and `encode(weights, rgb8) -> latent`. Architecture is named by `model_id`. Training is not in this module.

**Side effects.** None in `vae.py`. Device choice and gradient steps live in `osnap.train`.

**Depends on.** T0.1.

**Implements.** [latent-codec](components/latent-codec.md) lines 9–10, 19–20, 24, 31, 38–40. [model-block](components/model-block.md) lines 13, 32.

**Acceptance.** `python -m pytest tests/test_vae.py -q` exits 0. Expected shape: `decode` of a fixed latent with fixed weights returns `uint8` of shape `(H, W, 3)`; two calls match exactly; `encode` then `decode` runs without a shape error.

### T0.5 `osnap.reference`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: this is the referee; a non-deterministic op here would make every later Witness meaningless.

**Module.** `osnap.reference`

**Pure interface.** `decode(unpacked) -> frames` and `decode_gop(unpacked, gop_index) -> frames`. Input is the tuple from T0.2, not a path.

**Side effects.** None. Reading a file is the caller’s job.

**Depends on.** T0.2, T0.3, T0.4.

**Implements.** [reference-decoder](components/reference-decoder.md) lines 9–18, 26–29, 32–34. Conformance L0-5, L0-6 ([conformance](behaviors/conformance.md) lines 17–18).

**Acceptance.** `python -m pytest tests/test_reference.py -q` exits 0. Expected shape: two decodes of the same unpacked L0 fixture yield identical RGB8 bytes; frame count, height and width match the header.

### T0.6 `osnap.metrics`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Low difficulty, low risk: a wrong SSIM window would still print a number, so the test must use a pair whose score is known.

**Module.** `osnap.metrics`

**Pure interface.** `psnr(a, b) -> float`, `ssim(a, b) -> float`, `bpp(nbytes, frames, width, height) -> float`.

**Side effects.** None.

**Depends on.** Nothing.

**Implements.** [latent-codec](components/latent-codec.md) lines 35–36. [constraints](constraints.md) line 24. Conformance L0-11 ([conformance](behaviors/conformance.md) line 23).

**Acceptance.** `python -m pytest tests/test_metrics.py -q` exits 0. Expected shape: identical frames give infinite PSNR and SSIM 1; `bpp(100, 10, 10, 10)` equals `8.0`.

### T0.7 `osnap.media`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Low difficulty, medium risk: ffmpeg is an edge tool; a missing binary must skip or fail by name, not hang.

**Module.** `osnap.media`

**Pure interface.** None. This is an adapter: `read_rgb(path) -> frames`, `write_rgb(path, frames, fps)`, `toy_frames(...) -> frames`. `toy_frames` may live in a pure helper; ffmpeg calls stay here.

**Side effects.** File I/O and ffmpeg live only in this module.

**Depends on.** Nothing.

**Implements.** [encode](behaviors/encode.md) lines 9, 21. [constraints](constraints.md) lines 39, 42.

**Acceptance.** `python -m pytest tests/test_media.py -q` exits 0, or skips with `needs ffmpeg` if ffmpeg is absent. Expected shape: write then read of a 4-frame RGB clip recovers shape `(4, H, W, 3)`.

### T0.8 `osnap.encode`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: a toy clip can overfit and look fine while a natural clip fails; the first file only has to be playable, not competitive.

**Module.** `osnap.encode`

**Pure interface.** `encode_frames(frames, weights, header) -> bytes`. The CLI and training loop are adapters around that function.

**Side effects.** Training (`osnap.train`) may use CPU, CUDA or MPS. The CLI reads and writes files. `encode_frames` itself does not.

**Depends on.** T0.2, T0.3, T0.4, T0.7.

**Implements.** [encode](behaviors/encode.md) lines 8–15. [levels/l0-core](levels/l0-core.md) lines 11–24. [latent-codec](components/latent-codec.md) lines 19–23.

**Acceptance.** `python -m osnap.encode --fixture toy --out /tmp/toy.osnap` exits 0 and writes a file whose first 8 bytes are `OSNAP\r\n\x1a\n`. `python -c "from osnap.container import unpack; unpack(open('/tmp/toy.osnap','rb').read())"` exits 0.

### T0.9 `player/container.mjs`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: a JS CRC or endian mismatch with T0.2 would make a valid file look corrupt.

**Module.** `player/container.mjs`

**Pure interface.** `unpack(buffer) -> {header, weights, gops, audio}` and `gopForFrame(index, i)`.

**Side effects.** None. Fetch and FileReader live in `player/io.mjs`.

**Depends on.** T0.2.

**Implements.** [container](components/container.md) lines 39–43, 51–56. [playback](behaviors/playback.md) lines 10–12. [player](components/player.md) lines 16–17, 22.

**Acceptance.** `node --test tests/player_container.test.mjs` exits 0. The test unpacks a file written by T0.2 or T0.8 and checks magic, frame count, and that a flipped byte throws.

### T0.10 `player/decode_cpu.mjs`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: JS float32 convolution can drift from the Python referee; the test must state the allowed RGB error once measured.

**Module.** `player/decode_cpu.mjs`

**Pure interface.** `decodeLatents(weights, latents, header) -> rgbaOrRgb`.

**Side effects.** None. Canvas painting is T0.12.

**Depends on.** T0.4, T0.9.

**Implements.** [player](components/player.md) lines 11, 19, 34. [constraints](constraints.md) lines 16–18. [reference-decoder](components/reference-decoder.md) lines 32–34. Conformance L0-8 ([conformance](behaviors/conformance.md) line 20).

**Acceptance.** `node --test tests/player_cpu.test.mjs` exits 0. Expected shape: CPU decode of the L0 fixture returns `frame_count` frames; max abs RGB error against T0.5 is reported, not hidden.

### T0.11 `player/gpu.mjs`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium risk: headless Chrome may lack WebGPU; the test must record that and still pass the CPU path.

**Module.** `player/gpu.mjs`

**Pure interface.** `decodeLatentsGpu(device, weights, latents, header) -> frames`. Device request is an adapter function in the same file’s edge, not inside the shader math.

**Side effects.** WebGPU device, buffers and queue stay in this adapter.

**Depends on.** T0.10.

**Implements.** [player](components/player.md) lines 9–11, 18. [constraints](constraints.md) line 18. [playback](behaviors/playback.md) line 14.

**Acceptance.** `node --test tests/player_webgpu.test.mjs` exits 0. If WebGPU is missing, the test prints `webgpu: unavailable` and checks that the CPU path still returns frames. If WebGPU is present, it reports max abs RGB error against T0.5.

### T0.12 `player/paint.mjs`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: a blank canvas can look like a player bug or a decode bug; the test must dump canvas stats.

**Module.** `player/paint.mjs`

**Pure interface.** `frameToImageData(rgb, width, height) -> ImageData` is pure. `paint(canvas, imageData)` is the DOM edge.

**Side effects.** Canvas, `requestAnimationFrame`, file input, and CSP headers live in the player page and this adapter.

**Depends on.** T0.8, T0.10.

**Implements.** [player](components/player.md) lines 15–22, 29–35, 37–41. [playback](behaviors/playback.md) lines 8–16, 18–22. [constraints](constraints.md) lines 5–13. Conformance L0-7, L0-9, L0-10 ([conformance](behaviors/conformance.md) lines 19, 21–22).

**Acceptance.** `node --test tests/player_chrome.test.mjs` exits 0. Headless Chrome opens the player with the T0.8 fixture. Expected shape: canvas is not a single flat colour; a `.js` payload is refused and not executed; an unknown `model_id` is refused by name.

### T0.13 `osnap.bench`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: H.264 may beat a tiny VAE; the record must show the loss if that is the measurement.

**Module.** `osnap.bench`

**Pure interface.** `report(osnap_bytes, h264_bytes, src_frames, osnap_frames, h264_frames) -> dict` with keys `psnr`, `ssim`, `bpp`, `nbytes` for each codec.

**Side effects.** ffmpeg H.264 encode and decode live in `osnap.media`. The bench writes `benchmarks/out/`.

**Depends on.** T0.5, T0.6, T0.8.

**Implements.** [constraints](constraints.md) line 24. [levels/l0-core](levels/l0-core.md) line 9. Conformance L0-11 ([conformance](behaviors/conformance.md) line 23).

**Acceptance.** `python -m osnap.bench --fixture toy` exits 0 and prints a table with `.osnap` size, H.264 size, PSNR, SSIM and bits per pixel for both. Raw output is committed under `benchmarks/out/`. No win is claimed unless the numbers show it.

## L1 — jerk model

L1 starts only after L0 is done. The motion model is the jerk model.

### T1.1 `osnap.jerk`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, high risk: latents may not be smooth enough for a cubic fit to beat storing every frame.

**Module.** `osnap.jerk`

**Pure interface.** `fit(latents) -> (z0, v, a, j, order)` and `reconstruct(z0, v, a, j, residuals, n) -> latents`.

**Side effects.** None.

**Depends on.** T0.13.

**Implements.** [jerk-model](components/jerk-model.md) lines 9–13, 17–20, 27–34. [levels/l1-temporal](levels/l1-temporal.md) lines 11–24. Conformance L1-1, L1-2, L1-5 ([conformance](behaviors/conformance.md) lines 30–31, 34).

**Acceptance.** `python -m pytest tests/test_jerk.py -q` exits 0. Expected shape: reconstruct recovers stored residuals within quantization; a frame under the threshold stores no residual; orders 0, 1, 2 and 3 each round-trip.

### T1.2 L1 container

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: an L0 reader must refuse level 1; a silent accept would play garbage.

**Module.** `osnap.container`

**Pure interface.** The T0.2 `pack` / `unpack` pair, extended to level 1 GOP payloads. An L0-only unpack still refuses `level > 0`.

**Side effects.** None.

**Depends on.** T0.2, T1.1.

**Implements.** [container](components/container.md) lines 11, 55. [jerk-model](components/jerk-model.md) line 35. [levels/l1-temporal](levels/l1-temporal.md) lines 35–39. Conformance L1-3, L1-4 ([conformance](behaviors/conformance.md) lines 32–33).

**Acceptance.** `python -m pytest tests/test_container_l1.py -q` exits 0. Expected shape: L1 pack/unpack is identity; an L0 unpack of that file raises; seek to a mid-GOP frame names only that GOP.

### T1.3 L1 reference decode

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: reconstruct-then-decode must stay deterministic.

**Module.** `osnap.reference`

**Pure interface.** The T0.5 `decode` pair, accepting level 1 unpacked files.

**Side effects.** None.

**Depends on.** T0.5, T1.2.

**Implements.** [reference-decoder](components/reference-decoder.md) lines 10, 16, 26–27. [levels/l1-temporal](levels/l1-temporal.md) line 22.

**Acceptance.** `python -m pytest tests/test_reference_l1.py -q` exits 0. Expected shape: two L1 decodes match exactly; frame count matches the header.

### T1.4 L1 encode

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, high risk: residual threshold choice dominates file size.

**Module.** `osnap.encode`

**Pure interface.** `encode_frames(..., level=1) -> bytes`.

**Side effects.** Same adapters as T0.8.

**Depends on.** T0.8, T1.2.

**Implements.** [encode](behaviors/encode.md) line 12. [levels/l1-temporal](levels/l1-temporal.md) lines 1–3.

**Acceptance.** `python -m osnap.encode --level 1 --fixture toy --out /tmp/toy-l1.osnap` exits 0. Unpacking reports `level == 1`.

### T1.5 L1 player

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: the player must rebuild latents before the L0 decoder.

**Module.** `player/decode_cpu.mjs`

**Pure interface.** CPU decode accepts L1 GOPs, reconstructs latents, then runs the T0.10 decoder.

**Side effects.** Same player edges as T0.12.

**Depends on.** T0.10, T1.3.

**Implements.** [playback](behaviors/playback.md) line 14. [seeking](behaviors/seeking.md) line 12. [player](components/player.md) line 21.

**Acceptance.** `node --test tests/player_l1.test.mjs` exits 0. Headless Chrome paints the T1.4 fixture. An L0-only player build refuses that file.

### T1.6 L1 versus L0 record

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, high risk: the measurement may show L1 is larger; that result still closes the task.

**Module.** `osnap.bench`

**Pure interface.** The T0.13 report, plus L0 vs L1 size and PSNR.

**Side effects.** Writes `benchmarks/out/`.

**Depends on.** T0.13, T1.4.

**Implements.** [levels/l1-temporal](levels/l1-temporal.md) line 9. Conformance L1-6, L1-7 ([conformance](behaviors/conformance.md) lines 35–36).

**Acceptance.** `python -m osnap.bench --fixture toy --compare l0,l1` exits 0 and prints size and PSNR for both. If L1 is not smaller at equal PSNR, the output says so.

## L2 — streaming, progressive decode, quality tiers

### T2.1 `osnap.layers`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium-high risk: a wrong layer dependency graph would make a prefix undecodable.

**Module.** `osnap.layers`

**Pure interface.** `pack_layers(gops_by_layer) -> bytes` and `unpack_layers(data) -> tables`.

**Side effects.** None.

**Depends on.** T1.6.

**Implements.** [layers](components/layers.md) lines 9–12, 16–19, 27–31. [container](components/container.md) line 36. [levels/l2-scalable](levels/l2-scalable.md) lines 13–17. Conformance L2-7 ([conformance](behaviors/conformance.md) line 48).

**Acceptance.** `python -m pytest tests/test_layers.py -q` exits 0. Expected shape: layer tables round-trip; an L1 unpack refuses level 2.

### T2.2 progressive reference decode

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium risk: “refinement never hurts” needs the metric named in the L2 open question.

**Module.** `osnap.reference`

**Pure interface.** `decode_prefix(data: bytes, nbytes: int) -> frames` and `decode_layer(unpacked, spatial, temporal) -> frames`.

**Side effects.** None.

**Depends on.** T1.3, T2.1.

**Implements.** [progressive-decode](behaviors/progressive-decode.md) lines 8–14, 16–19. [layers](components/layers.md) lines 19, 27–29. Conformance L2-1, L2-2, L2-3 ([conformance](behaviors/conformance.md) lines 42–44).

**Acceptance.** `python -m pytest tests/test_progressive.py -q` exits 0. Expected shape: a declared prefix yields full-size pictures; each further complete layer does not worsen the declared agreement metric; a mid-layer prefix does not paint that partial layer.

### T2.3 bitrate tiers

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: two names for the same bytes would fake a tier.

**Module.** `osnap.layers`

**Pure interface.** `select_tier(tables, name) -> layer set`.

**Side effects.** None.

**Depends on.** T2.1.

**Implements.** [layers](components/layers.md) lines 11, 18. [levels/l2-scalable](levels/l2-scalable.md) line 19. Conformance L2-4 ([conformance](behaviors/conformance.md) line 45).

**Acceptance.** `python -m pytest tests/test_tiers.py -q` exits 0. Expected shape: the fixture names at least two tiers; selecting each changes the layers decoded or the bytes named.

### T2.4 Range seeking

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: a server that ignores Range would still play, and L2-5 would be unmet.

**Module.** `player/io.mjs`

**Pure interface.** `gopRange(index, gop_i) -> {offset, nbytes}` is pure. `fetchRange(url, range)` is the network edge.

**Side effects.** HTTP Range requests live only in this adapter.

**Depends on.** T0.12, T2.1.

**Implements.** [seeking](behaviors/seeking.md) lines 9–13, 19. [levels/l2-scalable](levels/l2-scalable.md) line 23. Conformance L2-5 ([conformance](behaviors/conformance.md) line 46).

**Acceptance.** `node --test tests/player_range.test.mjs` exits 0. Expected shape: with header and index in hand, one Range read of a GOP is enough to decode that GOP. If the test server cannot Range, the test fails rather than falling back.

### T2.5 content-addressed tiny and large decoders

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium risk: two decoders that disagree beyond tolerance cannot share a latent layout claim.

**Module.** `osnap.model`

**Pure interface.** `content_hash(weight_bytes) -> sha256` and `check_hash(weight_bytes, expected) -> bool`.

**Side effects.** Optional weight-store reads live in an adapter, not in `model.py`.

**Depends on.** T0.1, T0.5.

**Implements.** [model-block](components/model-block.md) lines 12, 19–20, 31, 33. [levels/l2-scalable](levels/l2-scalable.md) line 21. Conformance L2-6, L2-8 ([conformance](behaviors/conformance.md) lines 47, 49).

**Acceptance.** `python -m pytest tests/test_model_hash.py -q` exits 0. Expected shape: hash mismatch is refused; tiny and large fixture decoders each stay within their declared tolerance of their own reference path.

### T2.6 player WASM fallback

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium risk: WASM must ship with the player, never inside the video. If no WASM build exists, this task stays tagged and the CPU fallback remains the L0 path.

**Module.** `player/wasm.mjs`

**Pure interface.** `decodeLatentsWasm(instance, weights, latents, header) -> frames`.

**Side effects.** WASM instantiate lives in this adapter. The `.osnap` file still carries no WASM.

**Depends on.** T0.10.

**Implements.** [player](components/player.md) lines 9, 19. [constraints](constraints.md) lines 13, 18. [playback](behaviors/playback.md) line 20.

**Acceptance.** `node --test tests/player_wasm.test.mjs` exits 0. If the WASM build is absent, the test prints `wasm: not built` and checks the CPU path. If present, it reports error against T0.5. A fixture whose payload is WASM is refused.

## L3 — generative playback, edit, fabric Witness

### T3.1 `osnap.generative`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Very high difficulty, high risk: an upscaler can invent a face or a caption.

**Module.** `osnap.generative`

**Pure interface.** `upscale(weights, frame) -> frame` and `interpolate(weights, a, b, t) -> frame`. Enable flag defaults off until the owner decides otherwise.

**Side effects.** GPU playback of these models lives in the player adapter. Weights are data.

**Depends on.** T2.6.

**Implements.** [generative](components/generative.md) lines 9–18, 26–30. [levels/l3-generative](levels/l3-generative.md) line 13. Conformance L3-1, L3-2 ([conformance](behaviors/conformance.md) lines 55–56).

**Acceptance.** `python -m pytest tests/test_generative.py -q` exits 0. Expected shape: with generative stages off, L3 decode of an L2 fixture matches L2 decode; with stages on, the player marks frames as synthesized.

### T3.2 splice and blend

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Moderate difficulty, medium risk: splicing mismatched `model_id` files must refuse.

**Module.** `osnap.edit`

**Pure interface.** `splice(files, ranges) -> bytes` and `blend(latents_a, latents_b, alpha) -> latents`.

**Side effects.** Reading and writing `.osnap` paths live in the CLI adapter.

**Depends on.** T2.6.

**Implements.** [latent-edit](components/latent-edit.md) lines 15–17, 25–29. [levels/l3-generative](levels/l3-generative.md) line 15. Conformance L3-3, L3-4 ([conformance](behaviors/conformance.md) lines 57–58).

**Acceptance.** `python -m pytest tests/test_edit.py -q` exits 0. Expected shape: splice of two fixtures that share `model_id` unpacks and GOP count equals the kept ranges; blend of aligned latents decodes without a shape error; mismatched `model_id` raises.

### T3.3 content seek

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, medium risk: the embedding source is still an open question.

**Module.** `osnap.edit`

**Pure interface.** `content_seek(keys, query) -> frame_index`.

**Side effects.** None.

**Depends on.** T3.2.

**Implements.** [latent-edit](components/latent-edit.md) lines 14, 28, 33. [seeking](behaviors/seeking.md) line 13. Conformance L3-5 ([conformance](behaviors/conformance.md) line 59).

**Acceptance.** `python -m pytest tests/test_content_seek.py -q` exits 0. Expected shape: a declared query returns a frame index inside the file.

### T3.4 `osnap.fabric`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** Very high difficulty, high risk: a fabric decode that skips the referee can report AGREE without a check.

**Module.** `osnap.fabric`

**Pure interface.** `verify(reference_frames, target_frames, tolerance) -> Witness` with status AGREE, DISAGREE, or unverified. Placement on ocompute is an adapter.

**Side effects.** ocompute runtime, network and GPU live in the adapter. Missing ocompute disables this task only.

**Depends on.** T2.6.

**Implements.** [fabric](components/fabric.md) lines 9–18, 26–31. [constraints](constraints.md) line 26. [levels/l3-generative](levels/l3-generative.md) line 17. Conformance L3-6 ([conformance](behaviors/conformance.md) line 60).

**Acceptance.** `python -m pytest tests/test_fabric.py -q` exits 0, or skips with `needs ocompute` if ocompute is absent. Expected shape: Witness is AGREE against the reference decoder, or DISAGREE with a named discrepancy; a skipped check is unverified, never AGREE.

## L3 last — 3D and volumetric

### T3.5 `osnap.volumetric`

**Status.** UNVERIFIED / not started.

**Difficulty and risk.** High difficulty, high risk: this task only adds parse and refuse points; a 3D decoder is out of scope until a fixture exists.

**Module.** `osnap.volumetric`

**Pure interface.** `parse_box(data) -> box or None` and `refuse_unknown(kind, reader_level)`.

**Side effects.** None.

**Depends on.** T3.4.

**Implements.** [volumetric](components/volumetric.md) lines 9–16, 24–27. [levels/l3-generative](levels/l3-generative.md) line 19. Conformance L3-7, L3-8 ([conformance](behaviors/conformance.md) lines 61–62).

**Acceptance.** `python -m pytest tests/test_volumetric.py -q` exits 0. Expected shape: a 2D file with no volumetric box still unpacks; an unknown kind is refused or skipped by reader level and does not execute.

## Out of scope for every task in this file

- shipping decoder code inside the `.osnap` file
- treating snap as a stored L1 term; L1 stores jerk, and snap stays in the residual
- starting a later level while an earlier level’s tasks are still UNVERIFIED
