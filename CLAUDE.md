# CLAUDE.md — AI Assistant Guide for `titanic`

## Project Overview

This is an **exploratory data analysis (EDA)** project on the classic Titanic dataset.
It is described as the "Hello World of Data Analytics" and focuses on calculating
survival probabilities conditioned on passenger attributes.

The entire project lives in a single Jupyter notebook: **`titanic.ipynb`**.

---

## Repository Structure

```
titanic/
├── CLAUDE.md            # This file
├── README.md            # Research questions and key findings
├── titanic.ipynb        # Main analysis notebook (all code lives here)
└── .gitignore           # Excludes titanic.csv, .DS_Store, checkpoints
```

> `titanic.csv` is **not tracked** in git (listed in `.gitignore`).
> It must be obtained separately and placed in the project root before running the notebook.

---

## Environment & Dependencies

| Tool | Version |
|------|---------|
| Python | 3.8.11 |
| Environment manager | Conda (`conda-env-mldl-py`) |
| pandas | used for data manipulation |
| numpy | used for numerical operations |
| seaborn | used for histogram plots |
| matplotlib | used for all other visualizations |

**There is no `requirements.txt`, `pyproject.toml`, or `setup.py`.**
The environment is managed externally via Conda.

To activate the environment:
```bash
conda activate mldl
```

To run the notebook:
```bash
jupyter notebook titanic.ipynb
# or
jupyter lab titanic.ipynb
```

---

## Notebook Structure (`titanic.ipynb`)

The notebook has 65 cells organized into the following logical sections:

### 1. Data Import (cells 0–5)
- Imports libraries: `pandas`, `numpy`, `seaborn`, `matplotlib`
- Loads `titanic.csv` into a DataFrame
- Displays shape, dtypes, and first rows

### 2. Feature Engineering (cells 6–13)
| New Feature | Description |
|-------------|-------------|
| `Deck` | Extracted from first character of `Cabin` (NaN → `'U'` for Unknown) |
| `IsAlone` | `True` if `SibSp == 0` AND `Parch == 0` |
| `Male` | Binary column: `1` if `Sex == 'male'` |
| `Female` | Binary column: `1` if `Sex == 'female'` |

Dropped columns after engineering: `Name`, `Ticket`, `PassengerId`

### 3. Simple Statistics & Visualizations (cells 14–33)
- Pie charts and bar charts for: Survived, Sex, IsAlone, Pclass, Embarked, Age
- Consistent color palette: `['#4D96FF', '#FF6B6B', '#6BCB77']`
- Embarkment codes mapped to full names: `S → Southampton`, `C → Cherbourg`, `Q → Queenstown`

### 4. Conditional Probability Analysis (cells 34–39)
Calculates `P(Survived=1 | variable)` for:
- Sex, IsAlone, Pclass, Embarked

### 5. Joint & Conditional Probability Tables (cells 40–64)
For each variable, computes:
1. **Joint frequencies** — `pd.crosstab(variable, Survived)`
2. **Joint probabilities** — normalized crosstab
3. **Conditional probabilities** — `P(Survived | variable)`

Age is additionally categorized into: `Young (<20)`, `Mid (20–60)`, `Old (60+)`

---

## Key Research Questions & Findings

Documented in `README.md`:

| Question | Finding |
|----------|---------|
| Do females survive more? | **Yes** — 74% female survival rate |
| Do passengers alone survive more? | **No** — 70% of alone passengers died |
| Does class affect survival? | **Yes** — 1st: 63%, 2nd: 47%, 3rd: 24% |
| Does embarkment affect survival? | **Yes** — Cherbourg: 55% (likely wealthier passengers) |
| Does age affect survival? | **Yes** — elderly passengers had lower rates |

---

## Code Conventions

- **In-place mutations** are used for DataFrame modifications (`df.drop(..., inplace=True)`)
- **Cell comments** explain intent before each operation — preserve this pattern when adding cells
- **Groupby + mean** is the standard pattern for computing survival rates:
  ```python
  df.groupby('Variable')['Survived'].mean()
  ```
- **`pd.crosstab`** is used for joint frequency tables
- **Figure sizing** is set explicitly per plot using `plt.figure(figsize=(w, h))`
- Analysis flows top-to-bottom; cells are stateful and must be run in order

---

## Git Workflow

- **Main branch:** `master` (local) / `main` (remote)
- **Feature branches:** prefixed with `claude/` (e.g., `claude/add-claude-documentation-ULPLc`)
- Commit messages are short and descriptive (e.g., `"Finished Plots and Chances of Survival"`)
- The data file (`titanic.csv`) must never be committed

---

## What Does Not Exist (by design)

- No unit tests — this is a notebook-based analysis, not a software library
- No CI/CD pipeline
- No Dockerfile or containerization
- No ML model training — only statistical/probability analysis
- No `requirements.txt` — environment is managed externally via Conda

---

## Notes for AI Assistants

1. **Do not add machine learning** unless explicitly requested — the project is intentionally statistical only.
2. **Preserve cell order** — notebook cells are executed sequentially and depend on prior state.
3. **Do not commit `titanic.csv`** — it is excluded from version control.
4. **Match the existing visualization style** — use the color palette `['#4D96FF', '#FF6B6B', '#6BCB77']` for new plots.
5. **New analyses should follow the pattern:** joint frequencies → joint probabilities → conditional probabilities.
6. **Feature engineering belongs in cells 6–13** — add new features there, not inline in analysis cells.
