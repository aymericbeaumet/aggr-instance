---
title: 'Meta''s Universal Brain Model: one encoder for five brain devices, 113k hours'
link: https://github.com/facebookresearch/universal-brain
source: hnrss-org
published: 2026-12-10T02:39:35Z
updated: 2026-12-10T02:39:35Z
first_seen: 2026-12-10T08:11:58.140291815Z
authors:
- wondersky
content: extracted
html: 2026-12-10-meta-s-universal-brain-model-one-encoder-for-five-brain.html
remote_preview:
  url: https://opengraph.githubassets.com/3c643883cb8cc1f2a73136186c724dc30a8be3e5f4f75e0e689a82c7aac98ecb/facebookresearch/universal-brain
  alt: 'Universal Brain Model: a single foundation model for EEG, MEG, iEEG, fMRI and fNIRS - facebookresearch/universal-brain'
---

### One foundation model for EEG, MEG, iEEG, fMRI and fNIRS

[![Paper](https://camo.githubusercontent.com/405f6136f069ef6378eda6c7ccacfe81f8ef8f6d060e78272d5a85ae46ccf48c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f50617065722d5044462d6233316231623f7374796c653d666c61742d737175617265)](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf) [![Demo](https://camo.githubusercontent.com/95f2f8df18c90fa7f7b0d14eb777d299b4db2693ea06513d442362ec161e6ee4/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f44656d6f2d616964656d6f732e61746d6574612e636f6d2d3166366665623f7374796c653d666c61742d737175617265)](https://aidemos.atmeta.com/universal-brain/) [![Weights](https://camo.githubusercontent.com/ad0f6fb237b7b7b3c611dc373d73cd225a634ac96d01fe6cfd9dde2b424fd999/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f2546302539462541342539375f576569676874732d48756767696e675f466163652d6666636334643f7374796c653d666c61742d737175617265)](https://huggingface.co/facebook/universal-brain-base) [![NeuralBench](https://camo.githubusercontent.com/67ad9797c39b0367be81f4d0158d6bcfc3a4b99c7266a9271e474a34398ee264/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f42656e63686d61726b2d4e657572616c42656e63682d3234323932663f7374796c653d666c61742d737175617265)](https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo) [![Tutorials: Open in Colab](https://camo.githubusercontent.com/b25e44e613934f22d897ae3d169db9bed0ad2d262fa29d8b8bcfca688a879adc/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5475746f7269616c732d4f70656e5f696e5f436f6c61622d4639414230303f7374796c653d666c61742d737175617265266c6f676f3d676f6f676c65636f6c6162266c6f676f436f6c6f723d7768697465)](https://github.com/facebookresearch/universal-brain#tutorials)

[![Python 3.12+](https://camo.githubusercontent.com/dd7609180e771d1a5310bf54f6277e8eab13c532b3efd42f40776eca11fe303a/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f507974686f6e2d332e31322b2d3337373661623f7374796c653d666c61742d737175617265266c6f676f3d707974686f6e266c6f676f436f6c6f723d7768697465)](https://www.python.org/) [![PyTorch](https://camo.githubusercontent.com/57404f42947b5067ffb5c35fa12a4f013ac3ecf5e0373b6b6efcdbc8207f7a1f/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5079546f7263682d6565346332633f7374796c653d666c61742d737175617265266c6f676f3d7079746f726368266c6f676f436f6c6f723d7768697465)](https://pytorch.org/) [![Code: MIT](https://camo.githubusercontent.com/b0386cfa80d6663e8b99473a76cb79fbca0f06068c989ac7ef369d8e927653d3/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f436f64652d4d49542d3265613434663f7374796c653d666c61742d737175617265)](https://github.com/facebookresearch/universal-brain/blob/main/LICENSE) [![Weights: CC BY-NC 4.0](https://camo.githubusercontent.com/8f1d62e7ac5c1ef23edd68e1a2a36f0c9512ab63efc9cac58546ea874b73734c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f576569676874732d43435f42592d2d4e435f342e302d6c69676874677265793f7374796c653d666c61742d737175617265)](https://creativecommons.org/licenses/by-nc/4.0/) [![Ruff](https://camo.githubusercontent.com/d2f5b3ade32ffdb10eb684e2980a0cd103f528ddb0b48e44888495d1a055f3e6/68747470733a2f2f696d672e736869656c64732e696f2f656e64706f696e743f75726c3d68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f61737472616c2d73682f727566662f6d61696e2f6173736574732f62616467652f76322e6a736f6e267374796c653d666c61742d737175617265)](https://github.com/astral-sh/ruff)

[![Universal Brain Model: one model for EEG, MEG, iEEG, fMRI and fNIRS, ranked first on each device's NeuralBench](https://raw.githubusercontent.com/facebookresearch/universal-brain/main/assets/hero_paper.webp)](https://raw.githubusercontent.com/facebookresearch/universal-brain/main/assets/hero_paper.webp)

One model for every device: recordings of the human brain from EEG, MEG, iEEG, fMRI and fNIRS (pretraining hours per device) are cut into tokens that one model reads, then adapted to the 74 tasks of NeuralBench, grouped by domain. **Benchmark:** mean over each device's tasks of each model's score relative to the best model of the task, Universal Brain Model (black) against every other model (colour), and its rank.

**[Demo](https://aidemos.atmeta.com/universal-brain/)** · **[Paper](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf)** · **[Weights](https://huggingface.co/facebook/universal-brain-base)**

[Tutorials](https://github.com/facebookresearch/universal-brain#tutorials) · [Installation](https://github.com/facebookresearch/universal-brain#installation) · [Quickstart](https://github.com/facebookresearch/universal-brain#embed-brain-recordings) · [NeuralBench](https://github.com/facebookresearch/universal-brain#evaluate-on-neuralbench) · [Pretraining](https://github.com/facebookresearch/universal-brain#pretraining) · [Citation](https://github.com/facebookresearch/universal-brain#citation)

## Highlights

- **One model, five devices:** EEG, MEG, intracranial EEG, fMRI and fNIRS, each read through its own input layer.
- **Pretrained on 113k hours** of recordings, by reconstructing masked brain signals and predicting the stimuli (text, speech, images, video).
- **First on every device** of [NeuralBench](https://facebookresearch.github.io/neuroai/stable/neuralbench) (74 tasks, 60 models), with a performance that scales with model size and compute.

## Model

| Model                                                                             | Encoder               | \# Parameters | \# Parameters + Input Proj |
| --------------------------------------------------------------------------------- | --------------------- | ------------- | -------------------------- |
| [🤗 universal-brain-xtiny](https://huggingface.co/facebook/universal-brain-xtiny) | 6 layers, width 128   | **1.6M**      | 46M                        |
| [🤗 universal-brain-tiny](https://huggingface.co/facebook/universal-brain-tiny)   | 12 layers, width 192  | **5.3M**      | 50M                        |
| [🤗 universal-brain-small](https://huggingface.co/facebook/universal-brain-small) | 12 layers, width 384  | **21M**       | 66M                        |
| [🤗 universal-brain-base](https://huggingface.co/facebook/universal-brain-base)   | 12 layers, width 768  | **85M**       | 130M                       |
| universal-brain-large (coming soon)                                               | 24 layers, width 1024 | **308M**      | 354M                       |

> **Note:** the released checkpoints (v0.1) were trained on a subset of the pretraining studies. Updated checkpoints and the large model are coming soon.

## Tutorials

Notebooks that run on a CPU in a few minutes, with Universal Brain Model Tiny:

| Notebook                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Task                                                                                                                         | Data                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`eeg_meg_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb) [![Open In Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb) | which of 4 stimuli (tones, checkerboards; left, right) from 1 s of MEG, then of EEG                                          | [MNE sample](https://mne.tools/stable/documentation/datasets.html#sample) (1.6 GB)                                                                         |
| [`ieeg_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/ieeg_decoding.ipynb) [![Open In Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/ieeg_decoding.ipynb)          | the grip force of the left hand, from each second of ECoG                                                                    | [Merk et al., 2022](https://doi.org/10.7554/eLife.75126), one patient (33 MB)                                                                              |
| [`fnirs_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fnirs_decoding.ipynb) [![Open In Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fnirs_decoding.ipynb)       | whether each participant is a younger (18-35) or an older (69+) adult, from 30 s of fNIRS, by a model trained on other dyads | [InterGenSynchrony](https://openneuro.org/datasets/ds008192), 31 dyads (170 MB)                                                                            |
| [`fmri_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fmri_decoding.ipynb) [![Open In Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fmri_decoding.ipynb)          | whether each image shows an animal, from 4 s of fMRI                                                                         | [NOD](https://openneuro.org/datasets/ds004496), one participant's 6 runs (560 MB)                                                                          |
| [`fmri_volumetric.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fmri_volumetric.ipynb) [![Open In Colab](https://camo.githubusercontent.com/bc9ece8f645afd1edbf69b3006353a59d93a267f24f566f7acf1460df39061bb/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fmri_volumetric.ipynb)    | child or adult, from the first seconds of fMRI volumes in MNI space, projected onto fs\_LR with Connectome Workbench         | [nilearn's development dataset](https://nilearn.github.io/stable/modules/generated/nilearn.datasets.fetch_development_fmri.html), 66 participants (400 MB) |

## Installation

```shell
pip install universal-brain
```

Python 3.12 or later; this installs the [neuroai](https://github.com/facebookresearch/neuroai) packages 0.5.0, and the weights download from the [Hugging Face Hub](https://huggingface.co/facebook/universal-brain-base) on first use, with no login. To change the code: `pip install -e ".[dev]"` in a clone, then `pytest universal_brain`.

## Embed brain recordings

```python
import mne
import torch

from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # three 8-s windows
with torch.no_grad():
    tokens = encoder(**inputs)  # (3 windows, 60 channels x 16 patches, 768)
embedding = tokens.mean(dim=1)  # one vector per window, e.g. for a linear probe
```

`device` is `"eeg"`, `"meg"`, `"ieeg"`, `"fnirs"` or `"fmri"`, and the model a released size, `"xtiny"`, `"tiny"`, `"small"` or `"base"` (`revision=` pins a Hub revision), or the path of a local checkpoint: a downloaded release or one of your pretraining runs.

**Expected inputs**: to pass tensors without `load_processor`

`x` (windows, channels, samples) and, except for fMRI, `channel_positions`; for iEEG and fNIRS, regions and types, where known, go in `channel_regions` and `channel_types`.

| Device                                                  | Sampling | Filters                                  | Scaling                                    | Window                                   | One token                                          | Channel description                                                                                       |
| ------------------------------------------------------- | -------- | ---------------------------------------- | ------------------------------------------ | ---------------------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| EEG                                                     | 200 Hz   | band-pass 0.1–75 Hz, notch 50 and 60 Hz  | robust scaling per channel, clipped at ±20 | 8 s                                      | 0.5 s of a channel                                 | 3D position in MNI305, metres                                                                             |
| MEG (magnetometers, gradiometers)                       | 200 Hz   | as EEG                                   | as EEG                                     | 8 s                                      | 0.5 s of a sensor                                  | MNI305 position (3), direction (3), one-hot magnetometer / gradiometer (2)                                |
| iEEG (sEEG, ECoG, DBS)                                  | 500 Hz   | band-pass 0.1–200 Hz, notch 50 and 60 Hz | as EEG                                     | 8 s                                      | 0.5 s of a contact                                 | 3D position in the head frame, metres × 4.348; region and type optional                                   |
| fMRI                                                    | 1 Hz     | detrended                                | z-scored per grayordinate                  | 16 s, from 5 s after the stimulus window | 2 s of a Glasser parcel (or subcortical structure) | the 91k fs\_LR CIFTI grayordinates, in standard order                                                     |
| fNIRS (each pair's HbO and HbR as consecutive channels) | 5 Hz     | band-pass 0.01–0.5 Hz                    | robust scaling, clipped at ±5              | 16 s, from 5 s after the stimulus window | 2 s of a source–detector pair                      | MNI305 position of the pair's midpoint, metres; region and type optional; pairs closer than 15 mm dropped |
| Stimulus                                                | 20 Hz    | –                                        | –                                          | the brain window's                       | 50 ms                                              | 5,120 features: Llama-3.2-3B (3,072), w2v-BERT 2.0 (1,024), DINOv2-large (1,024)                          |

## Evaluate on NeuralBench

```shell
pip install neuralbench
neuralbench eeg lite -m universal_brain_eeg -w frozen_no-agg_attentive lpft_no-agg_attentive
```

`--checkpoint hf://facebook/universal-brain-small` selects another size.

## Pretraining

The configs in [`universal_brain/configs/`](https://github.com/facebookresearch/universal-brain/tree/main/universal_brain/configs) list the datasets of the released checkpoints, and [`universal_brain/launch.py`](https://github.com/facebookresearch/universal-brain/blob/main/universal_brain/launch.py) runs them on Slurm:

```shell
python -m universal_brain.launch --devices eeg meg --size base --print  # show the config
python -m universal_brain.launch --grid scaling  # the released sizes
```

A dataset whose study class is not installed is skipped (the public ones come with [NeuralFetch](https://github.com/facebookresearch/neuroai/tree/main/neuralfetch-repo)), and NeuralBench's test data are held out of pretraining.

**Settings**: folders, Slurm and W&B

Folders and Slurm placement come from environment variables ([`universal_brain/config_utils.py`](https://github.com/facebookresearch/universal-brain/blob/main/universal_brain/config_utils.py)):

| Variable                                                            | Default             | Use                                                              |
| ------------------------------------------------------------------- | ------------------- | ---------------------------------------------------------------- |
| `NEURALSET_STUDY_FOLDER`                                            | `~/studies`         | the datasets, one folder per study                               |
| `UNIVERSAL_BRAIN_DIR`                                               | `~/universal-brain` | caches (`CACHE_DIR`: `cache/`) and runs (`SAVE_DIR`: `results/`) |
| `NEURALSET_PRESETS_CACHE_FOLDER`                                    | NeuralSet's         | the features of the preset extractors                            |
| `SLURM_PARTITION`, `SLURM_QOS`, `SLURM_ACCOUNT`, `SLURM_CONSTRAINT` | Slurm's             | training jobs                                                    |
| `EXTRACTOR_PARTITION`, `EXTRACTOR_QOS`                              | the training jobs'  | GPU feature extraction (stimulus features)                       |
| `CPU_PARTITION`, `CPU_QOS`                                          | Slurm's             | CPU jobs (brain signals, study timelines, NeuralBench launchers) |
| `WANDB_HOST`, `WANDB_ENTITY`                                        | W&B's               | logging                                                          |

## Citation

If you use Universal Brain Model, its code or its weights, please cite:

```text-bibtex
@misc{banville2026universal,
  title  = {{Universal Brain Model}: A unified architecture to scale with human brain activity},
  author = {Banville, Hubert and d'Ascoli, St{\'e}phane and Dahan, Simon and
            Gadonneix, Julien and Aristimunha, Bruno and Benchetrit, Yohann and
            Guetschel, Pierre and Rapin, J{\'e}r{\'e}my and Careil, Marl{\`e}ne and
            L{\'e}vy, Jarod and Panchavati, Saarang and Ratouchniak, Antoine and
            Evanson, Linnea and Zhang, Mingfang (Lucy) and Cascardi, Elisa and Begany, Katelyn and
            Brooks, Teon and Raugel, Josephine and Houhamdi, Sophia and Bel, Corentin and
            Santos Revilla, Andrea and Rommel, C{\'e}dric and Kowshik, Bhargav and
            Cobos {\'A}lvarez, Juan and Trinh Manh, Cuong and Nguyen, Quoc Duc and
            Bonnaire, Julie and Bourdillon, Pierre and Pallier, Christophe and
            Moreau, Thomas and Delorme, Arnaud and King, Jean-R{\'e}mi},
  year   = {2026},
  url    = {https://aidemos.atmeta.com/universal-brain/}
}
```

## License

Code: [MIT](https://github.com/facebookresearch/universal-brain/blob/main/LICENSE). Weights: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial use).
