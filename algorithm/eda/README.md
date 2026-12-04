# EDA notebooks: Singapore GIS datasets

One folder per EDA listed in `EDA Summary.xlsx`. Each folder holds:

| Item | What it is |
|---|---|
| `<Name>_EDA.ipynb` | The EDA code, with the report text above the code it describes. Saved with outputs from a full run. |
| `<report>.docx` | The finished EDA report (Word) the notebook was built from. |
| `data/` | The dataset being analysed. |
| `reference/` | Datasets used for comparison (OSM extract, boundaries, other LTA layers, factsheets). |
| `outputs/` | Figures and tables written by the notebook. |

`_Shared_Reference/` holds the the OSM extract for
Malaysia, Singapore and Brunei (253 MB).

**Download the OSM extract before running the notebooks.** It is not in this repository because it is over
GitHub's 100 MB file limit. Download `malaysia-singapore-brunei-latest.osm.pbf` from
[Geofabrik](https://download.geofabrik.de/asia/malaysia-singapore-brunei/index.html), rename it to
`malaysia-singapore-brunei-261030.osm.pbf` and place it in `_Shared_Reference/`. The notebooks read it as
`../_Shared_Reference/malaysia-singapore-brunei-261030.osm.pbf`, so keep `_Shared_Reference/` next to the EDA folders.
The reports used the extract of 30 October 2026, which Geofabrik no longer offers, so OSM counts from a newer
extract may differ slightly from the reports.

Three other data files are also over the limit and left out. The notebooks that need them (Lane Marking,
Traffic Sign and Road Crossing) say at the top where to get them.

## Run
1. `pip install -r requirements.txt`
2. Open a notebook from its own folder and run all cells top to bottom (about 5 s to 3 min each).
Cells run in the order the code depends on. In a few places this differs from the report's section
order, so some headings appear out of order.
