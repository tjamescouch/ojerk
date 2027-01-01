# seeking

Random access by frame, using the GOP index; from L3, also by content.

`[not-implemented: specification only; implementation follows spec review]`

## Flow

1. The player or tool has the header and index.
2. To seek to frame `i`, find the GOP whose range covers `i`.
3. Read that GOP. L0 decodes from the first frame of the GOP through `i`. L1 reconstructs from the key latent and derivatives, then decodes.
4. L2 may fetch only the layers the current tier needs.
5. L3 content seek maps a query to a frame index, then follows the same path.

## Failure modes

- **Frame index out of range:** refuse.
- **GOP CRC mismatch:** refuse that seek; do not paint a partial GOP.
- **Range request unsupported:** fall back to reading the whole file; L2 conformance that requires Range is then unmet.
