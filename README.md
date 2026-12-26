# Pixel-Based Detection of Far-Red Light Photoacclimation (FaRLiP) in Cyanobacteria Using Confocal Hyperspectral Fluorescence Imaging



**Project development:** Shujie Wu, in collaboration with ChatGPT (GPT-6.2 Sol).

A reproducible, notebook-based Python workflow for identifying far-red light photoacclimation (FaRLiP)-associated fluorescence phenotypes in cyanobacterial cultures and environmental microscopy images.

The project integrates spectral preprocessing, pixel-based supervised machine learning, non-target fluorescence screening, spatial classification, automated identification of candidate cellular regions, and extraction of representative fluorescence spectra from Leica `.lif` lambda scans.

!\[Example of predicted regions and representative spectral profiles in WS14-32](assets/WS14\_prediction\_example.png)

*Example output from Notebook 04: WS14-32, series 0, medium-plus-high GMM foreground, 80th-percentile intensity refinement. Green and blue identify predicted non-FaRLiP and FaRLiP regions. Boxes are predicted connected regions, not independently identified cells.*

## 1\. Scientific rationale

FaRLiP enables some cyanobacteria to acclimate to far-red light. Confocal lambda scans can reveal distinct emission profiles associated with this phenotype, but natural samples also contain weak, mixed, and atypical fluorescence. A binary classifier alone must assign every input spectrum to one of two classes, which can create false-positive FaRLiP predictions.

This workflow uses two stages:

* **Target Gate:** a support vector machine (SVM) that screens target-like versus provisional non-target fluorescence. Spectra below the stored decision threshold (−0.45) are rejected.
* **FaRLiP classification:** a Combined (culture + environmental) SVM classifies the retained spectra as non-FaRLiP or FaRLiP. A single-stage prediction using the same SVM is retained for comparison.

These are spectral-phenotype predictions, not direct genetic, biochemical, or physiological confirmation of FaRLiP.

## 2\. Analysis workflow

```text
Leica LIF lambda scan (x, y, wavelength)
                |
       Foreground detection
     (3-component intensity GMM)
                |
       Spectral preprocessing
         (35 wavelength features)
                |
          Target Gate SVM
            /          \\\\
       Rejected      Retained
                        |
             Combined FaRLiP SVM
              /                \\\\
        non-FaRLiP           FaRLiP
                        |
       Spatial maps, optional intensity filtering,
       automated connected-region identification,
       representative spectral extraction and export
```

Preprocessing uses linear interpolation to 600–770 nm at 5 nm intervals, mean background subtraction, Savitzky–Golay smoothing (window 5, polynomial order 3), clipping of negative intensities and pixel-wise maximum normalisation. The wavelength range must be covered by the input scan; extrapolation is not allowed.

Foreground segmentation uses a three-component Gaussian mixture model (GMM) on total raw fluorescence intensity. The lowest-intensity component provides a background estimate. The default foreground is the medium- and high-intensity components; high-only selection is optional.

## 3\. Installation

The original environment used Python **3.12.10**. The pinned dependencies in `requirements.txt` are the original environment's package versions. Recreate that environment where possible, particularly when loading saved scikit-learn models.

From the project root (Windows PowerShell):

```powershell
py -3.12 -m venv .venv
.\\\\.venv\\\\Scripts\\\\python.exe -m pip install -r requirements.txt
```

On macOS or Linux (with Python 3.12 installed):

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Open the `notebooks/` folder in VS Code or Jupyter and select the new `.venv` Python kernel. Start notebooks with `notebooks/` as their working directory (several development notebooks resolve paths relative to it). Check that `Path.cwd().name` is `notebooks` if paths cannot be found.

Load only trusted model bundles. The original pinned environment should be used for model compatibility; installation and full retraining on other platforms have not been independently verified.

## 4\. Quick start: predict a new image

The saved models are included at `results/models/farlip\\\_model\\\_bundle.joblib` and `target\\\_gate\\\_data/models/target\\\_gate\\\_svm.joblib`. Routine prediction does not require the training notebooks or `prepared\\\_spectra.npz`.

1. Place an authorised Leica `.lif` lambda scan under `data/` (e.g. `data/lambda-sahara/`). Input must be a compatible 2D spectral series with one Z-plane and one time point.
2. Open [`notebooks/04\\\_automated\\\_image\\\_prediction.ipynb`](notebooks/04_automated_image_prediction.ipynb).
3. Edit Section 1.2. The supplied example is:

```python
   data\\\_file = "lambda-sahara/WS14-32\\\_envir\\\_lambda.lif"
   image\\\_index = 0
   channel\\\_index = 0
   include\\\_endpoint = True
   foreground\\\_strategy = "medium\\\_high"
   export\\\_results = False  # Preview first; True to export
   ```

Choose `image\\\_index`, `channel\\\_index`, and the wavelength endpoint convention according to the actual image metadata. Inspect the displayed series and wavelength compatibility.

4. Run Sections 1–6. Compare the single-stage and two-stage maps. In Sections 6.1–6.2 compare intensity percentiles (0, 20, 40, 60, 80) and select the desired refinement. The percentile is calculated within the valid foreground. `0` keeps all valid foreground; higher percentiles can remove faint structures. Selection is optional and should be reported.
5. Run Section 7 for class-wide spectral profiles; Section 7.1 shows the largest eligible connected regions and their mean profiles. Adjust `min\\\_region\\\_size` and `max\\\_regions\\\_per\\\_class` for visualization only.
6. Enable `export\\\_results` and run Section 8. An existing output directory is protected from overwriting; move it or choose preview mode when repeating a prediction.

Map colours: black = background/excluded, green = predicted non-FaRLiP, blue = predicted FaRLiP, amber = Gate-rejected. White ROI boxes and white/yellow ROI numbers mark illustrative connected regions. Gate-rejected pixels are not automatically non-FaRLiP cells.

## 5\. Notebook development and reproducibility

Notebook numbering is not the complete execution order. Notebook 04 is the final deployment notebook; `03a\\\_exploratory\\\_model\\\_disagreement.ipynb` preserves the scientifically distinct original discovery workflow.

|Notebook|Purpose|
|-|-|
|[`01\\\_data\\\_exploration.ipynb`](notebooks/01_data_exploration.ipynb)|Explore WS14-32 spectra, segmentation and published ROI annotations. Export the labelled WS14 development data.|
|[`01b\\\_culture\\\_data\\\_extraction.ipynb`](notebooks/01b_culture_data_extraction.ipynb)|Extract labelled FRL/WL culture spectra. The reference culture extracts are included; raw culture scans are not.|
|[`01c\\\_environmental\\\_data\\\_extraction.ipynb`](notebooks/01c_environmental_data_extraction.ipynb)|Extract WS17 published reference ROI spectra without fitting a classifier.|
|[`02\\\_training\\\_data\\\_preparation.ipynb`](notebooks/02_training_data_preparation.ipynb)|Align wavelengths and preprocess spectra; generate group-aware development folds and the reserved WS17 test subset.|
|[`03\\\_supervised\\\_machine\\\_learning.ipynb`](notebooks/03_supervised_machine_learning.ipynb)|Compare LR, RF and SVM under culture-only, environment-only and combined training; tune, train, evaluate and export the model bundle.|
|[`03a\\\_exploratory\\\_model\\\_disagreement.ipynb`](notebooks/03a_exploratory_model_disagreement.ipynb)|Original development workflow: inspect disagreements in WS17 and export the atypical-spectrum discovery reference.|
|[`01d\\\_non\\\_target\\\_spectral\\\_extraction.ipynb`](notebooks/01d_non_target_spectral_extraction.ipynb)|Discover and manually review reference-based non-target candidate regions.|
|[`01e\\\_unsupervised\\\_non\\\_target\\\_discovery.ipynb`](notebooks/01e_unsupervised_non_target_discovery.ipynb)|Discover additional candidates using PCA/K-means, local background and spectral/spatial review.|
|[`01f\\\_non\\\_target\\\_dataset\\\_integration.ipynb`](notebooks/01f_non_target_dataset_integration.ipynb)|Integrate development annotations; check class, wavelength and pixel compatibility.|
|[`02a\\\_target\\\_gate\\\_training.ipynb`](notebooks/02a_target_gate_training.ipynb)|Select and fit the Target Gate with ROI-grouped validation.|
|[`02b\\\_two\\\_stage\\\_spectral\\\_classification.ipynb`](notebooks/02b_two_stage_spectral_classification.ipynb)|Evaluate target screening, FaRLiP detection and spatial classification on WS17.|
|[`04\\\_automated\\\_image\\\_prediction.ipynb`](notebooks/04_automated_image_prediction.ipynb)|Apply both exported models to a new scan, identify candidate cellular regions, extract representative fluorescence spectra and export results.|

**Reproducing from the included labelled spectra and annotations:** run 02 to regenerate `results/prepared/prepared\\\_spectra.npz`, then 03 (fresh training; optional checkpoint disabled by default) and 02a. The existing integrated non-target dataset can be reused. Run 02b for validation and 04 for inference. Back up the included bundles/annotations before regenerating them; some development exports overwrite existing files, while others deliberately refuse to overwrite.

**Reproducing discovery:** the historical sequence is 01/01b/01c → 02 → 03 → 03a → 01d → 01e → 01f → 02a → 02b → 04. Manual ROI and candidate review decisions are sample-specific. Notebook 03a (formerly exploratory Notebook 04) and its exported WS17 reference are intentionally retained. To repeat culture extraction in 01b, obtain the authorised original scans and place them in `data/lambda-nodo-isolates/`.

## 6\. Development and evaluation results

The Target Gate development dataset contains 14,899 target spectra and 602 provisional non-target spectra (total 15,501 spectra across 30 region groups). The latter comprise 168 reference-based and 434 unsupervised-discovery spectra from WS14-26 and WS14-32; six additional WS14-37 spectra are exploratory only and excluded from fitting. Four-fold region-grouped validation supports a threshold of −0.45 (target recall 98.60%, non-target recall 95.34%, FaRLiP retention 95.53%, balanced accuracy 96.97%).

For evaluating the two-stage workflow, Notebook 02b used 5,134 originally annotated WS17 pixels across 12 ROIs (1,921 FaRLiP and 3,213 non-FaRLiP). The gate retained 4,652 (90.61%) and rejected 482.

|Metric|Single-stage Combined SVM|Two-stage, end-to-end|
|-|-:|-:|
|FaRLiP true positives|1,629|1,552|
|FaRLiP false positives|505|100|
|FaRLiP false negatives|292|369|
|FaRLiP precision|76.34%|93.95%|
|FaRLiP recall|84.80%|80.79%|
|FaRLiP F1-score|80.35%|86.87%|
|Accuracy|84.48%|82.98%|
|Balanced accuracy|84.54%|82.54%|

The gate reduced FaRLiP false-positive predictions by 80.20% and increased precision at the expense of recall. On retained pixels only, accuracy was 91.57% (coverage 90.61%); the difference in evaluation denominators must be reported. When rejected annotated target pixels are counted as errors, end-to-end accuracy decreases. The chosen Combined SVM provides a fixed comparison; it is not claimed to outperform all nine evaluated models. See `results/models/independent\\\_test\\\_performance.csv` and the development notebooks for the other models.

## 7\. Repository structure and outputs

```text
image-identify\\\_github/
  README.md
  requirements.txt
  .gitignore
  assets/                          # Published reference and example prediction
  data/lambda-sahara/               # Four environmental example LIF files
  exploratory/non\\\_target\\\_discovery/ # WS17 discovery provenance
  notebooks/                        # 12 development, discovery and inference notebooks
  results/
    cultures/                       # Labelled culture extracts
    WS14-32\\\_envir\\\_lambda/            # WS14 training data and ROI annotations
    WS17\\\_envir\\\_lambda/               # WS17 reference data and ROI annotations
    explainability/                 # Small analysis summary tables
    models/                         # Trained FaRLiP model bundle + metrics
  target\\\_gate\\\_data/
    non\\\_target/                     # Reference-based provisional annotations
    non\\\_target\\\_unsupervised/        # Additional development annotations
    non\\\_target\\\_unsupervised\\\_exploratory/ # Excluded exploratory annotations
    non\\\_target\\\_integrated/          # Integrated development set
    models/                         # Trained Target Gate
```

Generated outputs from 04 are saved to `results/predictions/two\\\_stage/<dataset>\\\_series<index>\\\_ch<channel>\\\_<strategy>\\\_p<percentile>/`. Each run exports a prediction `.npz` with original and refined spatial maps, gate scores, predictions, masks, wavelength metadata and filtering parameters; classification and refinement summary CSVs; single-stage versus two-stage classification, class spectra and representative-region figures; and a pixel-resolution refined map. `results/prepared/`, training checkpoints and prediction runs are intentionally not distributed or tracked by default.

## 8\. Interpretation and limitations

* WS17 was held out of model fitting but informed atypical-spectrum reference discovery before Target Gate development. It is not a completely blind, external validation sample for the full two-stage workflow.
* The non-target class is provisionally annotated from fluorescence shape and manual review; it is not a confirmed biological identity. There are no independent WS17 non-target reference labels establishing a non-target recall on the test image.
* Pixel-level predictions, connected regions and fluorescence intensity are not equivalent to cell counts, biomass, gene expression, or photosynthetic rates. In particular, representative spectra are selection-dependent qualitative illustrations.
* The optional intensity refinement can exclude genuine faint cells. Retain the broad map and report the chosen percentile; do not infer improved quantitative performance from visual cleanliness alone.
* Validate new environments, strains, instruments and acquisition settings before making biological claims. Do not use the test image to tune the gate threshold or claim revised reference annotations without independent review.

## 9\. Related publication and data use

The related biological study is *Far-red light photosynthesis contributes to the ecology of an inland sabkha ecosystem*, **ISME Communications** (2026), [DOI: 10.1093/ismeco/ycag370](https://doi.org/10.1093/ismeco/ycag370). The published Figure 2A example in `assets/WS14\\\_reference\\\_example.webp` is cropped/adapted from that article; © The Author(s) 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It is a biological reference, not a result of this subsequent ML workflow.

The included LIF copies preserve acquisition settings and image payload bytes; only the local account name in the embedded experiment path has been redacted (same-length replacement). The original raw files are unchanged. Only the four designated WS14/WS17 examples and their relevant derived files are included; other experimental data are excluded. Consult the paper's data-availability statement and obtain permission before sharing additional raw or derived data. Publication rights for the included culture-derived extracts and serialized models should be confirmed before a public release.

A software license has not yet been selected. Add an appropriate `LICENSE` file before licensing the code for public reuse; the article's CC BY license does not itself license all code, models or underlying data.

## 10\. Contact

If you have any questions regarding this repository, please contact [Shujie Wu](mailto:shujiewu77@gmail.com).

