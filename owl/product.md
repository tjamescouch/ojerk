# osnap

A browser-native video format that stores pictures as variational-autoencoder latents, models each GOP’s latent trajectory by its derivatives through jerk, and plays from a data-only `.osnap` file in a fixed trusted player.

The name is jerk, the third derivative of position. In this codec that is literal: a GOP carries a keyframe latent and the velocity, acceleration and jerk of the latent path, and stores a residual only where that motion model fails. The ambition is staged. A reader of this spec can stop at any level and still have a complete, testable system.

This repository currently holds the specification only. Every component and behavior file is tagged `[not-implemented]` until a later change builds it. The training pipeline and the player are out of scope for the spec review.

## Levels

Build and test in this order. Each level is independently implementable and testable, and depends only on the levels before it in this table. Difficulty and risk are estimates for one engineer who already has the earlier levels; they are not measurements.

| Level | Name | Difficulty and risk | Depends on | Done when |
|---|---|---|---|---|
| [L0](levels/l0-core.md) | Core container and per-frame VAE | Moderate difficulty, medium risk: a tiny VAE may lose to H.264 on rate–distortion, and that loss must be reported rather than hidden | nothing | A data-only `.osnap` round-trips, a reference decoder reconstructs frames, a trusted browser player paints them, and a matched-size H.264 comparison is recorded |
| [L1](levels/l1-temporal.md) | Temporal jerk model | High difficulty, high risk: VAE latents may not be smooth enough for a cubic model to beat storing every frame | L0 | GOPs store key latents plus velocity, acceleration and jerk; residuals appear only where the model misses; seek still lands on a GOP; size and PSNR against the L0 encoding of the same clip are recorded, including a loss if that is what the numbers show |
| [L2](levels/l2-scalable.md) | Scalable layers and streaming | High difficulty, medium-high risk: progressive layers and in-file bitrate tiers can fight the jerk model if the dependency graph is wrong | L1 | A coarse preview decodes from a prefix of the file, refinement is monotonic as bytes arrive, one file carries more than one bitrate tier, and a Range request can fetch one GOP |
| [L3](levels/l3-generative.md) | Generative playback, editing, fabric decode, volumetric points | Very high difficulty, high risk: generative frames can invent detail, distributed decode can silently diverge, and volumetric latents are still a research surface | L2 | Optional generative upscaling and interpolation are flagged and bounded; latent splice, blend and content-seek work on declared fixtures; an ocompute Witness can AGREE or DISAGREE a decode against the reference; 3D extension points parse and refuse cleanly when unused |

An L0 reader refuses a file whose level is above 0. An L1 reader accepts levels 0 and 1. The same rule holds at L2 and L3. A lower-level reader never has to understand a higher-level box.

## Components

- [container](components/container.md) — binary `.osnap` layout, versioning, GOP index, audio placeholder, checksums
- [model-block](components/model-block.md) — versioned decoder identity and weights; content-addressed and multi-size from L2
- [latent-codec](components/latent-codec.md) — per-frame VAE latents, quantization, GOP chunks
- [jerk-model](components/jerk-model.md) — keyframe latents and Taylor terms through jerk, residuals where the model fails
- [reference-decoder](components/reference-decoder.md) — deterministic CPU decode used as the referee
- [player](components/player.md) — fixed trusted browser player; data-only files; WebGPU with WASM or CPU fallback
- [layers](components/layers.md) — spatial and temporal layers, progressive decode, bitrate tiers, Range seeking
- [generative](components/generative.md) — optional upscaling and frame interpolation at playback
- [latent-edit](components/latent-edit.md) — content seek, splice and blend in latent space
- [fabric](components/fabric.md) — encode and decode across ocompute, checked by a Witness
- [volumetric](components/volumetric.md) — 3D and vector-field extension points

## Behaviors

- [encode](behaviors/encode.md) — from frames to a levelled `.osnap` file
- [playback](behaviors/playback.md) — open, decode, paint, and refuse
- [seeking](behaviors/seeking.md) — random access by frame, and later by content
- [progressive-decode](behaviors/progressive-decode.md) — preview first, refine as bytes arrive
- [conformance](behaviors/conformance.md) — the claims each level must pass, written as tests

## Tasks

See [tasks.md](tasks.md) — one-PR slices, L0 playback first, volumetric last. Every task is UNVERIFIED and not started.

## Constraints

See [constraints.md](constraints.md).

## Packaging decision

The owner asked whether the file could be `.js`. It could play, and it is the wrong container.

A `.js` or HTML-wrapped video is a program. Opening it runs whatever the file contains. Base64 inflates the payload by one third. A JavaScript engine must parse the whole source before the first frame. Seeking and HTTP Range requests do not apply to a script. The decoder would be copied into every file.

An `.osnap` file is data: header, model identity, weights, latents, index, checksums. The decoder is a fixed player the user chose to open, the way a browser’s H.264 decoder is the codec for `.mp4`. Weights travel with the file so playback needs no codec install. Code does not. [container](components/container.md) and [player](components/player.md) carry this rule. [constraints.md](constraints.md) states it as a blockquote.

“Self-contained” here means the bits required to turn latents into frames travel with the file. It does not mean the file is the player.
