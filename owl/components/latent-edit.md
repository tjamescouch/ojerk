# latent-edit

L3 operations on latents: seek by content, splice GOP ranges, and blend in latent space.

`[not-implemented: specification only; L3 follows L2]`

## State

- GOP key latents, already in the file from L1
- optional content embedding per GOP
- edit lists that name source files and GOP ranges

## Capabilities

- seek to the GOP whose key latent or embedding is nearest a query under a declared distance
- splice: write a new file whose GOP sequence concatenates ranges of source files that share a `model_id`
- blend: interpolate two aligned latent sequences, then decode

## Interfaces

- **exposes:** content seek, splice, blend
- **depends on:** [jerk-model](jerk-model.md), [container](container.md), [model-block](model-block.md)

## Invariants

- splice and blend refuse mismatched `model_id` or latent shape
- edited files remain data-only `.osnap` files
- content seek returns a frame index that [seeking](../behaviors/seeking.md) can open
- blend happens in latent space, then the ordinary decoder paints; it does not average RGB as the definition of blend

## Open questions

- `[unclear: is content-seek an embedding stored in the file, or computed by the player from key latents?]`
