# Data documentation

## Source
National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023 cycle, published by the U.S. Centers for Disease Control and Prevention (CDC), National Center for Health Statistics.

Official portal: https://wwwn.cdc.gov/nchs/nhanes/

## Files used
The notebook downloads these SAS transport (.XPT) files:
- DEMO_L — demographics
- DPQ_L — Patient Health Questionnaire (PHQ-9) items
- PAQ_L — physical activity / sedentary-time variable
- SLQ_L — sleep variables
- SMQ_L — smoking history
- ALQ_L — alcohol-use history

Files are merged using participant sequence number `SEQN`, with demographic data as the starting table and left joins for the remaining files.

## Analytic population and outcome
The notebook restricts data to adults aged 18 years or older and excludes participants with incomplete PHQ-9 item responses. Elevated depressive symptoms are defined as PHQ-9 total score ≥10. This is a screening threshold, not a clinical diagnosis.

The notebook reports 5,455 participants: 723 with PHQ-9 ≥10 and 4,732 with PHQ-9 <10.

## Predictors
Age, sex, family income-to-poverty ratio, sleep duration, sedentary time, smoking history, and lifetime alcohol use.

## Access and privacy
The notebook retrieves public NHANES files directly from CDC URLs. Raw datasets are not stored in this repository. Do not commit private, identifiable, or restricted data.
