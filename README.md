# Parking Violations Data Quality Pipeline

This repository contains a PySpark notebook for cleaning and validating a parking violations dataset.

## Contents

- `parking_violations_data_quality.ipynb`: main notebook with the full data quality workflow

## What This Notebook Does

The notebook builds a data cleaning pipeline around several data quality dimensions:

- uniqueness constraints on `summons_number`
- value constraints for dates, times, and vehicle year
- functional dependency checks
- reference-data validation for plate and jurisdiction codes
- outlier detection for `vehicle_year`
- entity resolution for `plate_id` and `street_name`

## Outputs

The notebook produces three main DataFrames:

- `parking_df_cleaned`: cleaned version of the original dataset
- `parking_df_required_element`: records with all required ticket elements present
- `parking_df_county`: records with a non-empty `violation_county`

## Tools Used

- PySpark
- Spark SQL
- RDD-based fingerprint clustering for entity resolution

## Notes

- The notebook preserves all original rows unless a later derived dataset applies filtering.
- Invalid or placeholder values are handled conservatively, typically by replacing them with `null` or flagging them for downstream analysis.
