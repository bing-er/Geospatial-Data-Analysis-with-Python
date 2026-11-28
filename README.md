# Geospatial Data Analysis with Python

A coursework notebook exploring spatial analysis and map visualization with Python.

[View the published notebook](https://bing-er.github.io/Geospatial-Data-Analysis-with-Python/) · [Open the source notebook](notebooks/Geospatial%20Data%20Analysis.ipynb)

## What the notebook covers

- Loading Barcelona district boundaries from GeoJSON with GeoPandas.
- Inspecting coordinate reference systems and reprojecting geometries.
- Exploring boundaries, centroids, and distances from the Sagrada Familia.
- Plotting district maps with Matplotlib and Contextily.
- Building Folium maps and comparing BCIT campus locations with geopy.

This is an exploratory teaching example. The notebook includes a Web Mercator area calculation; it should not be interpreted as an equal-area measurement workflow.

## Repository layout

- `notebooks/Geospatial Data Analysis.ipynb`: source notebook.
- `docs/index.html`: published HTML export.
- `.github/workflows/publish-html.yml`: notebook publishing workflow.

## Run locally

Create an isolated Python environment and install the packages imported by the notebook:

```bash
git clone https://github.com/bing-er/Geospatial-Data-Analysis-with-Python.git
cd Geospatial-Data-Analysis-with-Python
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyter geopandas matplotlib contextily folium geopy
jupyter notebook "notebooks/Geospatial Data Analysis.ipynb"
```

On Windows, activate the environment with `.venv\Scripts\activate`.

Run the cells in order. Network access is needed for the remote GeoJSON and map tiles. The notebook also writes a local `districts.geojson` file. These are package installation instructions, not a locked reproduction environment.

## Data and attribution

The notebook loads Barcelona district GeoJSON from [jcanalesluna/bcn-geodata](https://github.com/jcanalesluna/bcn-geodata). Consult that source for provenance and reuse terms. Map tiles are obtained through Contextily and Folium; retain the relevant provider attribution when sharing maps.
