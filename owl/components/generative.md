# generative

Optional L3 playback models that upscale pictures or interpolate frames the file does not store.

`[not-implemented: specification only; L3 follows L2]`

## State

- optional upscaler weights, named by `model_id` or content hash
- optional interpolator weights
- a player flag: generative on or off, default off until the owner decides otherwise `[unclear: is generative playback default-on or default-off?]`

## Capabilities

- upscale a decoded frame to a larger canvas
- interpolate frames between two decoded frames
- run only when the player enables them
- mark output as generative while they run

## Interfaces

- **exposes:** optional post-decode stages
- **depends on:** [reference-decoder](reference-decoder.md), [player](player.md), [layers](layers.md)

## Invariants

- a file plays with generative stages off
- generative stages never run as code loaded from the video file
- with generative stages off, L3 decode of an L2 fixture matches L2 decode
- the player can say that the current frame was synthesized

## Open questions

- `[unclear: what bound against a non-generative decode is strict enough that upscaling cannot silently replace a face or a caption?]`
