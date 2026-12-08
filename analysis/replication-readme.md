# Replication README

## TGA COVID-19 Vaccine Safety Monitoring Documentation Dataset

This file provides replication code for all summary statistics reported in the dataset paper. All operations are directly reproducible from the evidence matrix using standard analytical tools.

## Quick Start

Download the evidence matrix from [GitHub](https://github.com/paulrekaris/TGA-COVID19-Vaccine-Safety-Monitoring-Audit/blob/main/analysis/output-assessment-evidence-matrix.xlsx), then run:

```python
import pandas as pd

df = pd.read_excel('output-assessment-evidence-matrix.xlsx', 
                   sheet_name='Evidence Matrix', header=1)

print(df['Status'].value_counts())
```

Expected output:

```
◐ Partially Implemented    13
✗ Not Documented            3
✓ Fully Implemented         3
Name: count, dtype: int64
```

Full replication code for all three analytical operations is provided below in Python, R and Stata.

Tested with Python 3.13, pandas 3.0 and openpyxl 3.1 (pandas needs openpyxl to read .xlsx files), and R 4.3 with readxl 1.4. The Python and R code was tested on 30 November 2026 against the evidence matrix with the Output IDs stored as text. The Stata block has not been run by the author.

---

## Resources

- **Dataset paper**: [SSRN DOI: 10.2139/ssrn.6610438](https://doi.org/10.2139/ssrn.6610438)
- **Codebook**: [analysis/dataset-codebook.md](dataset-codebook.md)
- **Evidence matrix**: [analysis/output-assessment-evidence-matrix.xlsx](output-assessment-evidence-matrix.xlsx)

## File Structure

The evidence matrix contains six sheets:

- **README** — supporting reference information

- **Summary** — pre-computed headline statistics
- **Methodology** — audit methodology and evidence quality assessment
- **Rating Criteria** — classification criteria and evidence types required to close each finding
- **Evidence Matrix** — primary dataset (19 rows, one per assessed Plan output)
- **Output Assessment** — output-by-output severity ratings (1 = Minimal, 5 = Critical) and assessment details

All replication operations below use the **Evidence Matrix** sheet.

The status-by-objective and rating-by-objective operations group the 19 outputs into seven objective categories (the Plan's five objectives, with collaborations reported separately as national and international, plus governance). This grouping is derived from the `Output ID` prefix, as shown in each language below.

---

## Python

```python
import pandas as pd

# Load evidence matrix (headers on row 2)
df = pd.read_excel('output-assessment-evidence-matrix.xlsx', sheet_name='Evidence Matrix', header=1)
df = df[df['Status'].notna()]  # drops the blank row and footer; leaves the 19 outputs

# Documentation status distribution
df['Status'].value_counts()

# Derive seven objective categories from the Output ID prefix
def to_objective(oid):
    s = str(oid)
    if s.startswith('GOV'): return 'Governance'
    if s.startswith('1.'):  return 'Enhanced AEFI Reporting'
    if s.startswith('2.'):  return 'Signal Detection & Investigation'
    if s.startswith('3.'):  return 'Regulatory Actions'
    if s.startswith('4.'):  return 'Communications'
    if s == '5.1':          return 'National Collaborations'
    if s == '5.2':          return 'International Collaborations'

df['Objective'] = df['Output ID'].apply(to_objective)

# Status by objective cross-tabulation
pd.crosstab(df['Objective'], df['Status'])

# Severity rating by objective
df.groupby('Objective')['Rating (1-5)'].agg(['mean', 'min', 'max'])

# Mean severity rating across all 19 outputs
df['Rating (1-5)'].mean()  # → 3.26
```

---

## R

```r
library(readxl)

# Load evidence matrix (headers on row 2)
df <- read_excel("output-assessment-evidence-matrix.xlsx", sheet = "Evidence Matrix", skip = 1)
df <- df[!is.na(df$Status), ]  # drops the blank row and footer; leaves the 19 outputs

# Documentation status distribution
table(df$Status)

# Derive seven objective categories from the Output ID prefix
to_objective <- function(oid) {
  s <- as.character(oid)
  n <- suppressWarnings(as.numeric(s))
  if (!is.na(n)) s <- format(round(n, 1), nsmall = 1)  # some IDs are stored as numbers, e.g. 5.0999999999999996
  if (startsWith(s, "GOV")) return("Governance")
  if (startsWith(s, "1."))  return("Enhanced AEFI Reporting")
  if (startsWith(s, "2."))  return("Signal Detection & Investigation")
  if (startsWith(s, "3."))  return("Regulatory Actions")
  if (startsWith(s, "4."))  return("Communications")
  if (s == "5.1")           return("National Collaborations")
  if (s == "5.2")           return("International Collaborations")
}
df$Objective <- sapply(df$`Output ID`, to_objective)

# Status by objective cross-tabulation
table(df$Objective, df$Status)

# Severity rating by objective
aggregate(`Rating (1-5)` ~ Objective, data = df, FUN = function(x) c(mean = mean(x), min = min(x), max = max(x)))

# Mean severity rating across all 19 outputs
mean(df$`Rating (1-5)`)  # → 3.26
```

---

## Stata

The Stata block has not been run by the author. After running it, use `describe`, then check that `count` returns 19 and `tabulate Objective` shows seven categories.

```stata
* Load evidence matrix (headers on row 2)
import excel "output-assessment-evidence-matrix.xlsx", sheet("Evidence Matrix") cellrange(A2) firstrow clear

* Note: Stata strips special characters from column names on import
* "Output ID" imports as "OutputID" and "Rating (1-5)" as "Rating15" — run describe to confirm
describe

* Drop the blank row and footer; leaves the 19 outputs
drop if missing(Status)
assert _N == 19

* Documentation status distribution
tabulate Status

* Clean Output ID: some IDs are stored as numbers, e.g. 5.0999999999999996
gen str20 id = strtrim(OutputID)
replace id = string(round(real(id), 0.1), "%3.1f") if real(id) < .

* Derive seven objective categories from the Output ID prefix
gen str40 Objective = ""
replace Objective = "Governance"                       if strpos(id,"GOV")==1
replace Objective = "Enhanced AEFI Reporting"          if strpos(id,"1.")==1
replace Objective = "Signal Detection & Investigation" if strpos(id,"2.")==1
replace Objective = "Regulatory Actions"               if strpos(id,"3.")==1
replace Objective = "Communications"                   if strpos(id,"4.")==1
replace Objective = "National Collaborations"          if id=="5.1"
replace Objective = "International Collaborations"      if id=="5.2"

* Confirm every output has been assigned a category
assert Objective != ""

* Status by objective cross-tabulation
tabulate Objective Status

* Severity rating by objective
bysort Objective: summarize Rating15

* Mean severity rating across all 19 outputs
summarize Rating15
assert abs(r(mean) - 3.2631579) < 0.000001
```

---

## Notes

- Variable names and column headers are defined in the [codebook](dataset-codebook.md) Section 6
- Classification criteria are defined in the [codebook](dataset-codebook.md) Section 2–4
- The criteria for revising any classification are specified in the Rating Criteria sheet within the evidence matrix
- The Evidence Matrix sheet ends with a blank row and a "Last Updated" footer. The code drops them, leaving the 19 assessed outputs. Some Output IDs are stored as numbers in the spreadsheet, and the R and Stata code normalise them
- The seven objective categories are derived from the `Output ID` prefix (Section above); the raw `Assessment objective` column holds the full per-output objective text

For variable definitions, evidence tier classification, severity rating scale, and analytical objective categories, see the [codebook](dataset-codebook.md).

## Reference

Social Science Data Editors. (n.d.). *Template README for social science replication packages*. https://social-science-data-editors.github.io/template_README/

**Last updated:** 30 November 2026
