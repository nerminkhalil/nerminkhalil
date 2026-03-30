# CLAUDE.md — AI Assistant Guide for nerminkhalil/nerminkhalil

This file provides context for AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

This is a **personal data analysis project** by Nermin Khalil, focused on processing and analyzing **Statistics Canada 2021 Census microdata**. The work is implemented as a collection of **Jupyter notebooks** designed to run on **Google Colab**.

**Core purpose**: Decode raw census data (numeric codes → human-readable labels) and perform statistical/demographic analysis on the decoded datasets.

---

## Repository Structure

```
nerminkhalil/
├── README.md                        # GitHub profile bio (not project docs)
├── CLAUDE.md                        # This file
│
├── Decoding.ipynb                   # Batch decoder for all census data files
├── Demography.ipynb                 # Single-file decoder (labour/Aboriginal data)
├── Geo_Code.ipynb                   # Geographic data decoder (ISO-8859-1 aware)
├── Income_Code.ipynb                # Income data decoder (special character support)
├── One_Group_Code.ipynb             # Dwelling/housing data decoder
│
├── Demography_Validation.ipynb      # Validation analysis: gender, marital, age group
└── Income_Data_Skewness.ipynb       # Statistical analysis: skewness, outliers, plots
```

No build artifacts, no package files, no CI/CD, no test directories — all work lives in notebooks.

---

## Data Architecture

### Input Files

Raw census data files follow this naming convention:
- **Data files**: `data_donnees_2021_<N>_<topic>.csv` (e.g., `data_donnees_2021_1_dem.csv`)
- **Dictionary/decoder files**: `<N>_<topic>_output.csv` (e.g., `1_demography_output.csv`)

Known data topics by number:
| Number | Topic | Suffix |
|--------|-------|--------|
| 1 | Demography | `_dem` |
| 2 | Mobility | `_mob` |
| 3 | Industry | `_ind` |
| 4 | Ethnicity | `_eth` |
| 5 | Relationships | `_5rel` |
| 6 | Language | `_lang` |
| 7 | Immigration/Citizenship | `_imgcit` |
| 8 | Education | `_edu` |
| 9 | Aboriginal/Labour | `_ab` |
| 10 | Commute | `_com` |
| 11 | Income | `_inc_1` |
| 12 | Family | `_fam` |
| 13 | Housing | `_hou` |
| 14 | Shelter | `_shl` |
| 15 | Geography | `_geo` |

### Dictionary File Schema

All `*_output.csv` decoder/dictionary files share this structure:
```
Mnemonic  | Code  | Value        | Title
----------|-------|--------------|---------------------------
GENDER    | 1     | Man          | Gender of person (binary)
GENDER    | 2     | Woman        | Gender of person (binary)
```

- **Mnemonic**: Column name in the raw data file
- **Code**: Numeric code stored in raw data
- **Value**: Human-readable label the code maps to
- **Title**: Full descriptive column name for the decoded output

### Decoding Pattern

All decoder notebooks follow the same logic:
1. Load raw data CSV and dictionary CSV
2. Group dictionary by `Mnemonic`
3. For each mnemonic that matches a column in the data: `df[col].map(code_to_value_dict)`
4. Rename the column from mnemonic to human-readable `Title`
5. Save decoded output as CSV

### Output Files

Decoded files are saved as:
- Single-file decoders: `decoded_<original_filename>.csv`
- Batch decoder (`Decoding.ipynb`): `decoded_output/decoded_data_donnees_2021_*.csv` under `/content/`

---

## Notebooks in Detail

### Decoding.ipynb — Batch Decoder
- Processes **all** `data_donnees_2021_*.csv` files in `/content/` in one pass
- Loads **all** `*_output.csv` dictionary files automatically via `glob`
- Saves decoded outputs to `/content/decoded_output/`
- Use this when re-running the full pipeline

### Demography.ipynb — Single-File Decoder
- Hardcoded paths for `data_donnees_2021_9_ab.csv` + `9_labour_output.csv`
- Simpler, useful as a template for decoding one file manually

### Geo_Code.ipynb — Geographic Decoder
- Reads dictionary with `encoding='ISO-8859-1'` to handle French/accented characters
- Explicitly casts codes to `int` and handles `NaN` values in the code map
- Saves output with `encoding="utf-8"`

### Income_Code.ipynb — Income Decoder
- Similar to Geo_Code with special character handling

### One_Group_Code.ipynb — Housing/Dwelling Decoder
- Decodes dwelling type and related housing variables

### Demography_Validation.ipynb — Validation Analysis
- Loads `decoded_data_donnees_2021_1_dem.csv`
- Checks: `isnull().sum()`, `value_counts(normalize=True)`, `pd.crosstab()`
- Key fields analyzed: `Gender of person (binary)`, `Marital status (de facto)`, `Age Group`
- Notable finding: 1 missing value each for Gender and Marital Status

### Income_Data_Skewness.ipynb — Statistical Analysis
- Loads `decoded_data_donnees_2021_11_inc_1.csv`
- Analyzes `Income: Total income` column
- Techniques: `scipy.stats.skew()`, histogram (`seaborn.histplot`), boxplot, IQR outlier detection
- Clips x-axis at 99th percentile for visualization clarity

---

## Development Environment

### Runtime: Google Colab

All notebooks are designed for Colab:
- Each notebook has an "Open in Colab" badge linking to `https://colab.research.google.com/github/nerminkhalil/nerminkhalil/blob/main/<notebook>.ipynb`
- File paths reference `/content/` (Colab's working directory)
- Data files must be uploaded to Colab session before running

### Python Dependencies

No `requirements.txt` exists. Dependencies used across notebooks:

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, manipulation, groupby, crosstab |
| `glob` | File pattern matching for batch processing |
| `os` | Path construction, directory creation |
| `matplotlib.pyplot` | Plotting histograms and boxplots |
| `seaborn` | Enhanced statistical plots |
| `scipy.stats.skew` | Skewness calculation |

All are available by default in Google Colab.

---

## Key Conventions

### File Path Conventions
- Colab notebooks use `/content/` as the root data directory
- Dictionary files are in the same directory as data files
- Decoded outputs are either in the same dir or a `decoded_output/` subdirectory

### Encoding
- Default: `utf-8`
- Geographic dictionary: `ISO-8859-1` (required for French accented characters in place names)
- Always specify `encoding='utf-8'` when saving decoded files

### Column Renaming
- Raw columns use short mnemonics (e.g., `GENDER`, `MARSTH`)
- After decoding, columns are renamed to full `Title` values from the dictionary
- This is done in-place using `decoded_df.rename(columns=renamed_columns, inplace=True)`

### Data Cleaning Patterns
- Income column: `pd.to_numeric(df[col], errors='coerce')` followed by `.dropna()`
- Outlier detection: IQR method (`Q1 - 1.5*IQR`, `Q3 + 1.5*IQR`)
- Visualization: cap x-axis at `quantile(0.99)` for skewed distributions

### No Formal Testing
- There is no pytest or unittest infrastructure
- Validation is done interactively in `Demography_Validation.ipynb`
- Add validation cells to notebooks rather than creating separate test files

---

## Working with This Codebase

### When modifying a decoder notebook
1. Follow the existing 5-step pattern: Load → Get mnemonics → Copy → Map → Save
2. Preserve the ISO-8859-1 encoding when the dictionary contains French characters
3. Always cast Code column to consistent types before building the mapping dict
4. Test by checking that column count in output equals column count in input

### When adding a new analysis notebook
1. Load the relevant `decoded_data_donnees_2021_*.csv` file (not the raw data)
2. Use `pd.to_numeric(..., errors='coerce')` for numeric columns before analysis
3. Follow the existing import style: grouped imports, then path setup, then logic
4. Include the Colab badge markdown cell as the first cell

### When updating existing analysis
- Demography analysis source: `decoded_data_donnees_2021_1_dem.csv`
- Income analysis source: `decoded_data_donnees_2021_11_inc_1.csv`
- Do not hardcode absolute paths outside of `/content/`

### Git Workflow
- All notebooks were committed via Google Colab's built-in GitHub integration
- Commit messages are auto-generated as "Created using Colab"
- When committing manually, write descriptive messages (e.g., "Add skewness analysis for income data")
- Current development branch: `claude/add-claude-documentation-ZFlND`
- Main branch: `main`

---

## Data Notes

- Dataset: Statistics Canada 2021 Census of Population, Public Use Microdata File (PUMF)
- ~526,000 records in the demography file based on analysis outputs
- Income data is right-skewed (typical for income distributions)
- Geographic data includes French place names requiring special encoding handling
- One anomalous age category `"12 to 14 ye"` (truncated label) exists in demography data — a data quality issue, not a code bug
