# volumetric

L3 extension points for 3D pictures and latent vector fields, unused by the 2D player until a later revision fills them.

`[not-implemented: specification only; L3 follows L2]`

## State

- optional volumetric box after the L2 tables: kind, grid shape, latent layout
- 2D files omit the box

## Capabilities

- parse a file that has no volumetric box as ordinary 2D
- refuse or skip an unknown volumetric kind according to the reader’s level
- reserve kind `1` for a dense 3D latent grid and kind `2` for a latent vector field `[unclear: are kinds 1 and 2 the right first volumetric layouts?]`

## Interfaces

- **exposes:** optional volumetric box parse
- **depends on:** [container](container.md), [layers](layers.md)

## Invariants

- a 2D L3 player still plays a 2D file
- a volumetric box does not change L0–L2 layout of a 2D file
- no volumetric claim is made until a fixture and a decoder exist

## Open questions

- `[unclear: are volumetric latents a new level L4 once the 2D stack is real, rather than part of L3?]`
