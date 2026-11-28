# E-Commerce Sales Analysis

Open `CSV_to_SQL.ipynb` with the repository root as the notebook kernel's working directory. The notebook reads CSV files from the included `archive/` directory.

Add `geolocation.csv` from the source dataset to `archive/` before running the import. The notebook checks that all required CSVs are present before connecting to MySQL.

The import also requires a running local MySQL server with an existing `ecommerce` database. Configure the notebook's connection settings for your local instance before running the import.
