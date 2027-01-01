# container

Binary `.ojerk` layout: preamble, header, model block, GOP index, latent chunks, audio placeholder, and CRC-32 checksums.

`[not-implemented: specification only; implementation follows spec review]`

## State

- magic `OJERK\r\n\x1a\n` (8 bytes). The `\r\n\x1a\n` trailer is the PNG trap: a file rewritten as text will not match
- `version` `u16`, starting at 1
- `level` `u8`, 0 to 3
- `flags` `u8`, bit 0 set when the audio placeholder is non-empty
- picture `width`, `height`, `fps_num`, `fps_den`, `frame_count`, `gop_frames`
- `latent_c`, `latent_h`, `latent_w`
- `model_id` UTF-8
- GOP index: for each GOP, byte offset, byte length, first frame, frame count, CRC-32
- audio placeholder bytes
- CRC-32 of weights, of each GOP, of audio, and of the whole file

All integers are little-endian. CRC-32 is ISO 3309, the zlib polynomial.

## Layout

```
[preamble]
[header]
[model block]
[index]
[GOP 0] ... [GOP n-1]
[audio]
[file CRC-32]
```

The index sits after the model block so a player can read preamble, header, model and index, then fetch one GOP. Offsets in the index are from the start of the file.

L2 may insert layer tables after the index. An L0 reader never sees those files, because it refuses `level > 0`.

## Capabilities

- pack a header, model block, GOP list and audio bytes into one file
- unpack and refuse truncated, corrupt, or unknown files by name
- look up the GOP that covers frame `i` from the index alone
- skip the audio placeholder after checking its CRC

## Interfaces

- **exposes:** pack, unpack, index lookup, checksum verify
- **depends on:** [model-block](model-block.md), [latent-codec](latent-codec.md); from L1 also [jerk-model](jerk-model.md); from L2 also [layers](layers.md)

## Invariants

- pack then unpack recovers header fields, weights, GOP payloads and audio bytes
- a one-bit flip in the file fails the file CRC or a section CRC
- GOP `first_frame` values cover `0 .. frame_count` with no gap and no overlap
- a reader of level `L` refuses `level > L` and accepts `level <= L`
- the file contains no executable decoder
- version 1 L0 GOP payload is `f32 scale` then `int8` latents for `n_frames * latent_c * latent_h * latent_w` values

## Exact L0 header fields

> After the preamble, the L0 header is: width u16, height u16, fps_num u16, fps_den u16, frame_count u32, gop_frames u16, pix_fmt u8 (0 = RGB8), latent_fmt u8 (0 = int8), latent_c u16, latent_h u16, latent_w u16, model_id_nbytes u16, model_id bytes, weights_nbytes u32, weights_crc32 u32, audio_nbytes u32, audio_crc32 u32.

Preamble, 32 bytes: magic 8, version u16, level u8, flags u8, header_nbytes u32, index_offset u64, reserved u32 = 0.

Index: n_gops u32, then 24-byte entries: offset u64, nbytes u32, first_frame u32, n_frames u16, reserved u16 = 0, crc32 u32.
