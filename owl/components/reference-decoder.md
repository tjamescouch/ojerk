# reference-decoder

Deterministic CPU decode from an unpacked `.osnap` file to RGB frames, used as the referee for every other decode path.

`[not-implemented: specification only; implementation follows spec review]`

## State

- unpacked header, weights, GOP payloads
- float32 latent tensors after dequantization, and after the L1 jerk model when level is 1 or higher
- RGB8 frames

## Capabilities

- decode every frame of an L0 file
- from L1, rebuild latents from the jerk model, then decode
- from L2, decode a chosen spatial and temporal layer
- emit a frame hash or raw RGB for comparison

## Interfaces

- **exposes:** `decode(file) -> frames`, `decode_gop(file, gop_index) -> frames`
- **depends on:** [container](container.md), [model-block](model-block.md), [latent-codec](latent-codec.md); L1 [jerk-model](jerk-model.md); L2 [layers](layers.md)

## Invariants

- two runs of the reference decoder on the same file and the same level produce identical RGB8 bytes
- the reference path does not use WebGPU, WASM, or a generative model
- player and fabric outputs are checked against this decoder, not against each other alone
- generative L3 output is not the reference; the non-generative decode is

## Numeric rule

The reference decoder is float32 in a documented operator order: dequantize, optional jerk reconstruct, convolution, activation, clamp to RGB8. Accelerator paths may differ by a declared tolerance. The L0 conformance suite states that tolerance once it has been measured; until then the tolerance is `[unclear: what max abs RGB error is allowed between WebGPU and the reference decoder on the L0 fixture?]`.
