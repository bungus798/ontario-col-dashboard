# Ontario COL Dashboard

**Live demo:** https://bungus798.github.io/ontario-col-dashboard/

Where is social assistance pressure highest in Ontario? An interactive page
comparing Ontario Works (OW) and ODSP caseload rates with rent, income and
unemployment in 15 Ontario CMAs, 2003 to 2025.

## How it is built

- **Python (pandas + Plotly)** cleans and joins the data and prepares every chart.
- **`docs/`** is the finished static website (HTML, CSS, JavaScript). The
  JavaScript in `docs/js/` links the views (hover, click, brush, play), since a
  static site has no Python running.

```
data_pipeline.py     raw files -> data/clean/ (cma_quarter.csv, cma_boundaries.geojson)
style.py             shared colours, fonts, labels, map label positions
views/*.py           per-view preparation (geomap, scatter, timelines, strip, tooltip)
app.py               entry point: writes docs/data/app_data.js and docs/data/map_outline.js
docs/index.html      the page; docs/js/<view>.js draws each view, main.js links them
```

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py              # rebuilds docs/data/ from data/clean/
open docs/index.html       # or double-click it
```

Only rerun the data pipeline if the raw data changes. It needs the StatCan
tables, which are too large to commit:

```bash
for t in 17100148 34100133 11100009 14100461; do
  mkdir -p data/external/$t
  curl -L -o data/external/$t/$t.zip "https://www150.statcan.gc.ca/n1/tbl/csv/${t}-eng.zip"
  unzip -o data/external/$t/$t.zip -d data/external/$t && rm data/external/$t/$t.zip
done
# CMA outlines for the map: download lcma000b21a_e.zip (2021 Census, CMAs, cartographic
# boundary file, shapefile) from Statistics Canada's boundary files page in a browser
# and save it as data/external/boundaries/lcma000b21a_e.zip
python data_pipeline.py && python app.py
```

## Publish on GitHub Pages

The site is served from the `docs/` folder on `main` (Settings → Pages → Deploy from a branch → `main` / `/docs`).

## Code style

The JavaScript uses Prettier with a line width of 120 (`.prettierrc.json`).

## Data sources

- OW and ODSP case counts by CMA: [mjmoon/sta313-project-datasets](https://github.com/mjmoon/sta313-project-datasets) (ONT-SA)
- Statistics Canada 17-10-0148-01 (population), 34-10-0133-01 (CMHC average rent, 2 bedroom),
  11-10-0009-01 (median total income, all families), 14-10-0461-01 (unemployment rate)
- Map outlines: Statistics Canada 2021 Census cartographic boundary file for CMAs (lcma000b21a_e), simplified
- Background map: Plotly's North America outline file (`data/clean/north-america_50m.json`)
- Ottawa–Gatineau uses the Ontario part only. Annual values are repeated across the four quarters.

## Contributors

Built as a team of six: Gary Wang, Zi Dong (Andy) Ren, Tianyu (Steven) Luo, Zeke Weng, Raymond Zhang and Angus ([@bungus798](https://github.com/bungus798)). Original team repository: [stevenluo624/STA313_Final_Project](https://github.com/stevenluo624/STA313_Final_Project).
