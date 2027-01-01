# L2 scalable layers and streaming

One file carries a coarse preview, finer spatial and temporal layers, and more than one bitrate tier. A player paints as soon as the prefix allows, then refines. A Range request fetches one GOP.

**Difficulty and risk.** High difficulty, medium-high risk: progressive layers and in-file bitrate tiers can fight the jerk model if the dependency graph is wrong.

**Depends on.** [L1](l1-temporal.md), and therefore L0.

**Exit criteria.** Every L2 claim in [conformance](../behaviors/conformance.md) holds. In short: decoding a declared prefix yields a playable coarse clip; each further declared byte range never decreases the reconstructed latent’s agreement with the full decode; the file names at least two bitrate tiers; fetching one GOP by Range plus the index is enough to decode that GOP; a phone-sized decoder and a desktop-sized decoder are both named by content hash.

## What L2 adds

**Spatial layers.** Latents exist at more than one resolution. Layer 0 is a coarse latent grid. Layer `k` refines layer `k-1`. A player that stops at layer 0 still shows the picture, soft.

**Temporal layers.** Layer 0 may keep every `2^k` frames. Higher temporal layers fill the gaps, using the L1 jerk model inside each span.

**Progressive decode.** The file order is: header, model block, index, then GOPs with coarse layers before fine layers. A prefix of the file is a valid coarser file.

**Bitrate tiers.** One file holds more than one operating point, either as nested layers or as named tiers that share the coarse base. The player picks a tier from bandwidth or from the user.

**Content-addressed models.** Weights may be stored in the file or named by SHA-256 and reused across files. A tiny decoder and a large decoder can both be named. The tiny one is the phone path; the large one is the desktop path. Both must decode the same latents to pictures that meet a declared tolerance against the reference decoder of that model.

**Range seeking.** The index offsets are absolute. A player that has the header and index can request one GOP.

## What L2 is not

- no generative upscaling; a coarse layer is a smaller latent, decoded by the same kind of VAE, not invented detail
- no distributed fabric requirement; L2 still plays on one machine

## Required pieces

- everything L1 requires
- [layers](../components/layers.md)
- model-block content addressing and multi-size decoders in [model-block](../components/model-block.md)
- [progressive-decode](../behaviors/progressive-decode.md)
- WASM fallback in [player](../components/player.md) if a WASM build is part of the L2 player; otherwise the CPU fallback remains required and WASM stays tagged

`[not-implemented: specification only; implementation follows spec review]`

## Open questions

- `[unclear: should bitrate tiers be nested layers only, or also independent encodings that share a model hash?]`
- `[unclear: what monotone quality metric defines “refinement never hurts” — latent L2, picture PSNR, or both?]`
- `[unclear: may a file omit embedded weights and carry only a content hash, given that playback then needs a weight store?]`
