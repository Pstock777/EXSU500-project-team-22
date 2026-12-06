# Predicting Elevated Depressive Symptoms Using NHANES Data

## Project overview
This project evaluates whether machine-learning models can identify elevated depressive symptoms among U.S. adults using selected demographic, behavioural, and health-related variables from the National Health and Nutrition Examination Survey (NHANES) 2021–2023 cycle.

**Research question:** Can machine-learning models distinguish adults with elevated depressive symptoms (PHQ-9 score ≥10) using the selected predictors?

## Dataset and sample
The analysis combines NHANES 2021–2023 files for demographics (DEMO_L), depression questionnaire (DPQ_L), physical activity (PAQ_L), sleep (SLQ_L), smoking (SMQ_L), and alcohol use (ALQ_L). Files are merged using participant identifier `SEQN`.

The notebook reports 5,455 adults with complete PHQ-9 responses, including 723 participants (13.3%) with PHQ-9 scores ≥10. Participants with incomplete PHQ-9 responses are excluded.

## Predictors
Age, sex, family income-to-poverty ratio, sleep duration, sedentary time, smoking history, and lifetime alcohol use.

## Methods
The notebook compares logistic regression, random forest, and histogram-based gradient boosting. Data are split into training (70%), validation (15%), and held-out test (15%) subsets using stratification. Numeric variables are median-imputed and standardized; categorical variables are most-frequent imputed and one-hot encoded. The random forest was selected based on validation AUPRC.

## Repository structure
- `notebooks/`: analysis notebook and model code.
- `results/`: exported model metrics and figures (add after running the notebook).
- `paper/`: final manuscript (add the final PDF when ready).
- `DATA.md`: data sources, files, and variable definitions.
- `requirements.txt`: Python dependencies.

## Reproducing the analysis
1. Install packages listed in `requirements.txt`.
2. Open `notebooks/NHANES_Depression_Colab_Fresh.ipynb` in Jupyter or Google Colab.
3. Run the notebook from top to bottom. It downloads NHANES XPT files directly from CDC and generates evaluation tables and figures in the working directory.
4. Move generated CSV and PNG outputs into `results/` before committing them.

## Interpretation note
The outcome is a PHQ-9 symptom threshold and should not be described as a clinical diagnosis of depression. The notebook's bootstrap confidence intervals are ordinary row-bootstrap intervals, not NHANES survey-design-adjusted estimates. Results should be interpreted as model performance in this analytic sample, not as survey-weighted population estimates.

## Data availability
NHANES data are publicly available from the [CDC/National Center for Health Statistics](https://wwwn.cdc.gov/nchs/nhanes/). See [DATA.md](DATA.md) for the specific files used.

## License
See [LICENSE](LICENSE).
