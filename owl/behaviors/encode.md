# encode

Turn a clip into a levelled `.osnap` file.

`[not-implemented: specification only; implementation follows spec review]`

## Flow

1. Read frames, picture size and frame rate from the source clip.
2. Choose a level the encoder implements. L0 is required before any higher level.
3. Load or train the VAE named by `model_id`.
4. Encode each frame to a latent. L0 keeps every latent. L1 fits the [jerk-model](../components/jerk-model.md) per GOP and keeps residuals only where the model misses. L2 builds spatial and temporal layers. L3 may add content embeddings and optional generative weights, still as data.
5. Quantize, pack the [model-block](../components/model-block.md), write the [container](../components/container.md), checksum.
6. Unpack the written file and refuse to keep it if unpack fails.

## Failure modes

- **Source unreadable:** stop; write no output file.
- **Level above what the encoder implements:** refuse by name.
- **Unpack of the written file fails:** delete the output and report the checksum or layout error.
- **ffmpeg missing:** ordinary-video ingest fails; a raw-frame path may still encode.
