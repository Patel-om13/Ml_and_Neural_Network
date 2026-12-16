PIMA DIABETES DATA ANALYSIS

Overview

This notebook investigates data quality and compares
Random Forest and XGBoost classification models.

All 776 original observations are retained.
Identical cleaned predictor records share a group.

The random seed is 673 throughout.

Project structure

The project contains a data directory and a chatgpt
directory at the same directory level.

The data directory contains the original workbook:

MLNN_assignment_data_2026A.xlsx

The chatgpt directory contains:

pima_analysis.ipynb
README.md
requirements.txt

Setup

Use Python 3 and install the packages listed in
requirements.txt before running the notebook.

Open the notebook from the chatgpt directory.

Execution

Run all notebook cells in the supplied order using
the python3 kernel.

Automated execution can also be performed using
ExecutePreprocessor with a timeout of 900 seconds.

Run the following Python code from the chatgpt
directory:

import nbformat
from nbconvert.preprocessors import ExecutePreprocessor

with open("pima_analysis.ipynb", encoding="utf8") as f:
    notebook = nbformat.read(f, as_version=4)

executor = ExecutePreprocessor(
    timeout=900,
    kernel_name="python3"
)

executor.preprocess(
    notebook,
    {"metadata": {"path": "."}}
)

with open("pima_analysis.ipynb", "w", encoding="utf8") as f:
    nbformat.write(notebook, f)

Data preparation

The workbook is read as raw cell strings.

Original missing tokens are counted separately from
empty cells and formatting corrections.

Written insulin zeros are repaired to numeric zero
before clinical masking.

Zero measurements are masked in glucose, blood pressure,
skin thickness, insulin and BMI.

Ages outside the inclusive range 18 through 100 are
also masked.

Eight missingness indicators are generated before
distance weighted KNN imputation.

The imputer uses five neighbours.

MinMaxScaler is applied last.

The preprocessing pipeline is fitted independently
inside each training partition and validation fold.

Experimental design

The complete dataset is divided using two separate
stratified group aware outer cuts.

The first cut uses approximately 79 percent training
and 21 percent testing.

The second cut uses approximately 64 percent training
and 36 percent testing.

Within each outer training partition, approximately
20 percent of the records are reserved as a separate
curve holdout using stratified group assignment.

The remaining outer training records are used for
model fitting and hyperparameter searches.

Each cut therefore contains three distinct partitions:

Model fitting
Curve holdout
Outer testing

Identical cleaned record groups cannot cross these
three partitions within the same outer cut.

Each cut draws its curve holdout separately from its own
training records while sharing the same source dataset.

Alternative cuts may reuse records in different roles
and are not independent experiments.

Cross validation

Each hyperparameter search uses five shuffled
stratified group folds.

All folds are constructed exclusively from the model
fitting partition of the corresponding outer cut.

Neither the curve holdout nor the outer testing
partition is included in the search.

Model configurations

Default and randomised versions of Random Forest and
XGBoost are fitted for both outer cuts.

Each randomised search evaluates 25 sampled
hyperparameter configurations.

Balanced accuracy is the primary search metric.

ROC AUC is retained as an additional evaluation metric.

Class weighting candidates are either unweighted
or fixed using a positive class weight of 2.

Each search uses one job.

Each XGBoost estimator uses one thread and logloss
as its evaluation metric.

Curve evaluation

Tree and boosting round curves are calculated using
the model fitting and corresponding curve holdout
partitions.

The curves display balanced classification error.

Estimator counts begin at one.

The outer testing partitions are never used to choose
the estimator curves or their model configurations.

Error model selection

The four model configurations within each outer cut
are ranked using their corresponding curve holdout.

Balanced accuracy is the primary selection metric.

ROC AUC is used as the secondary selection metric.

The best model is recorded independently for each cut.

The primary detailed error analysis uses the 79/21 cut,
which is specified before model fitting.

Its selected model is evaluated on its corresponding
outer testing partition.

The primary cut can be changed before execution using
PRIMARY_ERROR_CUT in the configuration cell.

The primary cut must not be selected using observed
outer testing results.

Outputs

All figures are saved inside the charts directory as
PNG images.

The notebook produces eight confusion matrices,
four tree and boosting round curves, two grouped
performance charts and eight feature rank charts.

Additional figures include outcome distribution,
empirical cumulative distributions, Kendall tau
correlations, BMI and glucose bands and clinically
masked error groups.

The results_summary.json file records the original cleaning counts,
partition sizes, model parameters, search candidates,
evaluation metrics, feature importance and error groups.

Nonfinite values are converted to null before strict
JSON export.

The split_manifest.csv file records the group and
partition assignment of every original record.

The curve_model_selection.csv file records the model
rankings separately for each cut.

The original workbook is not modified.

Interpretation

Balanced accuracy and ROC AUC are the primary
performance comparison metrics.

Accuracy is interpreted relative to the majority
class baseline.

The alternative outer cuts share the original dataset
and should not be treated as independent experiments.

The feature bands are descriptive analysis categories
rather than diagnostic classifications.

Full dataset exploratory charts are descriptive only
and must not guide model selection after evaluation.