# Bee Swarming Detection

An ongoing acoustic research project exploring whether a bee colony's swarming behaviour can be detected from hive audio.

## Approach

1. Load and resample WAV/MP3 recordings.
2. Compare frequency spectra using FFT and short-time Fourier transforms (STFT).
3. Divide recordings into non-overlapping five-second segments.
4. Calculate six frequency-band power ratios, spectral centroid and bandwidth.
5. Assemble labelled features for supervised classification.

## Current findings

| State | Independent recordings | Five-second segments |
|---|---:|---:|
| Normal | 303 | 18,092 |
| Swarming | 1 | 120 |
| Total | 304 | 18,212 |

![Spectral bandwidth distribution and class imbalance](results/bandwidth_distribution.png)

A preliminary bandwidth threshold separated the observed segments in the same data used to choose it. This is an exploratory observation, **not an independent accuracy result**. With only one swarming recording, reliable generalisation cannot yet be assessed. The next step is obtaining more independent swarm recordings and evaluating by recording or colony rather than randomly splitting correlated segments.

## Getting started

```bash
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
jupyter notebook
```

Source dataset: [Open Source Beehives Project audio database (Calvo, 2017), Zenodo DOI 10.5281/zenodo.321345](https://doi.org/10.5281/zenodo.321345). Obtain Current Audio.zip from Zenodo, extract its category folders into data/audio, and preserve the Active, Swarm and Pre-Swarm layout. The dataset is not redistributed here.

Open the five notebooks in numerical order. They cover audio exploration, state comparison, STFT, feature extraction and preparation of the binary dataset. The notebooks retain my research notes (some in Slovenian). Saved outputs were cleared for publication; the figure above is aggregated from the local feature table.

## Status

Research in progress. A validated swarming classifier is not yet available.
