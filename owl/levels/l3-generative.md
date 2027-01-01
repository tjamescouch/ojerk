# L3 generative playback, editing, fabric decode, volumetric points

Playback may synthesize detail the latents do not store. Latents become an edit and search surface. Decode may run on ocompute’s fabric and come back with a Witness. The container gains unused-until-needed points for 3D and volumetric latents.

**Difficulty and risk.** Very high difficulty, high risk: generative frames can invent detail, distributed decode can silently diverge, and volumetric latents are still a research surface.

**Depends on.** [L2](l2-scalable.md), and therefore L1 and L0.

**Exit criteria.** Every L3 claim in [conformance](../behaviors/conformance.md) holds. In short: generative upscaling and interpolation, when on, are flagged in the player and stay within a declared bound of a non-generative decode on a fixture where synthesis is off; splice, blend and content-seek succeed on declared fixtures; a fabric decode returns a Witness that AGREEs with the reference decoder or DISAGREEs by name; a file with no volumetric box still plays; a file with an unknown volumetric box is refused or skipped according to the level rule.

## What L3 adds

**Generative upscaling and interpolation.** Optional playback models may raise spatial size or invent in-between frames. They are not required to play the file. When they run, the player marks the output as generative. A conformance fixture with synthesis disabled must match L2 decode.

**Latent-space editing and search.** Seek by content uses a declared embedding of GOP key latents. Splice concatenates GOP ranges. Blend interpolates latents, then decodes. These operations write a new `.ojerk` or drive the player; they do not execute code from the file.

**Distributed encode and decode.** [ocompute](https://github.com/tjamescouch/ocompute) may place encode or decode stages on CPU, Metal, CUDA, or a browser ring. Every distributed decode can be checked against [reference-decoder](../components/reference-decoder.md). The Witness is AGREE, DISAGREE, or unverified. Exact bit match is required of the reference path; accelerator paths meet a declared numeric tolerance.

**Volumetric extension points.** A later picture type may store latent vector fields for 3D or multi-view data. L3 only requires that the container can name that extension, that a 2D player ignores or refuses it by the level rule, and that the 2D path is unchanged.

## What L3 is not

- not a claim that generative playback is the default
- not a claim that fabric decode is required to watch a file
- not a 3D codec; only the extension points
- no quantum-inspired features: this spec has no amplitude encoding, no sampler, and no claim that a quantum device is involved. If a later proposal cannot name the bits it stores and the test that checks them, it does not belong here

## Required pieces

- everything L2 requires
- [generative](../components/generative.md)
- [latent-edit](../components/latent-edit.md)
- [fabric](../components/fabric.md)
- [volumetric](../components/volumetric.md)

`[not-implemented: specification only; implementation follows spec review]`

## Open questions

- `[unclear: what bound against a non-generative decode is strict enough that upscaling cannot silently replace a face or a caption?]`
- `[unclear: is content-seek an embedding stored in the file, or computed by the player from key latents?]`
- `[unclear: which ocompute targets must a Witness cover before L3 fabric decode is done — CPU referee only, or also one accelerator?]`
- `[unclear: are volumetric latents a new level L4 once the 2D stack is real, rather than part of L3?]`
