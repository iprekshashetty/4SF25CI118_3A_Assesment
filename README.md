# US Road Accident Analysis Using PySpark

## Project Overview
This project processes and analyzes the **US Accidents (2016–2023)** dataset using **PySpark** in **Databricks**. It covers the full 12-task data engineering pipeline: ingestion, quality checks, schema validation, transformations, null handling, duplicate removal, and saving the cleaned output in **Parquet** format.

## Dataset Details
* **Dataset Name:** US Accidents (2016–2023)
* **File Name:** `US_Accidents_March23.csv`
* **Original File Size:** ~3.06 GB (`[INSERT EXACT SIZE FROM TASK 3.b]`)
* **Total Records (Raw):** ~7.73 million (`[INSERT EXACT COUNT FROM TASK 3.e]`)
* **Total Columns (Raw):** 46
* **Source URL:** https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true

*(The original CSV and ZIP files are excluded from this repository due to GitHub's 100 MB file size limit.)*

## Environment & Tools Used
* **Platform:** Databricks (Unity Catalog Volumes)
* **Language & Engine:** Python, PySpark (built-in Databricks `spark` session)
* **Input Path:** `/Volumes/workspace/default/asssesment_dataset/US_Accidents_March23.csv/US_Accidents_March23.csv`
* **Output Path:** `/Volumes/workspace/default/asssesment_dataset/us_accidents_processed.parquet`

## Pipeline Summary (Tasks 1–12)
* **Task 1 (Dataset Acquisition):** Uploaded `US_Accidents_March23.zip` to the Unity Catalog Volume and extracted it using Python's `zipfile` module.
* **Task 2 (Environment Setup):** Imported `pyspark.sql.functions` and `pyspark.sql.types`, set `file_path`, and verified it with `dbutils.fs.ls()`.
* **Task 3 (Initial Analysis):** Checked file size, column names, total rows, inferred schema, total columns, and first 5 rows.
* **Task 4 (Read CSV with Options):** Read the CSV using `header="true"`, `delimiter=","`, `inferSchema="true"`, `nullValue=""`, and `mode="PERMISSIVE"`.
* **Task 5 (Corrupted Record Detection):** Re-read with `PERMISSIVE` mode and `columnNameOfCorruptRecord="_corrupt_record"` to check for malformed rows.
* **Task 6 (Schema Validation):** Defined a custom `StructType` schema for all 46 columns (`ID` set to `nullable=False`) and re-read the CSV to enforce exact data types.
* **Task 7 (Exploration & Quality Checks):** Ran `.describe()`, checked for invalid `Severity` (outside 1–4) and negative `Distance(mi)`, checked duplicate `ID`s, and counted nulls in key columns.
* **Task 8 (Transformations):** Applied 9 transformations (drop unused columns, rename columns with symbols, standardize strings, extract `Year`/`Month`/`Hour`, compute `Duration_Minutes`, add `Severity_Label`, filter invalid values, add `Data_Source`, and aggregate top 10 states).
* **Task 9 (Null Handling):** Dropped rows missing core fields (`ID`, `Start_Time`, `End_Time`, `State`, `Severity`), filled missing text columns with `"Unknown"`, and filled missing numeric weather fields with column averages.
* **Task 10 (Duplicate Removal):** Deduplicated records on `ID` using `dropDuplicates(["ID"])`.
* **Task 11 (Final Validation):** Compared raw vs. final row and column counts, verified final schema, and displayed sample cleaned records.
* **Task 12 (Write to Parquet):** Saved the final DataFrame in Parquet format (`overwrite` mode), verified the output files with `display(dbutils.fs.ls(...))`, and read it back to confirm row count and schema.

## Transformations Applied
* **Drop Columns:** Removed `End_Lat`, `End_Lng`, `Turning_Loop`, `Civil_Twilight`, `Nautical_Twilight`, and `Astronomical_Twilight`.
* **Rename Columns:** Replaced symbols for SQL/Parquet compatibility (`Distance(mi)` → `Distance_mi`, `Temperature(F)` → `Temperature_F`, `Humidity(%)` → `Humidity_pct`, `Visibility(mi)` → `Visibility_mi`, `Wind_Speed(mph)` → `Wind_Speed_mph`).
* **String Standardization:** Applied `upper()` and `trim()` on `State`, and `trim()` on `City`.
* **Date/Time Extraction:** Extracted `Year`, `Month`, and `Hour` from `Start_Time`.
* **Calculated Column:** Added `Duration_Minutes` using `unix_timestamp()`.
* **Conditional Column:** Added `Severity_Label` (`Low`, `Moderate`, `High`, `Critical`) using `when()`/`otherwise()`.
* **Filtering:** Removed rows with negative `Distance_mi` or negative `Duration_Minutes`.
* **Literal Column:** Added `Data_Source` (`US_Accidents_2016_2023`).
* **Aggregation & Sorting:** Grouped by `State` to find the top 10 states by accident count, average severity, and average duration.

## Data Quality Findings
* **Corrupted Records:** `[INSERT RESULT: e.g., None found (_corrupt_record column not created)]`
* **Parsing Mode:** Used `PERMISSIVE` mode so bad rows can be safely inspected instead of crashing (`FAILFAST`) or silently dropping data (`DROPMALFORMED`).
* **Null Handling:** Kept weather-missing rows by imputing averages instead of dropping large portions of the dataset.
* **Duplicates Removed:** Before: `[INSERT COUNT]` | After: `[INSERT COUNT]` | Removed: `[INSERT COUNT]`

## Challenges and Solutions
* **Large CSV upload failure:** Direct browser upload of the ~3 GB CSV failed, so the dataset was compressed into a `.zip` archive, uploaded to the Databricks Unity Catalog Volume, and extracted using Python's `zipfile` module.
* **Nested extraction path:** Extracting into a folder named `US_Accidents_March23.csv` created a double path (`.../US_Accidents_March23.csv/US_Accidents_March23.csv`). This was resolved by verifying the exact path with `dbutils.fs.ls()`.
* **Special characters in column names:** Columns with `()` and `%` were renamed to clean underscore formats before saving to Parquet to ensure SQL and Parquet compatibility.
* **Missing values:** Applied targeted row drops, `"Unknown"` categorical filling, and column-average imputation based on column types.

## Conclusion
The US Accidents (2016–2023) dataset was successfully processed using PySpark in Databricks. Data exploration, cleaning, transformations, quality checks, and Parquet storage were performed end to end. This project demonstrates how Apache Spark can be used to prepare large-scale real-world datasets for downstream analysis.

## Repository Contents
* Assesment_final(1).ipynb` – Complete PySpark notebook (Tasks 1–12).
* README.md – Project documentation.
* parquet_output.png – Screenshot of Parquet output verification in Databricks.
