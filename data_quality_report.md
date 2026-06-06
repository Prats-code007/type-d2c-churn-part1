# Data Quality Report

## Overview
Dataset: D2C Personal Care Brand — Churn Intelligence Project  
Total Customers: 2400 | Total Orders: 10009 | Support Tickets: 1921

## Missing Values Found
| Dataset | Column | Missing Count | Impact |
|---------|--------|---------------|--------|
| customers | loyalty_tier | 1386 | High — affects segmentation |
| customers | skin_type | 401 | Medium — affects personalization |
| orders | rating | 80 | Low — minor impact |

## Duplicate Records
No duplicate rows or IDs found in any dataset.

## Key Issues
1. loyalty_tier missing in 58% of customers — cannot segment by loyalty without imputation
2. skin_type missing in 17% of customers — limits product personalization
3. order rating missing for 80 orders — can be filled with median

## Leakage Warning
rfm_modeling_snapshot.csv contains churn_next_60d — this is the TARGET variable. Never use as model input feature.

## Recommendations
- Impute loyalty_tier using order frequency and monetary value
- Fill skin_type with Unknown category
- Fill missing ratings with median rating
