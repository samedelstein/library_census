# library_census

Maps Onondaga County Public Library branches against census tracts so service gaps are visible: population, poverty, vehicle access, and distance to the nearest branch. A second view overlays Centro bus routes, and a third shows survey responses.

## Run it

```bash
pip install -r requirements.txt
streamlit run all.py
```

## Data

- `merged_df_year.csv`: census tract metrics merged across years (ACS).
- `onondaga_county_public_libraries.csv`: OCPL branch locations.
- `tl_2023_36_tract/`: 2023 TIGER/Line census tract shapefile for New York.
- `CentroRoutes/`: Centro bus route geometry.
- `onondaga_tract_acs2023_allvars.csv`, `ACSDT5Y2022.B17001-*.csv`: source ACS extracts kept for reproducibility.

Data files live at the repo root for now; moving them under `data/` is a planned cleanup that needs the paths in `app/views/` updated in the same change.

## Layout

- `all.py`: Streamlit entry point and navigation.
- `app/views/library_census.py`: branch and census tract map.
- `app/views/bus_routes.py`: libraries and bus routes.
- `app/views/survey.py`: survey responses.

Related: [datacuse-mcp-server](https://github.com/samedelstein/datacuse-mcp-server) exposes OCPL branches, events, and catalog search to MCP clients. [DataCuse](https://github.com/samedelstein/DataCuse) publishes Syracuse data stories.
