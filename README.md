# Update Fatigue Index (UFI)

This repository contains the implementation of the **Update Fatigue Index (UFI)**,
a data-driven metric designed to quantify Aadhaar demographic update burden
across districts and states in India.

## Problem Statement
Frequent Aadhaar updates indicate hidden administrative burden on citizens.
Currently, there is no unified metric to identify high-friction regions.

## Solution
We propose **UFI**, defined as:

UFI = (Total Demographic Updates / Total Aadhaar Enrolments) × 1000

## Data Used
- Aadhaar Demographic Update Dataset
- Aadhaar Enrolment Dataset  
(Source: UIDAI / data.gov.in – aggregated, anonymized)

## Methodology
- Data cleaning and aggregation at district & state levels
- Denominator stabilization using minimum enrolment threshold
- Classification into Low / Medium / High fatigue zones

## Files
- `notebooks/ufi_analysis.ipynb` – complete Python analysis and visualizations

## Tools
- Python
- Pandas
- Matplotlib

## Hackathon
UIDAI Data Hackathon 2026
