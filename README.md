# Lossless audio · benchmark runner

Audio comparisons with FLAC, WavPack and Monkey’s Audio, plus DCXA tests.

**[DCXA measurements and usage](https://github.com/sofffik/ffmpeg-dcx/blob/main/docs/DCXA.md)**

This repository runs measurement jobs through [GitHub Actions](https://github.com/sofffik/audio-bench-runner/actions).
For software and installation instructions, use the project links below.

## Why the payload is encrypted

`payload.enc` holds the benchmark scripts and the codec build under test. It is encrypted with AES-256 and unpacked
inside the job from a repository secret, because the code it measures is not published yet while the method is still
being written up. The workflow in `.github/workflows/` is plain text: it unpacks the payload, runs it under a time
limit, and uploads the output as a build artifact. Nothing is sent anywhere else.

## Related projects

- **[ffmpeg-dcx](https://github.com/sofffik/ffmpeg-dcx)** — lossless video (dcxv), audio (dcxa) and 32-bit float depth (dcx), with measurements under `research/`
- **[mlcodec](https://github.com/sofffik/mlcodec)** — lossless compression for model weights, checkpoints, fine-tunes and GGUF repositories

Author: Sofia Budman ([sofffik](https://github.com/sofffik)).
