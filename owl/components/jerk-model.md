# jerk-model

L1 motion model: a GOP stores a keyframe latent and the velocity, acceleration and jerk of the latent path, with residuals only where that model fails.

`[not-implemented: specification only; L1 follows L0]`

## State

- key latent `z0`, shape `(latent_c, latent_h, latent_w)`
- derivative tensors `v`, `a`, `j` of the same shape, present according to GOP order 0..3
- residual threshold
- sparse residuals `r(t)` for frames that miss the threshold
- time `t` in frames from the GOP keyframe, `t = 0 .. n_frames-1`

## Capabilities

- fit or compute `v`, `a`, `j` from the L0 per-frame latents of a GOP
- reconstruct `z_hat(t) = z0 + v t + (1/2) a t^2 + (1/6) j t^3`
- store `r(t) = z(t) - z_hat(t)` only when residual energy exceeds the threshold
- decode an L1 GOP back to per-frame float latents for the L0 decoder

## Interfaces

- **exposes:** L1 GOP pack and unpack; reconstruct latents
- **depends on:** [latent-codec](latent-codec.md), [container](container.md)

## Invariants

> `z_hat(t) = z0 + v*t + (1/2)*a*t^2 + (1/6)*j*t^3`, with missing higher derivatives treated as zero.

- jerk is the highest stored derivative
- a frame with no stored residual reconstructs as `z_hat(t)`
- a frame with a stored residual reconstructs as `z_hat(t) + r(t)` within quantization
- seeking to frame `i` needs only the GOP that covers `i`, including that GOP’s key latent and derivatives
- an L0 reader refuses an L1 file

## Why this is the codec’s signature

Pixel-space codecs predict from neighbouring blocks and frames. osnap predicts in latent space with an explicit kinematic model. Constant latents cost `z0`. Linear drift adds `v`. Smooth ease-in adds `a`. A change in acceleration adds `j`. Anything the cubic cannot say becomes a residual. The name of the project is the next derivative, snap, which the cubic leaves to the residual.

## Open questions

- `[unclear: are v, a, j quantized with the same int8 scheme as z0, or with a separate scale per derivative?]`
- `[unclear: is residual energy L2 over the latent tensor, or a decoded-picture metric?]`
