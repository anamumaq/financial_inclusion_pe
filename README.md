# Financial Inclusion in Peru: Access vs. Digital Transition 🇵🇪

![Status](https://img.shields.io/badge/Status-In%20Progress%20(WIP)-yellow)
![Python](https://img.shields.io/badge/Python-3.14-3776AB)
![Data](https://img.shields.io/badge/Data-World%20Bank%20(Peru)-2E7D32)

> **TL;DR:** A multiclass classification and interpretability study separating **financial access** from **mobile money adoption** in Peru (`n = 1,000`). Beyond predicting inclusion status, the project identifies **"almost mobile" bank-only users** and analyzes the specific barriers holding them back.

<!-- Replace with a key chart or confusion matrix once Deliverable 1 is complete -->
<!-- ![Confusion Matrix](assets/confusion_matrix.png) -->

---

## Business & Research Context

- **Problem:** Treating financial inclusion as a binary outcome (*banked vs. unbanked*) mixes two distinct challenges: getting people into the financial system and moving existing bank users to digital channels.
- **Practical Use Case:** Distinguishing these two gaps helps fintechs, banks, and policymakers target the right intervention—expanding basic access for the unbanked versus addressing digital friction for bank-only customers.

| Class | Profile | Cases | Share |
| :---: | :--- | :---: | :---: |
| **0** | Unbanked (*Sin cuenta*) | 401 | 40% |
| **1** | Bank-only (*Solo banco*) | 187 | 19% |
| **2** | Mobile money users *(94 mobile-only + 318 both)* | 412 | 41% |
| **Total** | | **1,000** | **100%** |

### Research Questions & Hypotheses
- **Access Gap (Class 0 vs. Classes 1 & 2):** What distinguishes adults with no account from those who have one?
- **Digital Transition Gap (Class 1 vs. Class 2):** What distinguishes bank-only adults from mobile money users?

| ID | Hypothesis | Boundary |
| :---: | :--- | :--- |
| **H1** | Access is driven primarily by **socioeconomic factors** (education, income, employment, rural/urban area). | Class 0 vs. {1, 2} |
| **H2** | Transition is driven more by **digital factors** (phone type, internet use, digital skills) than socioeconomic ones. | Class 1 vs. Class 2 |
| **H3** | At equal socioeconomic levels, bank-only adults show lower digital usage and skills than mobile money users. | Class 1 vs. Class 2 |
| **H4** | Adding digital features boosts performance mainly on the **1 vs. 2** boundary, with minimal gain on **0 vs. rest** *(ablation)*. | Ablation study |

---

## Methodology & Technical Rigor

- **Data Source:** World Bank survey microdata for Peru (`n = 1,000` adults), accompanied by the survey questionnaire PDF.
- **Core Predictors (`X` — 17 features across 3 blocks):**
  - **Socioeconomic (6):** `age`, `female`, `educ`, `inc_q`, `emp_in`, `urbanicity`.
  - **Digital access & skills (8):** `con1`, `con9`, `con12`, `con14`, `con18`, `internet_use`, `con26`, plus a `0–8` composite index from `con30a-h`.
  - **Financial resilience (3):** `fin24b`, `fin24c`, `fin45`.
  
  <details>
    <summary><b>View full feature dictionary & preprocessing rules</b></summary>
  
    | Variable | Description | Preprocessing / Treatment |
    | :--- | :--- | :--- |
    | `age` | Age | Numeric |
    | `female` | Gender | Recoded to `0/1` (raw: `1 = female`, `2 = male`) |
    | `educ` | Education level | Ordinal (`1` missing value to impute) |
    | `inc_q` | Income quintile | Ordinal (`1–5`) |
    | `emp_in` | Labor force participation | Binary |
    | `urbanicity` | Rural or urban area | Binary (`1 = rural`, `2 = urban`) |
    | `con1` | Owns a mobile phone | Binary |
    | `internet_use` | Uses the internet | Binary |
    | `con9` | Phone type | Categorical, adding `"no phone"` for the `129` without mobile |
    | `con12` | Mobile phone usage frequency | Ordinal, adding `"no phone"` |
    | `con14` | Can read a text message | Binary (`871` valid) |
    | `con18` | Uses a PIN/passcode on mobile | Binary (`871` valid) |
    | `con26` | Internet usage frequency | Ordinal (`767` valid), adding `"does not use internet"` |
    | `con30a-h` | Online activities | Summarized into a `0–8` composite index (`806` valid) |
    | `fin24b` | Household emergency resilience | Ordinal |
    | `fin24c` | Experienced a natural disaster | Binary |
    | `fin45` | Main financial worry | Categorical |
  
    </details>
 - **Target Variable (`Y`) Construction:**
    - `Y` is derived directly from `account_fin` (financial institution account) and `account_mob` (mobile money account):
      - **`0` (Unbanked):** `account_fin == 0` & `account_mob == 0`
      - **`1` (Bank-only):** `account_fin == 1` & `account_mob == 0`
      - **`2` (Mobile money users):** `account_mob == 1` *(regardless of `account_fin` — combines 94 mobile-only + 318 both)*
    - **Sanity check:** The raw `account` indicator is **not** used to build the target or as a feature; it is used solely to validate that `account == 1` matches `Y > 0`.
 
---

## Key Findings & Actionable Insights

> *Section in progress — metrics and plots will be added upon completion of Deliverables 1 & 2.*

- **Deliverable 1 (Modeling & Ablation):** Baseline classification, feature ablation (H4), `Macro-F1` evaluation, and boundary error analysis via confusion matrix.
- **Deliverable 2 (Barriers & "Almost Mobile" Segment):** Identify **Class 1** individuals predicted with high probability of belonging to **Class 2** (*almost mobile* candidates) and inspect their declared barriers (`con*`, `fin11a-f`) to answer *what is missing for them to adopt mobile money*.

---

## Repository Structure

```text
financial_inclusion_pe/
├── data/               # Survey CSV dataset
├── notebooks/          # EDA & modeling notebook (.ipynb)
├── docs/               # Survey questionnaire (PDF)
└── README.md
```
---
## Tech Stack
`Python` · `pandas` · `numpy` · `scikit-learn` · `matplotlPython` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` / `seabornib` / `seaborn`
---

## Author
Ana Muñoz Maquera (@anamumaq) · Portfolio

Quantitative Data Scientist · MSc Student in Economics, Finance & Computing

