# which building should we fix next
The UK aims to achieve net zero by 2050 & to achieve this, carbon emissions from non-domestic buildings must be reduced.
A full Energy Performance Certificate (EPC) assessment requires time and money. Many buildings do not have a recent EPC, and councils and building owners have limited budgets. Community buildings in deprived areas may have high carbon emissions but limited money to improve their energy efficiency.

So, with the help of data from gov.uk:
[Dataset Link](https://get-energy-performance-data.communities.gov.uk/)

So, this this does the following things:  
1. Estimate: Predict carbon emissions using basic building information.
2. Prioritise: Rank buildings that are likely to have high carbon emissions.
3. Support decisions: Help councils and building owners decide which buildings to assess first.
4. Evaluate fairness: Check how well the model works for community buildings and buildings in deprived areas.


## How to run

The whole analysis is in one notebook, `ML_coding_full.ipynb`. I ran it with Python 3.13 on Windows.

**1. Download the data** (too large to include here)

| Put it in | Files | Source |
|---|---|---|
| `non-domestic-dataset/` | `certificates-2021.csv` to `certificates-2026.csv` | [EPC register](https://get-energy-performance-data.communities.gov.uk/), non-domestic bulk download (needs a free GOV.UK One Login) |
| `external-data/` | `imd2025_file1.xlsx` | [English Indices of Deprivation 2025](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025), File 1 |
| `external-data/` | `wimd2025_ranks.ods` | [Welsh Index of Multiple Deprivation 2025](https://www.gov.wales/welsh-index-multiple-deprivation-2025), "index and domain ranks by small area" |
| `external-data/` | `pcd_lsoa21_nov2025.zip` | [ONS Open Geography Portal](https://geoportal.statistics.gov.uk/), postcode to OA/LSOA/MSOA/LAD lookup, November 2025 (leave it zipped) |

Rename the downloads to match the names above. The `recommendations-*.csv` files are not used.

**2. Put the folders next to the notebook**

```
ML_coding_full.ipynb
non-domestic-dataset/
external-data/
outputs/               
```

If you get a `FileNotFoundError`, the notebook is probably running from a different folder to the data.

**3. Create an environment and open the notebook**

```
python -m venv .venv
.venv\Scripts\activate          # Mac/Linux: source .venv/bin/activate
pip install notebook
jupyter notebook ML_coding_full.ipynb
```

**4. Run all the cells in order.** The first cell installs the other packages. A full run takes roughly 30 minutes on a 16-thread machine, mostly cross-validation and grid search.

The charts and results appear in the notebook. The cleaned data is saved to `outputs/`.

The predictions are estimates for deciding which buildings to assess first. They don't replace an actual EPC.
