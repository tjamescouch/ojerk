# L1 temporal jerk model

GOPs stop storing every frame’s latent. They store a keyframe latent and the derivatives of the latent path through jerk, plus residuals only where that model fails.

**Difficulty and risk.** High difficulty, high risk: VAE latents may not be smooth enough for a cubic model to beat storing every frame.

**Depends on.** [L0](l0-core.md) only.

**Exit criteria.** Every L1 claim in [conformance](../behaviors/conformance.md) holds. In short: an L1 reader reconstructs the same per-frame latents the encoder meant, within the residual quantization; an L0 reader refuses the file; seek still decodes from the GOP keyframe; on a declared smooth clip the L1 file is smaller than the L0 file at equal reference-decoder PSNR, or the conformance record shows that it is not.

## What L1 adds

Inside a GOP of `N` frames, with `t = 0` at the keyframe and `t` counted in frames:

```
z_hat(t) = z0 + v t + (1/2) a t^2 + (1/6) j t^3
z(t)     = z_hat(t) + r(t)
```

`z0`, `v`, `a` and `j` are latent tensors of the L0 shape. `r(t)` is stored only for frames whose residual energy exceeds a threshold written in the GOP. Jerk is the highest derivative the codec stores. Snap and higher terms are not used.

The VAE decoder from L0 is unchanged. L1 is a model of how latents move, not a new picture decoder. After `z(t)` is rebuilt, L0 decode paints the frame.

Order is declared per GOP: 0 holds `z0` only (constant), 1 adds `v`, 2 adds `a`, 3 adds `j`. A GOP of one frame is order 0.

## Why derivatives

Natural motion in pixel space is often smooth. If the encoder is trained so that nearby frames land on nearby latents, the latent path is a curve, and a cubic Taylor model is a compact description of that curve. Residuals catch cuts, flashes and occlusions. Whether that bet pays is an L1 measurement, not a slogan.

## What L1 is not

- no multi-resolution layers
- no generative interpolation; skipped residual frames are reconstructed from the Taylor model, which is predictive coding, not a generative net

## Required pieces

- everything L0 requires
- [jerk-model](../components/jerk-model.md)
- container level field `1` and L1 GOP layout in [container](../components/container.md)

`[not-implemented: specification only; implementation follows spec review]`

## Open questions

- `[unclear: does a convolutional VAE trained with a temporal smoothness term make latent jerk small enough to beat L0 on natural video?]`
- `[unclear: should GOP boundaries be fixed length, or placed on cuts by residual energy?]`
- `[unclear: is a cubic Hermite spline with end keyframes a better L1 model than Taylor from one keyframe, and if so does it still belong at L1?]`
