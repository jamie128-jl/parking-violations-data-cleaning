# Parking Violations Data Cleaning

This repository contains a PySpark notebook and dataset for a parking violations data cleaning project.

## Repository Contents

- `parking_violations_data_quality.ipynb`: main notebook with the full data quality workflow
- `parking-violations.csv`: source dataset used in the notebook

## Project Summary

The notebook applies a data quality pipeline to the parking violations dataset and documents both detection and correction steps. The workflow focuses on:

- uniqueness constraints on `summons_number`
- value constraints for dates, times, and vehicle year
- functional dependency checks
- reference-data validation for plate and jurisdiction codes
- outlier detection for `vehicle_year`
- entity resolution for `plate_id` and `street_name`

## Main Outputs

The notebook produces three main DataFrames:

- `parking_df_cleaned`: cleaned version of the source dataset
- `parking_df_required_element`: records with all required ticket elements present
- `parking_df_county`: records with a non-empty `violation_county`

## Tools Used

- PySpark
- Spark SQL
- RDD-based fingerprint clustering for entity resolution

## Notes

- The notebook preserves the full dataset and applies conservative cleaning rules.
- Invalid or placeholder values are typically replaced with `null`, while outliers are flagged when appropriate instead of being removed.
- The dataset is included in this repository so the notebook can be rerun without changing the input path.
