# Pixel-Based Detection of Far-Red Light Photoacclimation (FaRLiP) in Cyanobacteria Using Confocal Hyperspectral Fluorescence Imaging

[![DOI 10.5281/zenodo.25670822](./doi.svg)](https://doi.org/10.5281/zenodo.25670822)

This repository contains Python notebooks for the pixel-based classification of far-red light photoacclimation (FaRLiP)-associated fluorescence phenotypes in cyanobacterial cultures and environmental microscopy images. It combines a two-stage machine-learning framework with automated identification of candidate cellular regions and extraction of their representative fluorescence spectra.

Related biological study: [Far-red light photosynthesis contributes to the ecology of an inland sabkha ecosystem](https://doi.org/10.1093/ismeco/ycag370) (ISME Communications, 2026).

## Features

- Load Leica `.lif` lambda scans using `readlif` and reconstruct hyperspectral image cubes `(H, W, L)`.
- Detect fluorescent foreground using a three-component Gaussian mixture model (GMM) and estimate the background spectrum.
- Preprocess spectra through wavelength interpolation, background correction, Savitzky–Golay smoothing, negative-value clipping and pixel-wise maximum normalisation.
- Explore spectral variation using PCA and K-means clustering; review atypical fluorescence candidates spatially and spectrally.
- Train and compare logistic regression (LR), random forest (RF) and support vector machine (SVM) models using culture, environmental and combined training data with group-aware validation.
- Apply a **Target Gate SVM** to reject provisional non-target fluorescence before classifying retained spectra with a second **FaRLiP SVM**.
- Reconstruct pixel-level classification maps, with optional intensity refinement to suppress weak signals.
- Automatically identify connected, same-class candidate cellular regions, draw ROI bounding boxes and extract representative mean fluorescence spectra.
- Export classification maps, prediction arrays, spectral figures and summary tables.

![Automated identification of representative regions and spectral profiles in WS14-32](assets/WS14_prediction_example.png)

*Example output (WS14-32, series 0): green = predicted non-FaRLiP; blue = predicted FaRLiP. White boxes identify representative connected regions after optional intensity refinement (80th percentile), not independently segmented cells.*

## Installation

> Developed and tested locally using Python **3.12.10**. Use the pinned package versions in `requirements.txt` for compatibility with the saved models. Installation and retraining have not been independently tested on all operating systems.

Clone the repository:

```bash
git clone https://github.com/NekoJie/farlip-cyanobacteria-hyperspectral-ml.git
cd farlip-cyanobacteria-hyperspectral-ml
```

**Windows (PowerShell)**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Open the `notebooks/` directory in VS Code or Jupyter, select the `.venv` kernel and start notebooks with `notebooks/` as their working directory. Load only trusted serialized model bundles.

## Usage

To classify a new hyperspectral fluorescence image, use [Notebook 04: Automated image prediction](notebooks/04_automated_image_prediction.ipynb). The repository includes two trained models:

- `target_gate_data/models/target_gate_svm.joblib` — Target Gate SVM, decision threshold −0.45.
- `results/models/farlip_model_bundle.joblib` — Combined FaRLiP SVM and other evaluated classifiers.

No model retraining is required for routine prediction.

1. Place an authorised `.lif` file under `data/`, for example `data/lambda-sahara/`. Use a compatible 2D spectral series (one Z-plane and one time point) covering 600–770 nm.
2. Open Notebook 04 and edit the input settings in Section 1.2:

   ```python
   data_file = "lambda-sahara/WS14-32_envir_lambda.lif"
   image_index = 0
   channel_index = 0
   include_endpoint = True
   foreground_strategy = "medium_high"
   export_results = False
   ```

3. Run Sections 1–6 to inspect the wavelength metadata, foreground mask and single-stage/two-stage classification. Select an optional intensity threshold in Sections 6.1–6.2 (0, 20, 40, 60 or 80th percentile of valid foreground; 0 retains all valid foreground).
4. Run Section 7 for class-wide spectral profiles, then Section 7.1 for automatic ROI selection and mean regional spectra. Adjust `min_region_size` and `max_regions_per_class` for the representative-region display.
5. Set `export_results = True` and run Section 8 to save the results. Existing output directories are protected from accidental overwriting.

Classification map colours: black = background/excluded; green = non-FaRLiP; blue = FaRLiP; gate-rejected = separately marked, not automatically non-FaRLiP. White boxes and white/yellow ROI numbers mark illustrative predicted regions.

## Analysis workflow

```text
Leica LIF lambda scan
        |
Foreground detection and spectral preprocessing
        |
Target Gate (SVM) --> Provisional non-target / rejected
        |
Retained target-like fluorescence
        |
FaRLiP classifier (Combined SVM)
        |
non-FaRLiP / FaRLiP spatial maps
        |
Optional intensity refinement, automated regional ROI extraction
        |
Representative spectra and results export
```

All models use 35 spectral features spanning 600–770 nm at 5 nm sampling intervals. Linear interpolation does not extrapolate; background subtraction, Savitzky–Golay smoothing (window 5, polynomial order 3), negative-value clipping and pixel-wise maximum normalisation are applied consistently. GMM foreground selection defaults to medium-plus-high intensity components; high-only selection is optional.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| [01](notebooks/01_data_exploration.ipynb) | Explore hyperspectral data and extract labelled WS14 development spectra. |
| [01b](notebooks/01b_culture_data_extraction.ipynb) | Extract labelled FRL/WL culture spectra. |
| [01c](notebooks/01c_environmental_data_extraction.ipynb) | Extract published WS17 reference ROI spectra. |
| [02](notebooks/02_training_data_preparation.ipynb) | Preprocess spectra and create group-aware validation folds. |
| [03](notebooks/03_supervised_machine_learning.ipynb) | Train, compare, evaluate and export FaRLiP classifiers. |
| [03a](notebooks/03a_exploratory_model_disagreement.ipynb) | Examine model disagreement and discover atypical fluorescence references in WS17. |
| [01d](notebooks/01d_non_target_spectral_extraction.ipynb) | Extract reference-based non-target candidates. |
| [01e](notebooks/01e_unsupervised_non_target_discovery.ipynb) | Discover and review additional non-target candidates using PCA/K-means. |
| [01f](notebooks/01f_non_target_dataset_integration.ipynb) | Integrate and verify non-target development spectra. |
| [02a](notebooks/02a_target_gate_training.ipynb) | Train the Target Gate and select its decision threshold. |
| [02b](notebooks/02b_two_stage_spectral_classification.ipynb) | Evaluate the two-stage framework on WS17 annotated pixels. |
| [04](notebooks/04_automated_image_prediction.ipynb) | Predict new images, extract representative ROI spectra and export results. |

**Reproducing from the supplied data:** 02 → 03 → 02a → 02b → 04. The included integrated non-target dataset can be reused. Back up model bundles and annotations before regeneration; existing outputs may be overwritten or protected from overwriting.

**Full discovery workflow:** 01 / 01b / 01c → 02 → 03 → 03a → 01d → 01e → 01f → 02a → 02b → 04. The order follows dependencies, not numerical order. Repeating culture extraction in 01b requires access to the original authorised scans in `data/lambda-nodo-isolates/`; derived labelled culture spectra are included.

## Model performance

Target Gate development used 14,899 target spectra and 602 provisional non-target spectra (15,501 spectra across 30 region groups). The latter comprise 168 reference-based and 434 unsupervised-discovery spectra; six further WS14-37 exploratory spectra were excluded from fitting. Four-fold region-grouped validation supported the threshold of −0.45:

| Target Gate metric | Value |
| --- | ---: |
| Target recall | 98.60% |
| Non-target recall | 95.34% |
| FaRLiP retention | 95.53% |
| Balanced accuracy | 96.97% |

On 5,134 originally annotated WS17 pixels (12 ROIs), the gate retained 4,652 pixels (90.61% coverage). The same Combined SVM was used for both comparisons.

| Metric | Single stage | Two stage (end-to-end) |
| --- | ---: | ---: |
| FaRLiP true positives | 1,629 | 1,552 |
| FaRLiP false positives | 505 | 100 |
| FaRLiP false negatives | 292 | 369 |
| FaRLiP precision | 76.34% | 93.95% |
| FaRLiP recall | 84.80% | 80.79% |
| FaRLiP F1-score | 80.35% | 86.87% |
| Accuracy | 84.48% | 82.98% |
| Balanced accuracy | 84.54% | 82.54% |

The two-stage approach reduced FaRLiP false positives by **80.20%**, increasing precision while sacrificing some recall. Accuracy on retained pixels was 91.57%, but this is conditional on gate acceptance and is not directly comparable to all-pixel accuracy. WS17 did not enter model fitting but informed atypical-spectrum discovery; it is not a completely blind external validation of the full workflow. Other model results are provided in `results/models/independent_test_performance.csv` and Notebook 03.

## Repository structure

```text
farlip-cyanobacteria-hyperspectral-ml/
├── assets/                 # Reference and prediction figures
├── data/lambda-sahara/      # Four environmental example LIF files
├── exploratory/            # WS17 discovery provenance
├── notebooks/              # Development and prediction notebooks
├── results/                # Labelled spectra, explainability, FaRLiP models
├── target_gate_data/       # Non-target spectra, integrated dataset and gate
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

Notebook 04 saves prediction arrays, original/refined spatial maps, gate scores, masks, wavelength metadata, parameters, CSV summaries and spectral figures under `results/predictions/two_stage/`. Generated preparation caches, checkpoints and prediction runs are excluded from Git by default.

## Interpretation and limitations

- Predictions are FaRLiP-associated fluorescence phenotypes, not direct genetic, biochemical or physiological confirmation. Non-target labels are provisional; no independent WS17 non-target reference labels are available.
- Connected regions may merge nearby cells or split filaments; they are not single-cell segmentation or cell counts. Representative spectra depend on region selection.
- Optional intensity refinement may remove weakly fluorescent true targets. Report the chosen threshold and retain the broad classification map for comparison.
- New strains, environments and acquisition settings require independent validation. Do not tune the threshold or revise reference labels using the evaluation image alone.
- Pixel-level labels were inherited from culture conditions or manually annotated regions of interest. However, FaRLiP-associated cells may exhibit heterogeneous fluorescence spectra due to differences in acclimation state, intracellular pigment distribution and optical effects. Consequently, individual pixels within a positively labelled region may not uniformly exhibit characteristic FaRLiP-associated fluorescence. The reported classification metrics therefore reflect agreement with the reference annotations, and the predictions should be interpreted as spectral phenotypes rather than definitive assessments of cellular FaRLiP capability. Multiple Instance Learning may apply in the future.

## Reference and data use

The biological reference image `assets/WS14_reference_example.webp` is adapted from Figure 2A of [the related paper](https://doi.org/10.1093/ismeco/ycag370), © The Author(s) 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It is not an output of the machine-learning workflow.

Only four designated environmental WS14/WS17 LIF examples and relevant derived data are included. The included LIF copies preserve image data and acquisition settings; only the local account name in the embedded experiment path has been redacted. Raw culture scans are not distributed. Consult the paper's data-availability statement and confirm sharing permissions for data extracts and serialized models before public release.

## License

The original project source code is licensed under the [MIT License](LICENSE), Copyright (c) 2026 Shujie Wu. This licence applies to the software; it does not grant permission to reuse raw microscopy data, derived spectra, trained model bundles or third-party materials. These remain subject to their respective rights and permissions. The adapted published reference figure is available under CC BY 4.0 as attributed above.

## Contact

If you have any questions regarding this repository, please contact [Shujie Wu](mailto:shujiewu77@gmail.com).

## Acknowledgements

This project was designed and developed by Shujie Wu.
ChatGPT (GPT-6.2 Sol) was used to assist with code
implementation, debugging and documentation.
All methodological decisions, biological interpretations
and result evaluations were made by the author.
