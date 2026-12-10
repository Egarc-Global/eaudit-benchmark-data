# eAudit Analytics benchmark datasets

Synthetic invoice data at four sizes, used to benchmark eAudit Analytics. Use it to test or compare any data tool on the same inputs.

| Dataset | Rows | File | Download size | Unzipped size |
|---|---:|---|---:|---:|
| Invoices 1M | 1,000,000 | `invoices_1m.csv.gz` | 33 MB | 117 MB |
| Invoices 10M | 10,000,000 | `invoices_10m.csv.gz` | 327 MB | 1.17 GB |
| Invoices 20M | 20,000,000 | `invoices_20m.csv.gz` | 653 MB | 2.34 GB |
| Invoices 50M | 50,000,000 | `invoices_50m.csv.gz` | 1.63 GB | 5.85 GB |

**Download the files from the [Releases](../../releases/latest) page.** The data files are attached to the release; they are not stored in the repository itself.

Each file is a comma-separated CSV with a header row, compressed with gzip. Unzip it before opening in tools that cannot read `.gz` files. Excel opens at most 1,048,576 rows, so only the 1M file fits in a single sheet.

When loading, keep `beneficiary_account` as text so leading zeros are not lost.

Each smaller dataset is exactly the first rows of the larger ones: the 1M file is the first 1,000,000 rows of the 10M, 20M and 50M files, and so on. Rows are in their original order.

## Columns

| Column | Type | Description |
|---|---|---|
| `invoice_no` | text | Invoice number, `INV-` followed by 10 digits |
| `invoice_date` | date | Invoice date |
| `due_date` | date | Payment due date |
| `vendor_id` | text | Vendor code, 20,000 distinct vendors |
| `vendor_name` | text | Vendor name, `Vendor <number>` |
| `beneficiary_account` | text | Bank account number, kept as text (many start with `0`) |
| `currency` | text | Always `TZS` |
| `amount` | decimal | Invoice amount, two decimal places; includes zeros and negatives |
| `tax_amount` | decimal | Tax amount, two decimal places |
| `status` | text | `APPROVED`, `PAID` or `PENDING` |
| `SOURCE_TABLE` | text | Name of the batch the row came from |

All values are generated. No real vendors, accounts or transactions are included.

## Known answers

Use these to confirm a download or to check another tool's results. "Filtered" means invoices dated 2025-01-01 or later with an amount of at least 2,500,000.

| Check | 1M | 10M | 20M | 50M |
|---|---:|---:|---:|---:|
| Rows | 1,000,000 | 10,000,000 | 20,000,000 | 50,000,000 |
| Filtered count | 244,388 | 2,449,486 | 4,898,804 | 12,246,036 |
| Filtered amount total | 905,201,954,728.35 | 9,067,725,294,522.92 | 18,133,222,186,079.33 | 45,325,211,940,947.55 |
| Amount total | 2,456,202,072,646.27 | 24,552,674,751,962.23 | 49,111,918,547,848.90 | 122,767,480,614,116.76 |
| Zero amounts | 109 | 1,026 | 2,049 | 5,078 |
| Negative amounts | 96 | 988 | 2,076 | 5,111 |
| Repeated invoice numbers | 0 | 5,014 | 10,072 | 25,051 |
| Search “pending” in text columns (rows) | 333,482 | 3,333,686 | 6,666,456 | 16,665,260 |

Totals are exact to the cent when amounts are summed as decimals. Summing them as floating-point numbers can differ by a few cents on the larger files.



## How to time it

The published eAudit Analytics times are the app's own processing time, recorded in milliseconds.

- **Operations that run a command** (Count, Total, Extract, Summarize, Join and others): run the command in the script editor. Script History shows how long each run took; times over a second are rounded. For exact milliseconds, open the workspace database with [DuckDB](https://duckdb.org) after closing the app, or on a copy of the file, and run:

  ```sql
  SELECT id, command, row_count, duration_ms
  FROM _meta.command_log
  ORDER BY id DESC
  LIMIT 20;
  ```

  The database is in the `databases` folder of the workspace:

  | System | Folder |
  |---|---|
  | macOS | `~/Library/Application Support/com.egarcglobal.desktop/workspaces/<workspace>/databases/` |
  | Windows | `%APPDATA%\com.egarcglobal.desktop\workspaces\<workspace>\databases\` |
  | Linux | `~/.local/share/com.egarcglobal.desktop/workspaces/<workspace>/databases/` |

- **Actions on screen** (open, filter, search, sort, profile): use the fetch time in the grid footer, or time from the click until the result is visible.
- **Export, import and save:** time from the click until the file is finished, the table is created, or the saved table appears.

For a fair comparison, run each operation once to warm up and then three more times, and use the middle value. Close other heavy programs, and note the computer's processor, memory and disk type. Other tools can be timed the same way: measure only the operation, not loading the file.
