# progressive-decode

Paint a coarse preview from a prefix of an L2 file, then refine as more bytes arrive.

`[not-implemented: specification only; L2 follows L1]`

## Flow

1. Read header, model block and index.
2. As soon as GOP layer 0 of the first GOP is present, decode and paint.
3. As finer layers arrive, decode again and replace the canvas.
4. If bytes stop, keep showing the best layer fully received.
5. A bitrate tier selects which layers are requested.

## Failure modes

- **Prefix ends mid-layer:** do not paint that partial layer; keep the previous complete layer.
- **L0 or L1 file:** progressive layer refinement does not apply; play GOP by GOP.
- **Refinement disagrees with the full decode beyond the declared metric:** L2 conformance fails.
