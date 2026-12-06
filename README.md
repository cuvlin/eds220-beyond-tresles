# Beyond Trestles: Urban Heat at the LA 2028 Olympic Venues

## About

This repository holds Part 2 of my final project for **EDS 220: Working with Environmental Datasets** at the UCSB Bren School (Master of Environmental Data Science).

Olympic surfers at Lower Trestles get mild water and 80-degree weather. Most other LA28 athletes and fans will compete and watch in the middle of a Los Angeles summer, where the urban heat island effect pushes temperatures much higher. This project asks:

> **How does the surface temperature at the LA 2028 Olympic facilities compare to that of the LA urban area?**

The analysis:

- maps the Census Los Angeles–Long Beach–Anaheim urban area and the 19 LA28 facilities inside it
- searches Microsoft Planetary Computer for summer 2026 Landsat scenes with less than 10% cloud cover, and keeps only scenes whose footprint contains all 19 facilities
- converts the Landsat 8 thermal band (`lwir11`) to degrees Celsius using the scale and offset in its metadata, then clips it to the urban area
- compares the mean surface temperature within 500 m of each facility to the urban-area average, and maps the difference

Santa Anita Park came out hottest, about 3.9 °C above the urban average. Long Beach Arena came out coolest, about 13.5 °C below it. The venues closest to downtown LA were consistently warmer than average.

## Repository structure

```
eds220-beyond-tresles
├── README.md
├── beyond_trestles.ipynb   # Full analysis and write-up (Python)
├── .gitignore
└── data                    # Not tracked by git (see Data access)
    ├── la28-facilities.csv
    └── tl_2026_us_uac20/
        └── tl_2026_us_uac20.shp (plus .dbf, .prj, .shx, ...)
```

## Data access

The `data/` folder is listed in `.gitignore`, so the vector data is **not included in this repository**. The notebook reads it from `data/` at the project root:

| Data | Source | Files used |
|---|---|---|
| Landsat Collection 2 Level-2 surface temperature (Landsat 8, band `lwir11`), June to September 2026, under 10% cloud cover | [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) | Accessed in the notebook through the STAC API with `pystac_client`, so there's nothing to download. The scene used is `LC08_L2SP_041036_20260821_02_T1`. |
| 2020 Census Urban Areas (2026 TIGER/Line shapefile) | [U.S. Census Bureau](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html) | `data/tl_2026_us_uac20/tl_2026_us_uac20.shp` (filtered to `Los Angeles--Long Beach--Anaheim, CA`) |
| LA28 facility names and approximate coordinates (19 permanent venues inside the LA urban area) | Provided by the course, compiled from the [LA28 venue list](https://la28.org/en/games-plan/venues.html) and [Wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics) | `data/la28-facilities.csv` (columns include `facility`, `lat`, `lon`) |

The facilities list leaves out temporary venues, water venues, and venues outside Los Angeles (such as Trestles).

## How to reproduce

1. Clone the repository:
   ```bash
   git clone https://github.com/cuvlin/eds220-beyond-tresles.git
   ```
2. Put the urban-area shapefile and `la28-facilities.csv` in `data/` as shown above.
3. Install the Python packages used (for example in the course `eds220-env` conda environment):
   ```bash
   conda install -c conda-forge geopandas rioxarray xarray pystac-client planetary-computer contextily matplotlib pandas numpy shapely
   ```
4. Open `beyond_trestles.ipynb` and run all cells from the project root.

Planetary Computer search results can change, and signed asset links expire. If a scene fails to open, re-run the search cell to get fresh links. Check that `items[10]` still points to `LC08_L2SP_041036_20260821_02_T1` before running the analysis.

## Author

[Calvin Fu](https://github.com/cuvlin), Master of Environmental Data Science, UC Santa Barbara

## References

LA28. (n.d.). *Venues*. Retrieved November 24, 2026, from https://la28.org/en/games-plan/venues.html

U.S. Census Bureau. (2026). *TIGER/Line shapefiles: 2020 Census urban areas* [Data set]. Retrieved November 24, 2026, from https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html

U.S. Geological Survey. (2026). *Landsat Collection 2 Level-2* [Data set]. Microsoft Planetary Computer. https://doi.org/10.5066/P9OGBGM6

Venues of the 2028 Summer Olympics and Paralympics. (2026). In *Wikipedia*. Retrieved November 24, 2026, from https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics

## Acknowledgements

This project was completed for EDS 220 in the Master of Environmental Data Science program at the UC Santa Barbara Bren School of Environmental Science & Management.
