# Attention as a Magnetic Field

**The Magnetic Field Model of Attention (MFA)** -- a unified framework in which attentional intensity decays as F = S/r^alpha, deriving alpha = 2 from first principles across three independent disciplines.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18900059.svg)](https://doi.org/10.5281/zenodo.18900059)

## Overview

Five decades of attention research have produced five major but isolated theories: the spotlight model, gradient model, perceptual load theory, resource theory, and spreading activation. The MFA unifies all five within a single field equation, deriving the exponent alpha = 2 independently from:

1. **Geometric flux conservation** (physics)
2. **Quadratic wiring-cost optimization** (information theory / neuroscience)
3. **Amari-type neural field equations** (computational biology)

Six field equations formalize attentional gradients, capture, energy conservation, superposition, task-switch inertia (Lenz's Law), and priming (induced magnetization). Five parameters span the ADHD-to-hyperfocus continuum.

## Key Results

- **Model comparison**: Reanalysis of published gradient data favors power-law over Gaussian decay (ΔAIC = 6.6; Handy et al., 1996)
- **Cortical-transform model**: Combining 1/r² with logarithmic retino-cortical mapping yields R² = 0.99 fit to behavioral data
- **Load reanalysis**: Continuous resource allocation outperforms binary step function (ΔAIC > 10; Lavie & Cox, 1997)
- **Eight falsifiable predictions** proposed for prospective testing
- **Cross-disciplinary bridge**: Connects physics, neuroscience, clinical science (ADHD), gifted education (Dabrowski's OE), and AI (Transformer attention)

## Paper

The full manuscript with supplementary materials and figures is available on Zenodo:

> Zeng, C. (2026). Attention as a Magnetic Field. *Zenodo*. https://doi.org/10.5281/zenodo.18900059

Pre-registration: [OSF -- Empirical Tests of the MFA](https://osf.io)

## Repository Structure

```
├── analysis/        # Python scripts for data reanalysis (AIC, gradient, load)
├── experiments/     # jsPsych 7.3.4 behavioral experiments (3 studies)
├── figures/         # Main figures (Fig 1-6) and supplementary (Fig S1-S4)
├── saliency/        # Handcrafted fixation-prediction model and benchmark results
└── simulation/      # Unity interactive simulation (4 scenes)
```

For the image-based model, see the [saliency implementation and usage](saliency/README.md)
and [official benchmark results](saliency/BENCHMARK_RESULTS.md). It predicts human
fixation locations using handcrafted features and an explicitly configured
center prior; it does not train a deep network.

Official MIT/Tübingen leaderboards:

- [MIT300](https://saliency.tuebingen.ai/results.html), entries `MFA` and `MFA v2`
- [CAT2000](https://saliency.tuebingen.ai/results_CAT2000.html), entry `MFA v2`
- [COCO-Freeview](https://saliency.tuebingen.ai/results_COCO-Freeview.html); scores were returned on November 10, 2026 and public listing was requested the same day, so the row may not be visible yet

## Experiments

Three pre-registered behavioral experiments testing MFA's core predictions, built with [jsPsych 7.3.4](https://www.jspsych.org/):

| Experiment | Prediction | Paradigm | Trials | Duration |
|---|---|---|---|---|
| [Exp 1](experiments/exp1_gradient.html) | Attentional gradient follows 1/r² decay | Modified Posner cueing (8 eccentricities) | 640 | ~35 min |
| [Exp 2](experiments/exp2_load.html) | Load-distractor function is continuous sigmoid | Modified Lavie flanker (8 load levels x 3 congruency x 2 distance) | 960 | ~45 min |
| [Exp 3](experiments/exp3_oe.html) | OE profiles predict dimension-specific capture | OEQII questionnaire + letter ID with 5 distractor types | 300 + survey | ~45 min |

### Features

- **Visual angle calibration** -- credit-card-based virtual chinrest for accurate eccentricity control
- **Participant ID** -- auto-reads URL parameters (Prolific `PROLIFIC_PID`, JATOS `workerId`) with manual fallback
- **Attention checks** -- catch trials every ~40 trials to flag inattentive participants
- **Multi-platform data saving** -- automatic JATOS integration; CSV download fallback
- **Deterministic stimuli** -- all randomized trial properties pre-computed at generation to prevent redraw artifacts
- **Informed consent** -- built-in consent form with study info, risks, confidentiality, and voluntary withdrawal
- **Data quality monitoring** -- real-time accuracy/RT warnings during break screens; flags fast responses and timeouts
- **Browser compatibility** -- automatic screen size and device check at experiment start

### Running Locally

```bash
python -m http.server 8080
# Open http://localhost:8080/experiments/
```

## Analysis Scripts

### Literature Reanalysis (`analysis/`)

| Script | Description |
|---|---|
| `attention_gradient_data.py` | Spatial gradient data extraction and curve fitting |
| `lavie_load_analysis.py` | Lavie & Cox (1997) load effect reanalysis |
| `aic_bic_analysis.py` | AIC/BIC model comparison across datasets |
| `multi_dataset_analysis.py` | Multi-dataset meta-analytic comparison |

### Experiment Data Analysis (`experiments/analysis/`)

| Script | Description |
|---|---|
| `analyze_exp1.py` | Gradient decay model fitting (power-law vs Gaussian vs exponential), AIC/BIC, RT × eccentricity plots |
| `analyze_exp2.py` | Compatibility effect × load, sigmoid vs step-function comparison, distance interaction |
| `analyze_exp3.py` | OEQII subscale scoring, distractor-type RT, OE × capture correlations |

```bash
pip install numpy scipy pandas matplotlib
python experiments/analysis/analyze_exp1.py data/
```

## Simulation

An interactive Unity simulation instantiates all six MFA equations across four scenes:

1. **Comparison** -- Power-law vs Gaussian decay side-by-side
2. **Attention Life** -- Auto-evolving demo cycling through focus, distraction, task switching, ADHD, hyperfocus, and flow
3. **Multi-Task** -- Interactive superposition with energy conservation
4. **Curvature** -- Geometric interpretation: attention as curvature of connectivity space

Built with Unity 2022 LTS. Open `simulation/` in Unity Editor to run.

## Figures

Main figures (Fig 1-6) and supplementary simulation screenshots (Fig S1-S4) are in `figures/`. All figures are also available on [Zenodo](https://doi.org/10.5281/zenodo.18900059).

## Citation

```bibtex
@article{zeng2026attention,
  title={Attention as a Magnetic Field},
  author={Zeng, Cora},
  year={2026},
  doi={10.5281/zenodo.18900059},
  publisher={Zenodo}
}
```

## License

The software source code in this repository is licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE). It permits use, modification,
and redistribution only for permitted purposes stated in the license; it does
not grant permission for commercial-purpose use. The licensor may grant
separate commercial permission.

This is a source-available noncommercial license, not an OSI-approved open
source license. It permits noncommercial modifications and distribution but
does not require downstream modified versions to publish their source code or
use the same license.

Separately published research materials, including Zenodo records, and
third-party dependencies retain their own license terms. This notice does not
change the licenses attached to those materials.

## Contact

Cora Zeng -- [xqscora@gmail.com](mailto:xqscora@gmail.com) | ORCID: [0009-0006-4150-5568](https://orcid.org/0009-0006-4150-5568)
