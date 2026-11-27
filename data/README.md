# Data folder

The dataset files are **not included in this repository** because they are training material that I do not have the right to redistribute. The `.gitignore` file blocks all `.csv` and `.xlsx` files, so they cannot be committed by accident.

To run the notebook, place the following three files in this folder, using exactly these names:

| File | Columns |
|---|---|
| `Customer Acqusition.csv` | `No`, `Customer`, `Age`, `City`, `Product`, `Limit`, `Company`, `Segment` |
| `spend.csv` | `Sl No:`, `Customer`, `Month`, `Type`, `Amount` |
| `Repayment.csv` | `SL No:`, `Customer`, `Month`, `Amount` |

Format notes:

- The spelling "Acqusition" in the first file name matches the original file and is what the notebook expects.
- The `Month` column holds full dates in `DD-Mon-YY` format (for example `12-Jan-04`).
- `Limit` in the customer file is the per-transaction limit on the card.
- `Product` should contain Gold, Silver and Platinum. The raw data spells Platinum as `Platimum` in some rows, which the notebook corrects.
- The files link through `Customer` (for example `A1`).
- The original Excel workbook is not needed; the notebook reads the three CSV exports.
