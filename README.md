# London's Airbnb market: a medallion pipeline in MongoDB

Takes a raw [Inside Airbnb](https://insideairbnb.com/get-the-data/) export of London (91,954 rows, 90 columns) through bronze, silver and gold layers on a three-node MongoDB replica set, then charts the results with Matplotlib.

**Start here:** [`airbnb_medallion.ipynb`](airbnb_medallion.ipynb) has the full pipeline, with the reasoning behind each decision and all outputs.

## What I found

- **6% of hosts take about half the estimated revenue.** They're the ones with five or more listings.
- **About a quarter of entire homes look busier than London's 90-night limit:** 27%, or 19% under a stricter assumption.
- **A one-bedroom within 2 km of Charing Cross costs £281 a night,** twice the price of one 8-12 km out.
- **Bigger hosts get lower ratings:** 4.49 on average for hosts with 20+ listings, against 4.78 for hosts with one.

![Share of hosts, listings and revenue by host size](images/host_tiers.png)
![Median price per guest across London](images/price_map.png)

## How it works

| Layer | Collection | What happens |
|---|---|---|
| Bronze | `bronze_listings` | Raw CSV loaded unchanged, row and column counts checked against the file |
| Silver | `silver_listings` | Duplicates removed, types fixed, bad prices flagged, 90 flat columns reshaped into nested documents, schema enforced by the database |
| Gold | `gold_*` | Five aggregation pipelines, one per question |

MongoDB features used: replica set with majority writes, aggregation pipelines (`$geoNear`, `$bucket`, `$median`, `$setWindowFields`, `$merge`), schema validation, compound and geospatial indexes, and a failover test.

## Run it yourself

You need Python 3.10+ and Docker.

1. Start the cluster: `docker compose up -d`, then wait about 30 seconds for the three nodes to connect.
2. Install the packages: `pip install -r requirements.txt`
3. Download the [London listings file](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/listings.csv.gz) into `data/`, still zipped.
4. Open `airbnb_medallion.ipynb` and run all cells. It takes a minute or two.

To use another MongoDB 7.0+ cluster, copy `example.env` to `.env` and set `MONGO_URI`. The raw and cleaned layers together are likely too big for Atlas's free 512 MB tier.

## Data and limits

Data: Inside Airbnb, London, September 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The raw file isn't included here because Inside Airbnb asks that it not be republished. This is a single snapshot, prices are quotes for specific dates, and nights booked are estimated from review counts.
