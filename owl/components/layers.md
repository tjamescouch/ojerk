# layers

L2 spatial and temporal layers, nested bitrate tiers, and progressive refinement inside one `.osnap` file.

`[not-implemented: specification only; L2 follows L1]`

## State

- spatial layer count and, for each layer, latent grid size
- temporal layer count and the frame stride of each
- tier table: named operating points and the layers they include
- dependency: layer `k` may be decoded only after layer `k-1` of the same GOP is present

## Capabilities

- encode coarse and fine latents for one clip
- decode up to a chosen spatial and temporal layer
- pick a bitrate tier from a declared policy
- treat a prefix that ends on a layer boundary as a valid coarser decode

## Interfaces

- **exposes:** layer tables, tier table, decode-to-layer
- **depends on:** [jerk-model](jerk-model.md), [latent-codec](latent-codec.md), [container](container.md)

## Invariants

- layer 0 of every GOP is sufficient to paint a picture of the full frame size, possibly soft
- adding a finer layer does not require re-fetching a coarser layer already held
- a lower-level reader refuses an L2 file
- temporal layer 0 frames remain seek points together with GOP keyframes

## Open questions

- `[unclear: is the coarse picture produced by decoding a smaller latent and scaling, or by a decoder trained for each layer?]`
