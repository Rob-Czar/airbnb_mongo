# London's Airbnb market: a medallion pipeline in MongoDB

Takes a raw [Inside Airbnb](https://insideairbnb.com/get-the-data/) export of London (91,954 rows, 90 columns) through bronze, silver and gold layers on a three-node MongoDB replica set, then charts the results with Matplotlib.

**Start here:** [`airbnb_medallion.ipynb`](airbnb_medallion.ipynb) has the full pipeline, the reasoning behind each cleaning decision, and all outputs.

## What I found

- **Location drives price.** A one-bedroom within 2 km of Charing Cross costs £281 a night, about twice the price of one 8 km out.
- **Professional hosts earn the most.** The 6% of hosts with five or more listings take about half the estimated revenue.

![Median price per guest across London](images/price_map.png)
![Share of hosts, listings and revenue by host size](images/host_size.png)

## How it works

| Layer | Collection | What happens |
|---|---|---|
| Bronze | `bronze_listings` | Raw CSV loaded unchanged, then rows and columns counted |
| Silver | `silver_listings` | Listings without a price and duplicates removed, types fixed, bad prices and old listings flagged, rows reshaped into nested documents |
| Gold | `gold_*` | Three aggregation pipelines, each charted with Matplotlib |

The notebook also saves `data/tableau_map.csv`, the cleaned homes with coordinates, for an interactive map in Tableau. Like the raw file, it stays out of this repo.

## Run it yourself

You need Python 3.10+ and Docker.

1. Start the cluster: `docker compose up -d`, then wait about 30 seconds for the three nodes to connect.
2. Install the packages: `pip install -r requirements.txt`
3. Download the [London listings file](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/listings.csv.gz) into `data/`, still zipped.
4. Open `airbnb_medallion.ipynb` and run all cells. It takes a minute or two.

To use another MongoDB 7.0+ cluster, copy `example.env` to `.env` and set `MONGO_URI`. The raw and cleaned layers together are likely too big for Atlas's free 512 MB tier.

## Data and limits

Data: Inside Airbnb, London, September 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The raw file isn't included here because Inside Airbnb asks that it not be republished. This is a single snapshot, prices are quotes for specific dates, and nights booked are estimated from review counts.
