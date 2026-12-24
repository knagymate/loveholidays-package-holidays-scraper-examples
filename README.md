# Loveholidays Scraper: Python & JavaScript examples

Download package holidays and hotel-only stays on loveholidays for any destination, date and party as JSON, CSV or Excel, with prices, flights and ratings.

loveholidays is an online travel agent that sells beach and city holidays on 10 country sites, from the UK and Ireland to Germany and Poland.

These examples use the [Loveholidays Scraper](https://apify.com/knagymate/loveholidays-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by loveholidays.

## What you get

- **Total price and price per person** for your party (`totalPrice`, `pricePerPerson`)
- **Hotel and flight part** of the price (`hotelPrice`, `flightPrice`)
- **Previous price and discount** where loveholidays shows one (`originalTotalPrice`, `discountPercent`)
- **Outbound and return flight**: airports, times, stops, airline and flight number (`outboundFlight`, `inboundFlight`)
- **Board basis, luggage** allowance and lowest deposit (`boardBasis`, `luggage`, `lowestDeposit`)
- **Star rating**, loveholidays and Tripadvisor ratings with the number of reviews (`starRating`, `loveholidaysRating`, `tripadvisorRating`)
- **Resort, coordinates** and photo links of every hotel (`address`, `location`, `images`)
- **Flexible dates**, up to 7 days before and after your date (`dateFlexibility`)
- **Filters** for airport, flight time, board, stars, facilities and price (`departureAirports`, `outboundTimes`, `boardBasis`, `maxPricePerPerson`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Travel agents and tour operators:** compare your package prices with loveholidays for the same date and party
- **Hotels:** see your price, board and ratings next to the other hotels in the resort
- **Holiday deal sites:** find offers under a price limit and publish the ones with a discount
- **Market research:** compare flight and hotel prices by destination, airport or country site

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Tenerife",
    "departureDate": "2027-04-12",
    "nights": 7,
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/loveholidays-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("boardBasis"), item.get("pricePerPerson"), item.get("priceCurrency"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Tenerife",
  departureDate: "2027-04-12",
  nights: 7,
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/loveholidays-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.boardBasis, item.pricePerPerson, item.priceCurrency);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 offers or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Find the cheapest all inclusive holidays | All inclusive weeks in Majorca with flights from London, lowest price first. | [cheapest-all-inclusive.json](examples/cheapest-all-inclusive.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |
| Plan a family holiday | Prices for two adults and two children, only hotels with a kids club, most popular with families first. | [family-holiday.json](examples/family-holiday.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |
| Catch deals with flexible dates | Departures up to 3 days before or after the date, at most 500 pounds per person, Tripadvisor rating 4 or higher. | [flexible-date-deals.json](examples/flexible-date-deals.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |
| Compare flights from one airport | Holidays in Crete from Manchester with a morning departure. Compare `flightPrice`, `outboundFlight` and `luggage`. | [morning-flights.json](examples/morning-flights.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |
| Benchmark hotel prices in a resort | Hotel-only prices of 4 star hotels in Benidorm for one week. Run it on a schedule to see how prices move. | [hotel-only-benchmark.json](examples/hotel-only-benchmark.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |
| Get prices of the German site | Packages to Majorca on the German site, in euros and from Düsseldorf. Place names must be in German there: Mallorca. | [german-market.json](examples/german-market.json) | [Run it](https://apify.com/knagymate/loveholidays-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new prices to Google Sheets or Slack, for example when `discountPercent` is high.
- **Apify API**: start runs and read results from your own code, as in the scripts above.
- **AI agents**: let an assistant search package holidays through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What can I search for?** One destination per run: a country, island, region, city or resort, written in the language of the chosen site. Hotel names and loveholidays links do not work. There are 10 country sites; `market` picks one and sets the currency and the departure airports.

**What are the limits?** `maxItems` is 100 by default and counts offers. Each hotel comes once, with one offer for your date and party. A search returns fewer if fewer hotels match.

**Is the price per person or for everyone?** Both: `totalPrice` is for the whole party and `pricePerPerson` for one person. On UK packages `totalPrice` is 2.50 pounds per person higher than `hotelPrice` plus `flightPrice`, so use `totalPrice` for comparisons. Children under 2 are not counted as a person.

**Which fields can be empty?** Hotel-only searches have no flight, luggage or flight price, and showed no discount in the test runs. The German site has HolidayCheck instead of Tripadvisor ratings. Discount fields are empty when there is no previous price.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of loveholidays. The results describe hotels, flights and prices, not people.

## Related Actors by the same author

- [Loveholidays Reviews Scraper](https://apify.com/knagymate/loveholidays-reviews-scraper): full review texts of loveholidays hotels.
- [TUI Reviews Scraper](https://apify.com/knagymate/tui-reviews-scraper): hotel reviews from TUI with category ratings.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/loveholidays-scraper/issues). The [Store page](https://apify.com/knagymate/loveholidays-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
