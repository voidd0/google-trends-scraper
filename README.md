# Google Trends Scraper: export to CSV or JSON with Python, Node.js or curl

Google Trends scraper for the Trending Now list, many countries in one run: every trend with the search volume Google states, increase in percent, start time, related queries, category and news links, for the past 4, 24 or 48 hours or 7 days. No interest over time charts.

This repository has ready scripts for the [Google Trends Scraper: Trending Now by Country](https://apify.com/v0iddo/google-trends-trending-now) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/google-trends-trending-now), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "geos": [
    "US"
  ],
  "hours": "24",
  "includeNews": true,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `geos` | array | Two letter country codes as Google Trends uses them, such as US, GB, DE, IN, BR or JP. |
| `hours` | string | Trends of the past 4, 24 or 48 hours or the past 7 days (168), the windows Google offers. |
| `category` | string | Only trends Google files under this category: autos, beauty, business, climate, entertainment, food, games, health, hobbies, jobs, law, other, pets, politics... |
| `includeNews` | boolean | Add the news items Google shows for a trend (title, source and link), from the RSS feed of each country. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "trend": "seahawks vs eagles",
  "geo": "US",
  "geoName": "United States",
  "position": 1,
  "searchVolume": 1000000,
  "searchVolumeText": "1M+",
  "increasePercent": 1000,
  "startedAt": "2026-12-19T04:30:00Z",
  "endedAt": null,
  "active": true,
  "category": "Sports",
  "categories": [
    "Sports"
  ],
  "relatedQueries": [
    "seahawks vs eagles",
    "seahawks vs philadelphia eagles",
    "eagles vs seahawks",
    "nfl standings eagles",
    "nfl standings seahawks"
  ],
  "news": [],
  "trendUrl": "https://trends.google.com/trends/explore?q=seahawks%20vs%20eagles&date=now%201-d&geo=US&hl=en-US",
  "hours": 24,
  "scrapedAt": "2026-12-20T02:42:39Z"
}
```

Fields: `trend`, `geo`, `geoName`, `position`, `searchVolume`, `searchVolumeText`, `increasePercent`, `startedAt`, `endedAt`, `active`, `category`, `categories`, `relatedQueries`, `news`, `trendUrl`, `hours`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/google-trends-trending-now').call({"geos": ["US"], "hours": "24", "includeNews": true, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~google-trends-trending-now/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"geos": ["US"], "hours": "24", "includeNews": true, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.80 per 1,000 results**, plus $0.004 per actor start. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
