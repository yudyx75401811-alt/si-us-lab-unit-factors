# SI ↔ US Clinical Laboratory Unit Conversion Factors (60 Analytes)

Open, machine-readable dataset (`factors.json` and `factors.csv`) of **60 clinical chemistry SI ↔ US conventional unit conversion factors** derived from published IUPAC atomic/molecular weights, IFCC master equations, WHO International Standards, and AMA Manual of Style tables.

> **Educational Math Reference Only**: This dataset contains pure mathematical conversion constants and never includes clinical reference intervals, normal/abnormal flagging, or diagnostic logic.

## High-Frequency Conversion Examples

| Analyte | SI Unit | US Unit | SI → US Formula | Worked Benchmark | Browser-Local Zero-PHI Tool |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Free T3 (FT3)** | pmol/L | pg/mL (= ng/L) | `× 0.651` | 10.0 pmol/L ≈ 6.51 pg/mL | [FT3 pmol/L to pg/mL](https://medscreenbridge.com/convert/free-t3-ft3/?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_thyroid) |
| **Free T4 (FT4)** | pmol/L | ng/dL | `× 0.07769` | 12.87 pmol/L ≈ 1.00 ng/dL | [FT4 unit conversion](https://medscreenbridge.com/convert/free-t4-ft4/?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_thyroid) |
| **Total T4 (TT4)** | nmol/L | µg/dL | `× 0.07769` | 100 nmol/L ≈ 7.77 µg/dL | [Thyroid Panel Converter](https://medscreenbridge.com/tools/thyroid-panel-converter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_thyroid) |
| **HbA1c (IFCC ↔ NGSP)** | mmol/mol | % & eAG mg/dL | `0.09148 × IFCC + 2.152` | 53.0 mmol/mol = 7.0% ≈ 154.2 mg/dL | [HbA1c eAG converter](https://medscreenbridge.com/tools/hba1c-converter/?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_hba1c) |
| **Urea ↔ US BUN** | mmol/L Urea | mg/dL BUN | `× 2.801` | 5.0 mmol/L ≈ 14.0 mg/dL BUN | [Renal Panel Converter](https://medscreenbridge.com/tools/renal-panel-converter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_renal) |
| **Urine ACR (uACR)** | mg/mmol | mg/g (= µg/mg) | `× 8.84` | 3.0 mg/mmol = 26.5 mg/g | [Urine ACR Converter](https://medscreenbridge.com/tools/urine-acr-unit-converter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_uacr) |
| **Hemoglobin / Haemoglobin** | g/L / mmol/L | g/dL | `÷ 10 (or ÷ 0.6206)` | 140 g/L = 14.0 g/dL = 8.69 mmol/L | [CBC & Hematology Converter](https://medscreenbridge.com/tools/cbc-hematology-converter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_cbc) |
| **Total Testosterone** | nmol/L | ng/dL | `× 28.84` | 15.0 nmol/L ≈ 432.6 ng/dL | [Hormone Panel Converter](https://medscreenbridge.com/tools/hormone-panel-converter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_hormone) |

## Free Browser-Local Utilities (Zero-PHI, 0 Trackers, 0 Uploads)

Maintained alongside [MedScreenBridge](https://medscreenbridge.com/?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_home) (100% static Astro utilities audited at build time for zero trackers and `connect-src none` CSP on interactive tool routes):

- [batch lab unit converter](https://medscreenbridge.com/tools/batch-lab-unit-converter/?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_csv) (CSV export, all 60 analytes) — paste a column of SI/US values and export CSV locally.
- [Overseas Lab Report Paste-to-Table Formatter](https://medscreenbridge.com/tools/lab-report-table-formatter?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_formatter) — parse bilingual checkup lines into a clean SI ↔ US table locally.
- [Full 60-Analyte Methodology & Source Table](https://medscreenbridge.com/methodology?utm_source=github_repo&utm_medium=referral&utm_campaign=batch3_meth) — molecular-weight derivations and IFCC/WHO citations.

## Files Included

- `factors.json` — structured JSON array of all 60 clinical chemistry analytes with exact bidirectional multipliers and affine offsets.
- `factors.csv` — flat spreadsheet-ready table for Excel, Google Sheets, R, and Python workflows.

## License

MIT License — free for educational, data-engineering, and documentation use.
