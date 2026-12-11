# Eaton and Palisades Fires: Burn Scar and Land Cover Analysis

![Palisades fire (Photo by Rolling Stone)](fire.jpeg)
*Palisades fire (Photo by Rolling Stone)*

## Repository purpose

Contains the data and code **fire-scars-land-cover.ipynb** for mapping fire scars with false color imagery and pre-fire land cover classifications for the 2025 Eaton and Palisades Fires in LA County.

A blog post on the analysis can be found at this [link](https://emaliap.github.io/posts/2026-12-02-eaton-palisades-fires-blog/).

## Repository Structure

```{}
.
├── README.md
├── data
│   ├── Eaton_Perimeter_20250121
│   ├── Palisades_Perimieter_20250121
│   ├── landsat8-2025-02-23-palisades-eaton.nc
│   ├── io-lulc-9-class-labels.csv
│   └── ca_state_boundary
└── fire-scars-land-cover.ipynb
```

## Data

**.gitignore** removes **data/** from this repository. To download the data, click on the links in the reference section.

**Fire perimeters:** `Eaton_Perimeter_20250121` and `Palisades_Perimieter_20250121`

The Eaton and Palisades fire boundaries datasets were collected by CAL FIRE[^1] in January 2025. 

**Fire scars:** `landsat8-2025-02-23-palisades-eaton.nc`

The fire scars data includes values of surface reflectance bands. These data were collected by the Landsat 8 satellite[^2].

**California state boundary:** `ca_state_boundary`

The shapefile with the California state boundary was sourced from the US Census Bureau’s 2016 TIGER/Line shapefiles[^4].

**Land cover:** 

Annual land use land cover (9-class) V2 maps were produced by Impact Observatory, Microsoft and Esri from Sentinel-2 imagery[^3]. They are categorical rasters with a 10 m x 10 m pixel resolution and one map per year from 2017 to 2023. The data is accessed through the Microsoft Planetary Computer (MPC) STAC catalog.

**Land cover class labels:** `io-lulc-9-class-labels.csv`

A CSV with the code, name, and color of each land cover class.

## Author

Emalia Partlow

## References

[^1]: CAL FIRE (2025). Palisades and Eaton Dissolved Fire Perimeters. ArcGIS Hub. [https://hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about](https://hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about)

[^2]: Planetary Computer. (1982 – Present). Landsat Collection 2 (Level-2). Microsoft. [10.5066/P9OGBGM6](10.5066/P9OGBGM6)

[^3]: Impact Observatory, Microsoft, and Esri (2023). 10m Annual Land Use Land Cover (9-class) V2. Microsoft Planetary Computer. [https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02)

[^4]: U.S. Census Bureau (2016). TIGER/Line Shapefiles: States (2016). U.S. Census Bureau. [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2016.html](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2016.html)