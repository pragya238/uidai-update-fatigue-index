# Update Fatigue Index (UFI)

This repository presents the implementation of the **Update Fatigue Index (UFI)**,
a novel metric designed to quantify Aadhaar demographic update burden
across Indian districts and states.

## Motivation
Frequent Aadhaar updates impose hidden administrative effort on citizens.
However, there is no unified metric to identify high-friction regions.

## Proposed Metric
**Update Fatigue Index (UFI)** is defined as:

UFI = (Total Demographic Updates / Total Aadhaar Enrolments) × 1000

## Data Sources
- Aadhaar Demographic Update Dataset
- Aadhaar Enrolment Dataset  
(Source: UIDAI / data.gov.in – anonymized & aggregated)

## Methodology
- Data aggregation at district and state levels
- Denominator stabilization using minimum enrolment threshold
- Classification into Low / Medium / High fatigue regions
- Visualization of high-fatigue states

## Files
- `ufi_analysis.ipynb` – Complete Python analysis and visualizations

## Tools Used
- Python
- Pandas
- Matplotlib

## Hackathon
UIDAI Data Hackathon 2026
