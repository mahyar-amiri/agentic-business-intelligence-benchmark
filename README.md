# Agentic Business Intelligence Benchmark

A benchmark suite of **5 sample datasets (L0–L4)** and **200 analytical questions** designed to evaluate AI/agentic Business Intelligence (BI) systems across increasing schema complexity, file formats, and reasoning difficulty.

## Overview

- **5 difficulty levels** (`L0` to `L4`) covering CSV, Excel (`.xlsx`), and relational SQLite databases.
- **200 benchmark questions** total (`40` per dataset): `10` easy, `15` medium, and `15` hard.
- **Consistent schema definitions** (`db.dbml`) aligned with each dataset and its questions.
- **Dates:** Gregorian format (`YYYY-MM-DD` / `YYYY-MM-DD HH:mm`), years `2021–2025` (with forecast questions referencing `2026`). Weekends are Saturday and Sunday.
- **Currency:** Numeric values expressed in generic `currency units`.
- **Categorical values:** Lowercase `snake_case` enums (except L4's existing `UPPER_SNAKE_CASE` order/payment enums, L3's single-letter codes `m`/`f`/`p`/`d`/`a`, and L2's official brand names).

## Repository Structure

```text
agentic-business-intelligence-benchmark/
├── L0_gas/
│   ├── db.csv
│   ├── db.dbml
│   └── test_dataset.csv
├── L1_cinema/
│   ├── db.csv
│   ├── db.dbml
│   └── test_dataset.csv
├── L2_electronics/
│   ├── db.xlsx
│   ├── db.dbml
│   └── test_dataset.csv
├── L3_blog/
│   ├── db.db
│   ├── seed.sql
│   ├── db.dbml
│   └── test_dataset.csv
└── L4_ecommerce/
    ├── db.db
    ├── seed.sql
    ├── db.dbml
    └── test_dataset.csv
```

## Datasets Summary

| Level | Folder | Domain | Format | Tables / Sheets | Rows |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **L0** | `L0_gas/` | Gas station fuel sales | CSV | `fuel_sales` | 1,000 |
| **L1** | `L1_cinema/` | Cinema ticket sales | CSV | `cinema` | 1,000 |
| **L2** | `L2_electronics/` | Consumer electronics catalog | Excel (`.xlsx`) | `phones` (151), `laptops` (665), `smart_watches` (20) | 836 |
| **L3** | `L3_blog/` | Blog publishing platform | SQLite (`.db` + `.sql`) | `authors` (200), `articles` (1,000) | 1,200 |
| **L4** | `L4_ecommerce/` | E-commerce store | SQLite (`.db` + `.sql`) | `customers` (200), `products` (200), `orders` (1,000), `order_items` (3,016) | 4,416 |

## File Descriptions

Each dataset folder contains the following files:

- **`test_dataset.csv`** — Benchmark questions in CSV format with columns:
  - `id`: Unique question identifier (`001–040` for L0, `101–140` for L1, `201–240` for L2, `301–340` for L3, `401–440` for L4).
  - `level`: Difficulty tier (`easy`, `medium`, or `hard`).
  - `input`: Natural-language analytical question.
- **`db.dbml`** — Database Markup Language (DBML) schema describing enums, tables, column types, primary/foreign keys, business rules, and sample records.
- **Database file(s):**
  - `db.csv` (L0, L1): Flat single-table dataset encoded in UTF-8.
  - `db.xlsx` (L2): Multi-sheet Excel workbook with no foreign-key relationships.
  - `seed.sql` & `db.db` (L3, L4): SQL schema and seed script alongside the pre-built SQLite database.

## Rebuilding SQLite Databases (L3 & L4)

To regenerate `db.db` from `seed.sql`:

```bash
sqlite3 L3_blog/db.db < L3_blog/seed.sql
sqlite3 L4_ecommerce/db.db < L4_ecommerce/seed.sql
```

Or with Python:

```python
import sqlite3
from pathlib import Path

for folder in ["L3_blog", "L4_ecommerce"]:
    db_path = Path(folder) / "db.db"
    if db_path.exists():
        db_path.unlink()
    sql = (Path(folder) / "seed.sql").read_text(encoding="utf-8")
    with sqlite3.connect(db_path) as conn:
        conn.executescript(sql)
```

## Question Difficulty Distribution

| Level | Easy | Medium | Hard | Total |
| :--- | :---: | :---: | :---: | :---: |
| `L0_gas` | 10 | 15 | 15 | 40 |
| `L1_cinema` | 10 | 15 | 15 | 40 |
| `L2_electronics` | 10 | 15 | 15 | 40 |
| `L3_blog` | 10 | 15 | 15 | 40 |
| `L4_ecommerce` | 10 | 15 | 15 | 40 |
| **Total** | **50** | **75** | **75** | **200** |