# latent-codec

Per-frame variational-autoencoder latents, quantized and packed into GOP chunks.

`[not-implemented: specification only; implementation follows spec review]`

## State

- encoder `E` mapping an RGB8 frame to a latent tensor of shape `(latent_c, latent_h, latent_w)`
- decoder `D` mapping that latent back to RGB8
- per-GOP positive `scale`
- int8 quantized latents
- GOP length `gop_frames`

L0 stores `z_q[t]` for every frame `t`. The float latent is `z_q * scale`.

## Capabilities

- train or load `E` and `D` for a declared `model_id`
- encode a clip to per-frame latents
- quantize with a per-GOP scale: `scale = max(abs(z)) / 127`, or `1` if the GOP is all zeros
- pack and unpack GOP chunks
- decode latents to frames through `D`

## Interfaces

- **exposes:** encode frames to GOP payloads; decode GOP payloads to float latents
- **depends on:** [model-block](model-block.md), [container](container.md)

## Invariants

- playback uses `D` only
- dequantized latents equal `int8 * scale`
- GOP chunks in L0 are independently decodable given the model block
- reconstruction quality is measured, not assumed: PSNR and SSIM against the source frames
- bits per pixel counts the whole `.osnap` file, including weights, unless a record says that weights were excluded and why

## Training, when implementation starts

The encoder and decoder are trained with a reconstruction loss. KL or other VAE terms are allowed. The published `model_id` freezes architecture and, for L0 embedded files, the weights that ship in the file.

## Open questions

- `[unclear: what latent shape and picture size are the first published L0 model?]`
- `[unclear: is per-GOP scale enough, or does L0 need per-channel scales?]`
