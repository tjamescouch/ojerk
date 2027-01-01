# constraints

## packaging and security

> An `.ojerk` file is data. It must not contain JavaScript, HTML, WebAssembly, or any other executable decoder. Playback is performed only by a fixed trusted player that the user opened on purpose.

- refuse a file whose magic is not `OJERK\r\n\x1a\n`
- refuse an unknown container `version` or a `level` above the reader’s level
- refuse an unknown `model_id` unless the model block’s content hash matches weights the player already trusts
- never `eval` file bytes, never insert file bytes as script, never compile file bytes as WASM
- the player page’s Content-Security-Policy forbids `unsafe-eval` and inline script
- weights and latents are untrusted numeric inputs to a fixed decoder; they are not a sandbox escape by themselves, and the player still bounds tensor sizes from the header before allocating
- a WASM decoder, when present, ships with the player and is versioned with the player, never inside the video

## what “plays in any browser” means

- L0 playback works with the CPU fallback when WebGPU is missing
- WebGPU is the preferred decode path; WASM is the preferred fallback once a player WASM build exists; JavaScript CPU is the fallback that must exist at L0
- no native codec install is required
- audio in L0 is an opaque placeholder: stored, checksummed, and ignored by the picture path

## honesty

- a rate–distortion comparison against H.264 reports measured PSNR, SSIM, bits per pixel and file sizes; it does not claim a win that was not measured
- generative playback, when enabled, is visible as generative: the player can say that a frame was synthesized
- a Witness that cannot check a decode says so; it does not report AGREE
- open research questions stay tagged `[unclear: …]` until a measurement or a decision closes them

## levels

- implement and test levels in order L0, L1, L2, L3
- a level depends only on the levels below it
- a level is done only when every exit claim in its level file and in [conformance](behaviors/conformance.md) holds
- do not start L1 work in a change that still fails L0

## stack, when implementation starts

- specification files live in `owl/`, lowercase markdown, linked from [product.md](product.md)
- the reference packer, unpacker and decoder are pure functions; I/O, GPU and ffmpeg stay at the edges
- the browser player is plain ES modules and HTML, no bundler required
- Python 3.10 or later for the reference tools
- ffmpeg is used to read ordinary video and to make the H.264 comparison; it is not required to play `.ojerk`

## naming

- the project, package, magic and extension use `ojerk` / `.ojerk`
- `model_id` strings are stable once published; a new decoder is a new id
