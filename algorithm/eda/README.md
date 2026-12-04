# EDA notebooks: Singapore GIS datasets

One folder per EDA listed in `EDA Summary.xlsx`. Each folder holds:

| Item | What it is |
|---|---|
| `<Name>_EDA.ipynb` | The EDA code, with the report text above the code it describes. Saved with outputs from a full run. |
| `<report>.docx` | The finished EDA report (Word) the notebook was built from. |
| `data/` | The dataset being analysed. |
| `reference/` | Datasets used for comparison (OSM extract, boundaries, other LTA layers, factsheets). |
| `outputs/` | Figures and tables written by the notebook. |

`_Shared_Reference/` holds the one large file shared by most notebooks, the OSM extract for
Malaysia, Singapore and Brunei (253 MB). Notebooks read it as `../_Shared_Reference/...`, so keep the
folders side by side.

## Run
1. `pip install -r requirements.txt`
2. Open a notebook from its own folder and run all cells top to bottom (about 5 s to 3 min each).
Cells run in the order the code depends on. In a few places this differs from the report's section
order, so some headings appear out of order.
