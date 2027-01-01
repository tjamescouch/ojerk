# player

Fixed trusted browser player that opens a data-only `.osnap` file and paints frames to a canvas.

`[not-implemented: specification only; implementation follows spec review]`

## State

- the player’s own decoder code: JavaScript, WGSL, and later WASM
- unpacked file data
- chosen backend: WebGPU, else WASM if the player ships it, else CPU
- canvas of `width` by `height`

## Capabilities

- open a local or fetched `.osnap` file
- refuse files that fail [container](container.md) checks or the packaging rule
- decode with WebGPU when the browser offers it
- fall back to CPU at L0; add WASM as a player-shipped fallback when that build exists
- paint frames in order at the file’s frame rate
- seek using the GOP index
- never treat file bytes as code

## Interfaces

- **exposes:** a page that loads a file and a canvas
- **depends on:** [container](container.md), [reference-decoder](reference-decoder.md) as the referee, [model-block](model-block.md)

## Invariants

- the player does not download a decoder from the video file
- CSP forbids `unsafe-eval` and inline script
- a corrupt checksum stops playback with a visible error
- CPU fallback can play an L0 fixture without WebGPU
- headless Chrome can open the player and observe non-empty canvas pixels on the L0 fixture

## Security model

The threat is a video file that executes. Browsers already treat `.js` and HTML as programs. If `.osnap` were JavaScript, every open would be a code load. The player is therefore a separate, trusted program. The file supplies numbers. The player supplies the only decoder. Unknown model ids are refused so a file cannot point the player at a surprise architecture. Tensor sizes are taken from the header and bounded before allocation so a hostile header cannot ask for an unbounded buffer.

Weights can still be adversarial inputs: they can make ugly pictures. That is accepted. Arbitrary script is not.

## Perceptions

- playback looks like a video, not a debug dump. `[unclear: who judges, against which comparison clip, and what pass mark?]`
