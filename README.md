# Multi-CSV Loader using SSIS (ForEach Loop Container)

Automatically load multiple CSV files from a folder into a single SQL Server table using an SSIS package with a ForEach Loop Container. This package demonstrates how to process any number of CSV files dynamically without creating multiple data sources.

---

## Table of contents

- Overview
- Features
- Prerequisites
- Repo contents
- SSIS package design (step-by-step)
- Variables & Expressions
- SQL table (DDL)
- Sample CSV format
- How to run & test
- Troubleshooting
- Contributing
- License

---

## Overview

This project shows how to build an SSIS package that iterates through CSV files in a folder and loads each file into the same SQL Server table (append). The ForEach Loop Container enumerates files and uses an expression to set the Flat File connection at runtime.

---

## Features

- ForEach Loop Container to iterate over `.csv` files
- Dynamic Flat File connection via SSIS expression
- Single Data Flow Task reused for every file
- Loads all rows into a single SQL Server table (append)
- Example CSV test files included

---

## Prerequisites

- SQL Server (example uses SQL Server 2022)
- SQL Server Data Tools (SSDT) / Visual Studio with SSIS extension
- Permission to create tables and run SSIS packages on the target SQL Server
- Folder containing CSV files (local or UNC path)

---

## Repo contents

- SSIS package project files (your .dtproj / .dtsx files)
- csv_files.zip — sample CSV files for testing
- this README.md

(Adjust names if your project layout differs.)

---

## SSIS package design (quick guide)

1. Add a ForEach Loop Container to the Control Flow.
   - Enumerator: ForEach File Enumerator
   - Folder: path to your CSV folder (or use a package variable / expression)
   - Files: `*.csv`
   - Retrieve file name: choose "Name and extension" (or "Fully qualified" depending on how you build the path)

2. Create variables
   - `User::FileName` (String) — holds the file name (if you chose "Name and extension")
   - `User::FolderPath` (String) — optional base folder path (e.g., `C:\YourFolder\`)
   - `User::FlatFileConnectionString` (String) — used by the Flat File Connection Manager (via expression)

3. In the ForEach Loop, map the file name to `User::FileName` (or full path variable if you used "Fully qualified").

4. Add a Data Flow Task inside the ForEach Loop.

5. Inside Data Flow:
   - Flat File Source:
     - Use a Flat File Connection Manager configured for one sample CSV (schema only).
     - In the Connection Manager properties, set an Expression on the `ConnectionString` (or custom property) to point to the current file.
   - OLE DB Destination:
     - Map columns to the destination table (dbo.CSV_Import).
     - Set `Data access mode` to `Table or view - fast load` if desired.

---

## Variables & Expressions

Typical expression when you store folder and file name separately:

FlatFile Connection's ConnectionString expression:
```
@[User::FolderPath] + @[User::FileName]
```

If the ForEach returns the fully qualified path, you can assign it directly to the Flat File ConnectionString:

```
@[User::FilePath]   -- if you created User::FilePath and mapped the enumerator to it
```

Note: In some Flat File Connection Manager versions the property is `ConnectionString`; in others, use the appropriate property for the manager. Test with one file first.

---

## SQL table (DDL)

Create the destination table used in examples:

```sql
CREATE TABLE dbo.CSV_Import
(
    SaleID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2),
    OrderDateKey INT
);
```

All files load into this same table and append rows.

---

## Sample CSV format

Each CSV file should follow the same column order and types. Example header (first row) and a sample row:

```
SaleID,ProductID,Quantity,Price,OrderDateKey
1001,200,3,29.99,20251201
```

If your CSVs include a header row, configure the Flat File Connection Manager to skip headers (or treat them as column names) consistently.

---

## How to run & test

1. Place your CSV files in the configured folder (or update `User::FolderPath` accordingly).
2. Ensure the destination database and dbo.CSV_Import table exist.
3. Open the SSIS project in SSDT/Visual Studio.
4. Validate the Flat File Connection Manager expression resolves correctly (TestConnection).
5. Execute the package — the ForEach Loop will process each `.csv` and load into dbo.CSV_Import.
6. Verify results:
   ```sql
   SELECT COUNT(*) FROM dbo.CSV_Import;
   SELECT TOP (100) * FROM dbo.CSV_Import ORDER BY SaleID;
   ```

---

## Troubleshooting

- "Column count mismatch" — ensure every CSV has the same columns and ordering as the Flat File Connection Manager definition.
- "Cannot find file" — confirm `User::FolderPath` and `User::FileName` combine to a valid path; test the expression.
- Encoding issues — set the correct code page/encoding in the Flat File Connection Manager.
- Transaction/locking issues — check destination DB permissions and locking behavior; consider batch size settings for fast load.

---

## Testing assets

- csv_files.zip — contains sample CSV files used during development (place contents into the folder referenced by the package).

---

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-change`
3. Make changes and add clear commit messages
4. Submit a pull request describing what you changed and why

---

## License

Specify a license for your project (e.g., MIT). If you don't want to open-source it, add an appropriate license or remove this section.

---

## Notes / Next steps

- If you need support for differing CSV schemas, consider adding a metadata-driven mapping or additional transformations in the Data Flow.
- For very large files, tune the OLE DB Destination `Fast Load` options (batch size, commit size).
- If files may contain duplicates, consider adding deduplication logic or using a staging table with dedupe queries.

If you'd like, I can:
- Add this README to your repo as README.md,
- Generate a step-by-step screenshot guide for the SSIS package,
- Or create a sample SSIS package project with the described configuration.

Tell me which you'd like next.
```
