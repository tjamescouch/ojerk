# model-block

Versioned decoder identity and weights that travel with the file, or from L2 are named by content hash and shared across files.

`[not-implemented: specification only; implementation follows spec review]`

## State

- `model_id` string, for example `vae.rgb.v1`
- tensor table: name, shape, float32 values, C order
- L0: the table is embedded; `weights_crc32` covers it
- L2: optional SHA-256 of the canonical tensor table; optional second hash for a tiny decoder and a large decoder
- architecture is implied by `model_id`; the file does not carry a network graph as code

## Capabilities

- store and load named float32 tensors
- refuse a table whose byte count does not match its shapes
- L2: resolve a content hash from the file or from a player weight store
- L2: choose tiny or large decoder by player policy; both decode the same latent layout

## Interfaces

- **exposes:** model id, tensor dictionary, optional content hashes
- **depends on:** [container](container.md)

## Invariants

- weights are parameters, not a program
- an unknown `model_id` with no matching trusted hash is refused
- changing a weight changes the CRC and, at L2, the content hash
- the encoder that produced the latents is not required at playback
- a tiny decoder and a large decoder that claim the same `model_id` family consume the same latent shape

## Tensor table

```
u16 n_tensors
repeat:
  u8 name_nbytes, ASCII name
  u8 ndim
  u16 shape[ndim]
  u8 dtype (0 = float32)
  raw values
```

## Open questions

- `[unclear: is the canonical hash over the tensor table bytes, or over a sorted name-shape-value encoding?]`
