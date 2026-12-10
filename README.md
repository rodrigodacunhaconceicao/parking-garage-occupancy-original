# Multivariate Analysis of EU Socioeconomic Indicators

Exploratory academic work in Python on socioeconomic, health and social indicators across EU countries and age groups. The notebooks explore missing data, correlations, dimensionality reduction and factor analysis.

> **Repository organisation:** two independent projects are currently mixed in this repository. `MultivariateProject.ipynb` and `MultivariateProjectv2.ipynb` belong to the Python Multivariate Project. `report_AML.html` belongs to the separate Parking Garage project in R. They are not versions of the same project.

## Current Multivariate Project

The current work compares EU countries across the **young**, **middle-aged** and **old** groups using **`dataset_2.xlt`**, as confirmed by the author. The notebooks committed here still refer to the earlier four-file input setup documented below; they do not yet represent the current single-dataset workflow.

The separate R project is available at [parking-occupancy-prediction](https://github.com/rodrigodacunhaconceicao/parking-occupancy-prediction).

## Repository contents

| File | Purpose |
| --- | --- |
| [MultivariateProject.ipynb](MultivariateProject.ipynb) | First notebook version |
| [MultivariateProjectv2.ipynb](MultivariateProjectv2.ipynb) | Second notebook version, including KNN imputation and factor analysis |
| [report_AML.html](report_AML.html) | Parking Garage occupancy report in R — belongs to the separate parking project |

## Methods explored in the second notebook

- Filtering observations to the 27 EU countries.
- Descriptive statistics, histograms and standardised box plots.
- Missing-value inspection and KNN imputation.
- Correlation and partial-correlation matrices.
- Kaiser–Meyer–Olkin (KMO) diagnostics.
- Factor retention using eigenvalues, cumulative variance and a scree plot.
- Factor loadings, communalities and residual correlation diagnostics.
- Varimax and quartimax rotations.

## Running the earlier multivariate notebooks

Use Python with Jupyter, or open the second notebook in [Google Colab](https://colab.research.google.com/github/rodrigodacunhaconceicao/parking-garage-occupancy-original/blob/main/MultivariateProjectv2.ipynb).

For a local environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows, activate the environment with `.venv\Scripts\activate`.

The notebooks expect the following input files in their working directory:

```text
dataset_18_24.xlt
dataset_25_49.xlt
dataset_50_65.xlt
dataset_65plus.xlt
```

These earlier input files are **not included** in the repository. They belong to the older notebook workflow; the current Multivariate Project uses `dataset_2.xlt`. The Excel reader engine must match the actual format of these files.

## Reproducibility notes

The second notebook is an exploratory working document, rather than a clean, sequential pipeline:

- The variable-removal cells represent alternative experiments. Running all of them in order attempts to remove `voluntary_act%` twice and raises a `KeyError`. Choose the intended experiment and restart the kernel before rerunning.
- The 65+ dataset is loaded and filtered, but is not included in the current concatenation.
- Factor counts and interpretation comments should be reviewed after changing the selected variables.
- Dependencies are listed for setup convenience; the full environment is not version-locked.

Existing notebook outputs are available for inspection. A fresh end-to-end execution has not been verified without the source datasets.
