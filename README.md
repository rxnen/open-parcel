# Open Parcel

Open Parcel helps communities find land for tiny house villages and other affordable housing. It combines 13 public data sources, screens out parcels that wouldn't work, and ranks the rest on a map.

**[Try the live demo](https://tvs-village-catalyst-demo.web.app/)**

![Open Parcel map showing 602 viable parcels, with filters on the left and a ranked list on the right](docs/open-parcel.png)

## The problem

Many communities have the motivation to build tiny house villages for their homeless neighbors. Finding vacant land is the slow part. Parcel, zoning, hazard, and terrain data come from different agencies in different formats, so people end up checking sites by hand, one at a time.

## Results so far

With the default filters, Open Parcel narrows **202,842 parcels to 602** across Oakland, Berkeley, San Leandro, and Hayward.

It's a prototype, built for [Tiny Village Spirit](https://tinyvillagespirit.org) with input from Bay Area affordable housing developers. We based the filters on how those partners had found land for villages that succeeded. Then we tested the prototype both ways: it had to reject parcels that obviously wouldn't work, and still find vacant land that had already been identified.

## What it checks

| Question | Default |
| --- | --- |
| Is it the right size? | 1 to 15 acres |
| Is the shape usable? | At most 6:1 length to width, and at least 20 m wide at its widest point |
| Is it likely vacant or underused? | Vacant, government, and institutional use codes |
| Do zoning regulations allow a tiny house village? | Must be allowed by right, or with a permit |
| Are there existing buildings? | Microsoft building footprints eliminate parcels with significant existing structures |
| Is it near a contaminated site? | Distance limits based on cleanup status |
| Does it overlap a freeway, school, park, or the bay? | Excluded above a set percentage for each |
| Is it too steep? | Average grade of 25% or more is hidden |

Every filter can be changed or turned off.

### Ranking

Parcels that pass get a score based on:

- **Zoning:** whether shelter is allowed by right, needs a permit, or would need a rezone
- **Vacancy:** use code, building coverage, and the value of buildings compared to the land
- **Ownership:** signs of a tax-exempt or absentee owner

The full rules are in [docs/parcel-scoring.md](docs/parcel-scoring.md).

## Data sources

| Data | Source |
| --- | --- |
| Parcels, use codes, and General Plan land use | Alameda County |
| Zoning | Oakland, Berkeley, San Leandro, and Hayward |
| Building footprints | Microsoft |
| Contaminated and cleanup sites | EnviroStor (California DTSC) |
| State highways | Caltrans |
| School campuses | California School Campus Database |
| Parks and protected land | California Protected Areas Database |
| Slope | USGS 3DEP |
| Open water | US Census TIGER/Line |

## How it works

1. **Python pipeline** (`alameda/`): GeoPandas and Shapely clean the data, join it to each parcel, and measure size, shape, slope, and overlaps.
2. **Export:** The results are saved as one parcel file, so the app doesn't need a backend.
3. **Map** (`frontend/`): A React and Leaflet app filters and ranks parcels in the browser.

## Run it locally

You need Node.js and [Git LFS](https://git-lfs.com). The JSON and GeoJSON files, including `package.json`, are stored in LFS, so the app won't install without it.

```bash
git lfs install
git clone https://github.com/rxnen/village-catalyst.git
cd village-catalyst/frontend
npm install
npm run dev
```

The processed data is included, so you don't need to run the pipeline to use the map. The parcel file is about 190 MB, so the first clone takes a while.

<details>
<summary><strong>Rebuild the data</strong></summary>

The raw files aren't in the repo. You'll need to add these first:

- `alameda/raw/Parcels.csv`, `Land_Use.csv`, and `UseCodes.csv`
- `alameda/raw/zoning/`: each city's zoning GeoJSON and `Zoning.xlsx`
- `alameda/raw/Areawater/`: TIGER/Line area water for Alameda County
- `buildings/California.geojson`: Microsoft building footprints

The scripts download the other sources. From the repo root:

```bash
pip install -r requirements.txt openpyxl
cd alameda
python filter_parcels.py
python build_parcel_landuse_crosswalk.py
python filter_building_footprints.py
python join_buildings_to_parcels.py
python export_zoning_tiers.py
python join_parcels_to_zoning.py
python export_geojson.py
```

</details>

## Limitations

- It only covers four cities in Alameda County.
- Public records can be outdated or wrong, and zoning tiers are our reading of each city's code.
- A high score means a parcel is worth investigating. It doesn't mean the land is available, buildable, or approved for housing.

Built by [Ronen Jain](https://ronenjain.com).