# playback

Open a data-only `.ojerk` file in the trusted player and paint frames.

`[not-implemented: specification only; implementation follows spec review]`

## Flow

1. The user opens the player, then chooses a file. The file is not itself the player.
2. The player reads the preamble and refuses bad magic, version, or a level above its own.
3. The player reads the header, model block and index, checking CRCs.
4. The player refuses an unknown `model_id`.
5. For each GOP in order, or from a seek point, the player dequantizes latents, applies the jerk model from L1 up, runs the decoder on WebGPU or the fallback, and paints RGB to the canvas at the file’s frame rate.
6. Audio bytes, if present, are ignored by the L0 picture path after the audio CRC matches.

## Failure modes

- **Checksum mismatch:** stop; show that the file is corrupt.
- **Unknown model:** stop; name the `model_id`.
- **WebGPU missing:** use WASM if the player ships it, else CPU.
- **File is JavaScript or HTML:** it is not an `.ojerk` file; refuse.
- **Level too high:** refuse; say which level the player implements.
