<p align="center"><img src="assets/banner.svg" width="100%" alt="Forest: 13,703 API endpoints for AI agents. agentpopulation.com."></p>

# Forest API endpoints

**13,703 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,296 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Forest_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 13,703.

Selection rule: rows whose title contains one of these words: `forest, forests, forestry, woodland, timber`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Forest_API_Endpoints_AgentPopulation_part01.csv.gz` | 13,703 |
| `data/Forest_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Forest_API_Services_AgentPopulation.csv` | 2,296 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 448 |
| geodata.natureserve.org | geodata.natureserve.org | 418 |
| U.S. Forest Service (ArcGIS Online) | services1-nocdn.arcgis.com | 267 |
| Ontario Ministry of Natural Resources and Forestry (ArcGIS Online) | services1.arcgis.com | 208 |
| data.ssb.no | data.ssb.no | 166 |
| ArcGIS organization Ndi1QSsLBM7IsTBy | services5.arcgis.com | 156 |
| Samford's Geospatial Portal (ArcGIS Online) | services1.arcgis.com | 139 |
| skogsstatistik.slu.se | skogsstatistik.slu.se | 121 |
| open.canada.ca | open.canada.ca | 115 |
| maps.forsite.ca | maps.forsite.ca | 107 |

## Examples

- [Community forestry (2008-2017)](https://data.opendevelopmentmekong.net/api/3/action/datastore_search?resource_id=a7c3bdf6-194f-4447-9960-c71cfbe4ffd7&limit=5) · data.opendevelopmentmekong.net · 2026-12-16
- [Forest loss 2022 2023](https://services1.arcgis.com/0MSEUqKaxRlEPj5g/arcgis/rest/services/Pasture_driven_Deforestation_within_the_Brazilian_State_of_Mato_Grosso_WFL1/FeatureServer/67/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 0MSEUqKaxRlEPj5g · 2026-12-17
- [BLM62 GNA Timber sale](https://services3.arcgis.com/i6myGcM9pBbIhUrY/arcgis/rest/services/HoC2_WFL1/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization i6myGcM9pBbIhUrY · 2026-12-19
- [Urban Forest Mesh Blocks 2024 DPLH 109 PARKS](https://services5.arcgis.com/0DC4vcLptfOKPtFG/arcgis/rest/services/TPP_UrbanForestGreening_May2025/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 0DC4vcLptfOKPtFG · 2026-12-20
- [Services\_Forestry/ForestryBylaw / ForestrySDE.DBO.Bylaw\_Polygon](https://gis2.norfolkcounty.ca/arcgis/rest/services/Services_Forestry/ForestryBylaw/MapServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis2.norfolkcounty.ca · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 12,966, geojson 298, csv 238, xml 201.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
