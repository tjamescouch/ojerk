# L0 core container and per-frame VAE

The first complete codec: a data-only `.osnap` file, a per-frame variational autoencoder, a deterministic reference decoder, and a trusted browser player.

**Difficulty and risk.** Moderate difficulty, medium risk: a tiny VAE may lose to H.264 on rate–distortion, and that loss must be reported rather than hidden.

**Depends on.** Nothing.

**Exit criteria.** Every L0 claim in [conformance](../behaviors/conformance.md) holds. In short: pack and unpack are inverses; a flipped bit fails a checksum; seek uses the GOP index; the reference decoder reconstructs frames from latents; the browser player paints those frames from a data-only file; PSNR, SSIM and bits per pixel versus H.264 at matched size are recorded for a declared clip.

## What L0 is

L0 stores one quantized latent tensor per frame. Frames are grouped into GOPs only so the index can seek. There is no motion model yet. The jerk model is L1.

A file carries:

- a header with version, level `0`, picture size, frame rate, frame count, GOP length, latent shape, and `model_id`
- a model block of decoder weights named by that `model_id`
- GOP chunks of int8 latents with a per-GOP scale
- an index of GOP offsets for seeking
- an audio placeholder
- CRC-32 checksums

The VAE encoder runs at encode time and is not needed at playback. The file carries decoder weights so a browser can play with no codec install.

## What L0 is not

- no velocity, acceleration or jerk terms
- no spatial or temporal layers
- no progressive prefix decode beyond reading the header and the first GOP
- no generative upscaling
- no distributed fabric
- no latent editing

## Required pieces

- [container](../components/container.md) version 1, level 0
- [model-block](../components/model-block.md) embedded weights
- [latent-codec](../components/latent-codec.md) per-frame latents
- [reference-decoder](../components/reference-decoder.md)
- [player](../components/player.md) CPU path required; WebGPU used when present
- [encode](../behaviors/encode.md), [playback](../behaviors/playback.md), [seeking](../behaviors/seeking.md)

All of the above are `[not-implemented: specification only; implementation follows spec review]`.

## Open questions

- `[unclear: what PSNR or SSIM gap versus H.264 at matched size is acceptable for L0 on the declared test clip?]`
- `[unclear: is the first published model_id a single tiny RGB VAE, or a family with one id per picture size?]`
