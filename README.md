# Transportation Risk Analytics

Exploratory traffic crash analytics and injury classification across distinct datasets.

## Overview

Portfolio adaptation of earlier individual traffic EDA and a collaborative multi-source traffic analysis. The notebook is independently refactored with AI assistance; the original group contributions are acknowledged, not represented as solely authored work. This is retrospective research, not a live risk prediction system.

## Methodology

- Derive a binary injury outcome from reported injury counts.
- Separate outcome fields from predictors; compare seven classifier families and a dummy baseline.
- Fit imputers and encoders only on training data; assess macro F1 and balanced accuracy.
- Explore UK and US crash data separately, with clear schema checks.

## Getting started

1. Clone or download this repository.
2. Install dependencies: `pip install pandas matplotlib 'scikit-learn>=1.2' jupyter`.
3. Place an authorized copy of `crashdata2011-2020.csv` alongside the notebook. Optionally provide `crashdata2005.csv` and `data_V.csv` to run the additional EDA. Dataset definitions differ across sources; do not pool severity labels.
4. Open [`transportation_risk.ipynb`](./transportation_risk.ipynb) in Jupyter or Google Colab and run the cells in order.

## Results

The notebook generates evaluation metrics and plots when run. Outputs are deliberately cleared in this portfolio copy; the updated pipeline has not been executed against the original data, so no performance figures are claimed here.

## Provenance and limitations

This is an AI-assisted portfolio adaptation of prior notebook work. Original Colab notebooks remain unchanged. The earlier combined traffic notebook was collaborative; this version does not reproduce collaborators’ source code. No private data, datasets, or Drive paths are included. Verify data access and licensing before redistributing any dataset. See the notebook for analysis limitations.
