# Finanzas mini-lakehouse: where to start

The goal is to turn BAC CSVs, alert emails and PDF statements into one clean table of transactions, sorted into categories, so you can see where your money goes.

## 0. Your real data stays private

Move your real files **out of this project**, for example to:

```
C:\Users\curio\Documents\finanzas-data\
  inbox\bac_csv\    <- the MM-25.csv files (currently in movimientos/)
  inbox\pdf\        <- estados de cuenta
  lake\             <- Delta tables (created by your code)
```

Your code finds that folder through `.env` (git ignores `.env`):

```
FINANZAS_DATA_DIR=C:\Users\curio\Documents\finanzas-data
```

- `.claude/settings.json` already stops Claude from reading those folders.
- `tests/fixtures/sample_bac.csv` is a **fake** file in the same format as the BAC export. Use it to practice, and when you ask for help.

## 1. Setup (uv)

```powershell
# install uv (once)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

cd C:\Users\curio\Documents\proyectos\TRANSACCIONES
uv init --package --name finanzas
uv python pin 3.13
uv add polars "deltalake<1.7" duckdb pyarrow pyyaml rapidfuzz python-dotenv
uv add --dev pytest ruff marimo
git init
```

Known gotchas on this PC:
- **`deltalake` 1.7.0 is blocked by Windows Smart App Control** ("Una directiva de Control de aplicaciones bloqueó este archivo"). Version 1.6.6 works, which is why the command pins `<1.7`.
- **DuckDB needs `pyarrow`** to query a Polars DataFrame directly.
- **Polars prints tables with box-drawing characters, which the Windows console can't show by default.** Set `$env:PYTHONUTF8=1`, or you'll get a `UnicodeEncodeError`.

Daily commands:
- `uv run python script.py`
- `uv run pytest`
- `uv run marimo edit notebooks/dashboard.py`

## 2. First script: read the BAC CSV with Polars

The export has 3 sections: a summary header, the **Detalle** rows and the **Resumen** totals. It's encoded in `cp1252` (not UTF-8), and every field is padded with spaces.

```python
# scratch/explore.py   -> uv run python scratch/explore.py
import io
from pathlib import Path
import polars as pl

lines = Path("tests/fixtures/sample_bac.csv").read_text(encoding="cp1252").splitlines()
start = lines.index("Detalle de Estado Bancario") + 1
end = lines.index("Resumen de Estado Bancario")
detail = "\n".join(l for l in lines[start:end] if l.strip())

df = pl.read_csv(io.StringIO(detail))
print(df.columns)            # notice the leading spaces in the names!

COLS = ["fecha", "referencia", "codigo", "descripcion", "debito", "credito", "balance"]
df = (
    df.rename(dict(zip(df.columns, COLS)))
      .with_columns(pl.col(pl.String).str.strip_chars())
      .with_columns(
          pl.col("fecha").str.to_date("%d/%m/%Y"),
          pl.col("debito", "credito", "balance").cast(pl.Decimal(12, 2)),
      )
)
print(df)
print(df.group_by("codigo").agg(pl.len(), pl.col("debito").sum()))
```

**Exercises**
1. Parse the **Resumen** section the same way. Check that `df["debito"].sum()` equals the `Total` row. If it doesn't, the parser is wrong.
2. Clean the merchant names. Expected results:
   - `SUPER LAS PALMAS    \HEREDIA` becomes `SUPER LAS PALMAS`
   - `IVA -STREAMFLIX.COM\` becomes `STREAMFLIX.COM` (flag it as a tax line)
   - Hint: use `str.replace`, `str.split("\\").list.first()` and `str.replace_all(r"\s+", " ")`.
3. Some references repeat (look at the two `SUPER LAS PALMAS` rows on 20/03). Build a unique `row_hash` from account + all columns including `balance`.
   - Use `hashlib.sha256`, **not** `pl.Expr.hash()`. Polars' built-in hash isn't stable across versions.

## 3. The plan, layer by layer

| Layer | What | Tables |
|---|---|---|
| **Bronze** | Raw but parsed, append-only, deduplicated by `row_hash` | `bronze/bac_csv`, `bronze/bac_email`, `bronze/bac_pdf` |
| **Silver** | One common schema for every source (date, amount, currency, merchant_clean, account/card) | `silver/transactions_raw`, `silver/fx_rates` |
| **Gold** | Matched (reconciled) transactions with categories, plus monthly summaries | `gold/transactions`, `gold/monthly_by_category` |

To write Delta so that re-running doesn't create duplicates:

```python
from deltalake import DeltaTable

def upsert(df, path):
    if not DeltaTable.is_deltatable(path):
        df.write_delta(path)
    else:
        (df.write_delta(path, mode="merge", delta_merge_options={
            "predicate": "s.row_hash = t.row_hash", "source_alias": "s", "target_alias": "t"})
           .when_not_matched_insert_all().execute())
```

Ingest the same file twice and you should get the same row count. To see the table's past versions ("time travel"), use `pl.read_delta(path, version=0)` and `DeltaTable(path).history()`.

## 4. Order to build it

1. **CSV, then bronze**, with the checksum and the row hash (section 2 above).
2. **Silver**, with clean merchant names.
3. **Categories**: write `config/categories.yaml` and an overrides file.
   - Each rule maps a pattern to a category and a `kind` (`gasto`, `ingreso`, `ahorro` or `transferencia_interna`).
   - The first matching rule wins. Anything unmatched becomes `por_clasificar`, so you can add rules for it.
   - Avoid double counting: paying your own credit card, or moving money to `BAC Objetivos`, is **not** spending. The purchases on the card are the real spending.

   ```yaml
   rules:
     - {pattern: "SUPER|PALI|MAXIPALI", category: Alimentacion, kind: gasto}
     - {pattern: "^BAC OBJETIVOS", category: Ahorro, kind: ahorro}
     - {pattern: "^PAGO TARJETA", category: Transferencias, kind: transferencia_interna}
   ```

4. **Dashboard**: query gold with DuckDB (`duckdb.sql("select ... from df")`) and build a Marimo notebook (spending by month and category, savings rate). *At this point you already have something useful.*
5. **Emails**: install Proton Mail Bridge, which gives you IMAP on `127.0.0.1:1143`. Read the mail with `imap-tools`, keep the Bridge password in `keyring`, and only fetch emails newer than the last one you processed.
6. **PDFs**: use `pdfplumber` (`page.extract_text()` plus regex for each line). Write one parser per statement type (debit, each card).
7. **Reconcile**: an email alert arrives first, and the CSV or PDF row arrives days later.
   - Match them on same account + same amount + a posted date 0–10 days after the alert + a similar merchant (`rapidfuzz`).
   - Polars `join_asof(..., by=[...], strategy="forward", tolerance="10d")` is the right tool for this.
   - Keep the **earliest date** from the email and the **final amount** from the bank row.
8. **FX**: get the CRC to USD rate from the Hacienda CR API and store `amount_usd` next to the original amount.
9. **Schedule it** with Windows Task Scheduler (`Register-ScheduledTask`, daily, with "start when available" so it catches up if the PC was off).

## 5. When you want help

Paste an **anonymized** snippet (fake names, accounts and amounts) or use the fixture. Ask about one step at a time.
