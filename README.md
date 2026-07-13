# Early ICU Deterioration Prediction with MIMIC-III

A tutorial notebook that walks through a full ML workflow on MIMIC-III: building
an adult ICU cohort, defining an in-hospital mortality label, engineering simple
features, and training/comparing three baseline models (logistic regression,
random forest, gradient boosting).

## Data

Requires credentialed access to [MIMIC-III Clinical Database v1.4](https://physionet.org/content/mimiciii/1.4/)
via PhysioNet. This repo does not include any MIMIC-III data or patient-level
output, only code. Update the `MIMIC_DIR` path in the first code cell to point
at your local copy of the database before running.

## Contents

- `Early_ICU_Deterioration_MIMICIII.ipynb` - the full tutorial notebook

## Note

This is a learning exercise built for a self-learning tutorial assignment, not
a clinical tool.
