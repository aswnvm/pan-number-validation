# PAN Validation and Analysis Project

## Overview

This project processes and validates **PAN (Permanent Account Number) data** from a dataset. It identifies **valid**, **invalid**, and **missing/incomplete PANs** and provides a concise summary report for data analysis or auditing purposes.

## Features

- **Data Cleaning:**  
  - Strips leading/trailing spaces  
  - Converts all PANs to uppercase  
  - Optionally removes non-alphanumeric characters  

- **PAN Validation:**  
  - Uses a regex pattern to identify **valid PANs**: `^[A-Z]{5}[0-9]{4}[A-Z]{1}$`  
  - Detects **invalid PANs** and separates them into a dedicated column  

- **Summary Report Generation:**  
  - Total records processed  
  - Total valid PANs  
  - Total invalid PANs  
  - Total missing or incomplete PANs  

- **Optional Deduplication:**  
  - Remove duplicates from PAN columns if required  
  - Maintain unique lists of invalid PANs

## Summary Example

| Metric                           | Count |
|---------------------------------|-------|
| Total Records Processed          | 9035  |
| Total Valid PANs                 | 3522  |
| Total Invalid PANs               | 5417  |
| Total Missing or Incomplete PANs| 96    |

## Usage

1. Load your dataset into a pandas DataFrame.  
2. Apply cleaning and validation functions.  
3. Generate the summary report to analyze PAN data quality.
