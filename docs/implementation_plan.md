# Implementation Plan - Unified Date-Based Data Pipeline (v4)

## Goal
Create a single, robust Python script (`unified_pipeline_v4.py`) that processes raw NFO SQL.gz dumps directly into the final, date-organized, spot-enriched Parquet format desired by the user.

## Key Features
1.  **End-to-End Automation**: Handles Spot extraction, Options extraction, Enrichment, and Organization in one run.
2.  **Direct Date Organization**: Skips the intermediate "Raw" folder containing thousands of files. Writes directly to `Date/Symbol` structure.
3.  **Spot Enrichment**: Enriches data *during* the extraction phase (in-memory) before writing to disk.
4.  **Memory Efficient**: Streams SQL data one table at a time.
5.  **Final Coalesce**: Automatically merges fragmented files in date folders into clean `part-0.parquet` files.

## Proposed Architecture

### 1. Spot Data Processing (Step 1)
*   **Input**: `das_nse_mod.sql.gz`
*   **Logic**: Extract `NIFTY` and `BANKNIFTY` spot indices.
*   **Output**: Update `data/spot_data/BANKNIFTY_all.parquet` and `NIFTY_all.parquet`.
*   **Action**: Load updated spot data into memory for Step 2.

### 2. Options Streaming & Enrichment (Step 2)
*   **Input**: `das_bankopt_mod.sql.gz`, `das_niftyopt_mod.sql.gz`
*   **Loop**: Read SQL file line-by-line using `gzip`.
*   **Per Table (Contract)**:
    1.  Parse `INSERT` values into Polars DataFrame.
    2.  **Enrich**: Join with in-memory Spot Data (using `join_asof`).
    3.  **Compute**: Calculate `moneyness`, `distance_from_spot`, `intrinsic_value`.
    4.  **Partition**: Split DataFrame by unique dates.
    5.  **Write**: Save as `Output/YYYY-MM-DD/SYMBOL/frag_{contract}.parquet`.

### 3. Final Coalesce (Step 3)
*   **Logic**: Iterate through all generated `Output/YYYY-MM-DD/SYMBOL/` folders.
*   **Action**:
    1.  Read all `frag_*.parquet` files.
    2.  Concatenate and Sort.
    3.  Write single `part-0.parquet`.
    4.  Delete `frag_*.parquet` files.

## Verification Plan
*   **Run on Sample**: Run on one SQL file (or limit to 50 tables) to verify structure.
*   **Check Output**: Verify `Output/2025-12-01/BANKNIFTY/part-0.parquet` exists and has spot columns.
*   **Row Count**: Compare total rows with raw extraction stats.

## Script Location
`scripts/data_processing/unified_pipeline_v4.py`
