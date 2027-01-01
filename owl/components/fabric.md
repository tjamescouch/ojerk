# fabric

L3 encode and decode across [ocompute](https://github.com/tjamescouch/ocompute), with every decode checkable against the reference decoder through a Witness.

`[not-implemented: specification only; L3 follows L2]`

## State

- ocompute runtime and available backends
- reference decoder outputs for the fixture under check
- Witness records: target, tolerance, AGREE / DISAGREE / unverified

## Capabilities

- place VAE encode or decode on a healthy ocompute target
- fall back to the reference decoder when a target is missing
- verify a target’s frames against the reference decoder
- refuse to mark AGREE when no check ran

## Interfaces

- **exposes:** fabric decode returning frames plus a Witness
- **depends on:** [reference-decoder](reference-decoder.md), ocompute Witness and backends

## Invariants

- the referee is the reference decoder, never the target under test
- exact RGB8 match is required when the target claims to be the reference path
- accelerator targets meet the declared tolerance or the Witness is DISAGREE
- a missing ocompute install disables fabric decode only; local play still works
- omnicompile is not a decode runtime; it is doctrine and a compare harness. Fabric decode uses ocompute, or a later kernel path named in a revision of this file

## Open questions

- `[unclear: which ocompute targets must a Witness cover before L3 fabric decode is done — CPU referee only, or also one accelerator?]`
