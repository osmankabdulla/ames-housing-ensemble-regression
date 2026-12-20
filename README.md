# Ames Housing: Feature Selection and Gradient Boosting

Regularization, parameter sweeps and randomized search; $14,343 recorded held-out MAE.

## Approach
- Explored feature selection and ridge regularization.
- Compared iterative parameter sweeps against randomized gradient-boosting search using repeated CV.
- Selected a candidate and evaluated held-out MAE.

## Recorded results
- Ridge notebook: best alpha 300 and CV RMSE $31,154.32.
- Gradient boosting notebook: final test MAE $14,342.53; manually tuned repeated-CV MAE $14,082.98.

## Limitations
Separate exercises use different metrics and objectives, so results cannot be compared directly. Assessment response cells were excluded from this portfolio edition; results refer to the original recorded model outputs. Code was not rerun after cleaning, including correction of the feature-selection selector reference.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [feature_selection.ipynb](feature_selection.ipynb)
- [gradient_boosting.ipynb](gradient_boosting.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Use the preprocessed Ames training/test inputs referenced by the notebooks. Confirm dataset-sharing rights.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.
