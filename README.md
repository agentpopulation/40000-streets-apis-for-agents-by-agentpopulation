<p align="center"><img src="assets/banner.svg" width="100%" alt="Streets and centrelines: 40,482 API endpoints for AI agents. agentpopulation.com."></p>

# Streets and centrelines API endpoints

**40,482 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 5,741 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Streets_and_centrelines_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 40,482.

Selection rule: rows whose title contains one of these words: `street, streets, centerline, centerlines, centreline`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Streets_and_centrelines_API_Endpoints_AgentPopulation_part01.csv.gz` | 40,482 |
| `data/Streets_and_centrelines_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Streets_and_centrelines_API_Services_AgentPopulation.csv` | 5,741 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.arvada.org | maps.arvada.org | 472 |
| maps.newmarket.ca | maps.newmarket.ca | 311 |
| pano.locus.sbs | pano.locus.sbs | 306 |
| gismap.mcallen.net | gismap.mcallen.net | 280 |
| gis2.ohiodnr.gov | gis2.ohiodnr.gov | 278 |
| data.cityofnewyork.us | data.cityofnewyork.us | 263 |
| gis.gscplanning.com | gis.gscplanning.com | 247 |
| ArcGIS organization eM2VFchGNirwcqj6 | services9.arcgis.com | 233 |
| www.ocgis.com | www.ocgis.com | 204 |
| testmapit.fortworthtexas.gov | testmapit.fortworthtexas.gov | 192 |

## Examples

- [Major Streets](https://siouxfalls.data.socrata.com/resource/3dzm-hwdd.json?$limit=5) · siouxfalls.data.socrata.com · 2026-12-16
- [Street Sweeping Zones](https://services6.arcgis.com/GZCJsJngT6kRZkzb/arcgis/rest/services/Alhambra_CityServices/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Alhambra Public Works (ArcGIS Online) · 2026-12-19
- [Downtown Hicksville Revitalization Traffic Impact and Complete Streets Assessmen](https://services1.arcgis.com/XYYbHZEGlLw0p2gz/arcgis/rest/services/UPWP_2020_2021_Fixed_Links_WFL1/FeatureServer/20/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · New York Metropolitan Transportation Council (ArcGIS Online) · 2026-12-20
- [snowemergencyroute / Street](https://maps.lexingtonky.gov/lfucggis/rest/services/snowemergencyroute/MapServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.lexingtonky.gov · 2026-12-24
- [OITGIS/AACO\_Routing / Streets\_Routing\_ND\_Junctions](https://gis.aacounty.org/arcgis/rest/services/OITGIS/AACO_Routing/MapServer/21/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.aacounty.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 39,783, xml 301, csv 222, geojson 176.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
