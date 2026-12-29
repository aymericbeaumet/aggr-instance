---
title: 'Show HN: Stem Fission, a new music source separation model'
link: https://github.com/facebookresearch/stem-fission
source: hnrss-org
published: 2026-12-28T21:28:47Z
updated: 2026-12-28T21:28:47Z
first_seen: 2026-12-29T10:44:44.313840065Z
authors:
- Reubend
summary: 'Hello all! I’m Reuben, and I lead the team that made Stem Fission, a new music source separation model. It takes a song and separates out the vocals/drums/bass/other instruments inside of it. Some of you might remember Demucs, a previous separation model published by Meta (although that was made by a different team). The field has advanced a lot since that was published, and we worked hard to see how far we could push the quality boundary now. Stem Fission achieves a new state-of-the-art result on the MUSDB18-HQ benchmark. But the result I''m personally most excited about is from our blind listening test. We collected hundreds of ratings from human listeners on the quality of vocal stems, and people rated the outputs of our model just as highly as the ground truth stems (and much higher than prior models). We recently published a research paper on this, and now we’re extremely happy to be open sourcing the weights + inference code under the MIT license! I''d love to hear what you think, what you end up using it for, and if it falls short of other models for anything. Happy to answer questions! Paper: https://arxiv.org/abs/2612.27694 GitHub: https://github.com/facebookresearch/stem-fission Hugging Face: https://huggingface.co/facebook/stem-fission Comments URL: https://news.ycombinator.com/item?id=51094636 Points: 116 # Comments: 33'
content: extracted
html: 2026-12-28-show-hn-stem-fission-a-new-music-source-separation-model.html
remote_preview:
  url: https://opengraph.githubassets.com/69fc3bd9ea8574ba9fff54eac57c5481152352d8033fedd26cf9b4c12fd150e9/facebookresearch/stem-fission
  alt: Stem Fission is a state of the art audio source separation model. It takes a song as input, and splits it into vocals, bass, drums, and other instruments. - facebookresearch/stem-fission
---

[![Stem Fission](https://github.com/facebookresearch/stem-fission/raw/main/assets/icon.svg)](https://github.com/facebookresearch/stem-fission/blob/main/assets/icon.svg)

[![arXiv: 2612.27694](https://github.com/facebookresearch/stem-fission/raw/main/assets/badge-arxiv.svg)](https://arxiv.org/abs/2612.27694) [![Hugging Face Weights](https://github.com/facebookresearch/stem-fission/raw/main/assets/badge-huggingface.svg)](https://huggingface.co/facebook/stem-fission) [![Website Demos](https://github.com/facebookresearch/stem-fission/raw/main/assets/badge-demos.svg)](https://stemfission.com/) [![License: MIT](https://github.com/facebookresearch/stem-fission/raw/main/assets/badge-license.svg)](https://github.com/facebookresearch/stem-fission/blob/main/LICENSE)

Stem Fission is a music source separation model. It takes a song and splits it into vocals, bass, drums, and other instruments. At the time of release, it's state-of-the-art, providing extremely high quality results. Human listeners rate the quality of its outputs just as highly as ground truth stems (on average).

| Model                | Input           | Stems                              | Total Parameters | Storage Needed | vRAM Needed at bf16 |
| -------------------- | --------------- | ---------------------------------- | ---------------- | -------------- | ------------------- |
| `v1-Large` (default) | Song            | `vocals`, `drums`, `bass`, `other` | 1034M            | 4.1 GB         | 7 GB                |
| `v1-Small`           | Song            | `vocals`, `drums`, `bass`, `other` | 444M             | 1.8 GB         | 4 GB                |
| `dereverb-v1-Large`  | Isolated vocals | `vocals`, `reverb`                 | 909M             | 3.6 GB         | 7 GB                |

`v1-Large` is our highest quality model. `v1-Small` is our smaller model for on-device inference, and it runs around 40x faster than the large model. Use `v1-Small` when you need fast results, or when you need to run on consumer hardware.

This repository contains the reference inference code for the model. However, inference can be optimized much further using tuned kernels (which are not provided here, but are relatively easy to create given this implementation).

## Installation

Stem Fission needs Python 3.11 or later. A GPU is strongly recommended.

Install the command-line tool with [uv](https://docs.astral.sh/uv/getting-started/installation/). This example uses Python 3.12.

```shell
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission
```

If your shell can't find `stem-fission`, run `uv tool update-shell` and restart your shell.

WAV files work out of the box. To read other formats, such as FLAC and MP3, please install the system libraries required for [TorchCodec](https://github.com/meta-pytorch/torchcodec#installing-torchcodec).

## Command Line Usage

```shell
stem-fission song.wav
```

This writes `separated/song/vocals.wav`, `drums.wav`, `bass.wav` and `other.wav` as 32-bit float files with the length and sample rate of the song. The weights are downloaded on first use.

```shell
# Separate only the vocals of several songs, faster but at a lower quality
stem-fission one.flac two.mp3 --stems vocals --quality medium

# Use the small model and choose the output directory
stem-fission song.wav --model v1-Small --output-dir stems

# Remove the reverb from isolated vocals, such as the vocals stem of the other models
stem-fission vocals.wav --model dereverb-v1-Large
```

`stem-fission --help` lists all options.

## Programmatic Usage

To use Stem Fission in Python, run `uv add` in your project directory.

```shell
uv add git+https://github.com/facebookresearch/stem-fission
```

```python
from stem_fission import StemSeparator, load_audio, save_wav

separator = StemSeparator.from_pretrained("v1-Large", stems=["vocals", "other"])
waveform, sample_rate = load_audio("song.wav")
stems = separator.separate(waveform, sample_rate)
save_wav("vocals.wav", stems["vocals"], sample_rate)
```

`waveform` is a float tensor `[channels, samples]` with one or two channels at any sample rate. The result maps the name of each stem to a stereo tensor `[2, samples]` at the same sample rate. The `other` stem of `v1-Large` and the `reverb` stem of `dereverb-v1-Large` are the residuals after subtracting the other stems, rather than a model output specifically for other instruments.

## Quality Settings

As noted above, this reference implementation is not optimized for speed, so tuned kernels can be used to speed up separation significantly. However, we do provide various quality settings here in order to control the tradeoff of quality vs speed.

Songs are separated in overlapping chunks of 8 seconds, and `v1-Large` can refine its estimates in several passes. The quality setting (`--quality`, or `quality` in Python) sets both the overlap amounts, as well as how many passes are performed:

| Quality   | Passes (`v1-Large` only) | Chunks per sample | Time for `v1-Large` | Time for `v1-Small` |
| --------- | ------------------------ | ----------------- | ------------------- | ------------------- |
| `medium`  | 1                        | 2                 | 1×                  | 1×                  |
| `high`    | 3                        | 2                 | 3×                  | 1×                  |
| `highest` | 3                        | 4                 | 6×                  | 2×                  |

`v1-Small` defaults to `medium`, while the others default to `highest`.

`v1-Large` runs one network per stem, so separating *only* the vocals (or bass, or drums) takes one third of the time. `v1-Small` separates everything jointly, so that doesn't apply for it.

## Weights

Stem Fission downloads the weights it needs from [Hugging Face](https://huggingface.co/facebook/stem-fission) on first use. PyTorch caches them in `~/.cache/torch/hub/checkpoints` by default. Use `--weights-dir` (`weights_dir` in Python) to choose another directory. Any missing files are downloaded automatically.

Alternatively, you can download the files ahead of time with the optional `hf` CLI. For example, to use `v1-Small` with manually downloaded weights, you can run this:

```shell
hf download facebook/stem-fission --include "stem-fission-v1-Small-*.pt" --local-dir weights
stem-fission song.wav --model v1-Small --weights-dir weights
```

## Contributing

See [CONTRIBUTING.md](https://github.com/facebookresearch/stem-fission/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/facebookresearch/stem-fission/blob/main/CODE_OF_CONDUCT.md).

## License

The code and the weights are released under the [MIT license](https://github.com/facebookresearch/stem-fission/blob/main/LICENSE). The weights of the audio encoders (`stem-fission-*-encoder-*.pt`) are derived from [PupuM2D](https://github.com/sizigi/PupuM2D) and are also covered by its [MIT license](https://github.com/facebookresearch/stem-fission/blob/main/LICENSE_PupuM2D).

## Citation

If you use Stem Fission in your research, please cite [the paper](https://arxiv.org/abs/2612.27694):

```text-bibtex
@misc{dunn2026stemfissionsourceseparation,
      title={Stem Fission: Source Separation Using Pre-learned Embeddings},
      author={Reuben Dunn and Labinot Polisi and Zhentian Qian and Jiahui Cheng and Gene-Ping Yang},
      year={2026},
      eprint={2612.27694},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2612.27694},
}
```
