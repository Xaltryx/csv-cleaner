# CSV Cleaner

Cleans a CSV file and splits it into good rows and flagged rows.

## Features

- Trims extra spaces
- Flags `ERROR`, `UNKNOWN`, `NULL`, `N/A` and missing values
- Finds duplicates by ID column or full row
- Explains why each row was flagged

## Run it

```bash
python clean_csv.py customers.csv customer_id      # no dependencies
pip install pandas
python clean_csv_v2.py customers.csv customer_id   # for large files
```

The ID column is optional. Output goes to `customers_cleaned_data.csv` and `customers_flagged_data.csv`.

## Test

```bash
pip install pytest pandas
pytest   # one test needs a customers.csv file in this folder
```

## Built with

Python, Pandas
