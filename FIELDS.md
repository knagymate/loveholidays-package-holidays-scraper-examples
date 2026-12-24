# Input and output fields of the Loveholidays Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string | required | Country, island, region, city or resort, e.g. Tenerife, Costa Adeje, Majorca or Paris. Use the destination's name in the language of the selected market (e.g. 'Teneriffa' for Germany). |
| `searchType` | string | `package` | Package holidays (hotel + return flights) or hotel-only stays without flights. One of `package`, `hotel`. |
| `maxItems` | integer | `100` | Maximum number of holiday offers (one per hotel) to scrape. |
| `departureDate` | string | – | Date of the outbound flight (package) or the check-in (hotel only), YYYY-MM-DD. Leave empty to search 30 days from today. |
| `nights` | integer | `7` | Length of the stay in nights. From 1 to 28. |
| `dateFlexibility` | integer | `0` | Also search departures up to this many days before and after the departure date. Package holidays only. From 0 to 7. |
| `rooms` | integer | `1` | Number of rooms. Adults and children are spread evenly over the rooms. |
| `adults` | integer | `2` | Number of adults (18+), at least one per room. |
| `childAges` | array | – | Age of each child at the time of travel (0–17), e.g. [4, 9] for two children. Leave empty for no children. |
| `departureAirports` | array | – | IATA codes of the airports to fly from, e.g. LGW, MAN or STN; group codes such as LON (any London airport) also work. The airports must belong to the selected market. Leave empty for any airport. Package holidays only. |
| `outboundTimes` | array | – | Only offers whose outbound flight departs in any of these parts of the day. Any of `morning`, `afternoon`, `evening`. |
| `inboundTimes` | array | – | Only offers whose return flight departs in any of these parts of the day. Any of `morning`, `afternoon`, `evening`. |
| `sortBy` | string | `popular` | Order of the results, as on loveholidays' search page. One of `popular`, `popular_for_families`, `price_low_to_high`, `price_high_to_low`, `tripadvisor_rating`. |
| `boardBasis` | array | – | Only offers with any of these meal plans. Any of `all_inclusive`, `full_board`, `half_board`, `bed_and_breakfast`, `self_catering`, `room_only`. |
| `starRating` | array | – | Only hotels with any of these official star ratings. Any of `1`, `2`, `3`, `4`, `5`. |
| `propertyTypes` | array | – | Only properties of any of these types. Any of `apartment`, `boutique`, `hotel`, `villa`. |
| `minLoveholidaysRating` | string | `any` | Lowest loveholidays customer rating (out of 5). One of `any`, `3`, `3.5`, `4`, `4.5`, `5`. |
| `minTripadvisorRating` | string | `any` | Lowest Tripadvisor rating (out of 5). On the Germany and Austria markets, loveholidays shows HolidayCheck ratings instead, and this filter applies to the HolidayCheck rating. One of `any`, `3`, `3.5`, `4`, `4.5`, `5`. |
| `maxPricePerPerson` | integer | – | Highest total price per person, flights included, in the currency of the selected market (e.g. 800 = £800 on the UK market). Package holidays only. |
| `holidayTypes` | array | – | Only hotels suited to the selected holiday types. Any of `beach`, `close_to_airport`, `adults_only`, `couples_relaxation`, `family_friendly`, `activity_and_social`, `luxury`, `nightlife`, `wellness_and_spa`. |
| `hotelFacilities` | array | – | Only hotels with the selected facilities. Any of `air_conditioning`, `bar`, `beauty_treatments`, `disabled_facilities`, `gym`, `massage`, `satellite_tv`, `wifi`. |
| `pools` | array | – | Only hotels with the selected pool features. Any of `indoor_pool`, `infinity_pool`, `kids_pool`, `outdoor_pool`, `pool_bar`, `swimming_pool`, `water_slides`. |
| `kidsFacilities` | array | – | Only hotels with the selected facilities for children. Any of `kids_club`, `kids_pool`, `playground`, `theme_parks`, `water_slides`. |
| `promotionTags` | array | – | Only hotels with the selected offers or awards. Any of `free_child_stays`, `most_loved`. |
| `market` | string | `GB` | loveholidays country site to search. It sets the currency of all prices, the departure airports and the language of place names. One of `GB`, `IE`, `DE`, `AT`, `NL`, `DK`, `SE`, `NO`, `PL`, `CZ`. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
The results describe hotels, flights and prices. There are no fields about guests or other people.
A value the site does not show is `null` or empty.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | loveholidays ID of the hotel. | `6165` |
| `name` | string | Name of the hotel. | `Blue Bay Resort` |
| `url` | string | Hotel page on loveholidays. | `https://www.loveholidays.com/holidays/crete/aghia-pelagia/bl…` |
| `offerUrl` | string | Offer page for the dates and guests of this search. | `https://www.loveholidays.com/holidays/l/?date=2027-05-18&dep…` |
| `searchType` | string | 'package' (hotel and return flights) or 'hotel' (no flights), as in the input. | `package` |
| `image` | string | URL of the main photo. | `https://a.loveholidays.com/hotels/6165/84c6aec2a72e85874cdda…` |
| `images` | array | URLs of the hotel photos. | `https://a.loveholidays.com/hotels/6165/84c6aec2a72e85874cdda…` |
| `imageCount` | integer | Number of photos loveholidays has of the hotel. | `41` |
| `address` | object | Where the hotel is, from the resort up. |  |
| `address.resort` | string | Resort or town. | `Aghia Pelagia` |
| `address.region` | string | Region or island. The country where loveholidays gives no region, e.g. Malta. | `Crete` |
| `address.area` | string | Country or island group above the region. Null where loveholidays gives no region. | `Greek Islands` |
| `location` | object | GPS coordinates of the hotel. |  |
| `location.latitude` | number | Latitude. | `35.415346584` |
| `location.longitude` | number | Longitude. | `25.016201735` |
| `destinationId` | string | loveholidays ID of the resort. | `621` |
| `nearby` | array | Notes on the surroundings, e.g. 'Close to the beach'. | `Close to the beach` |
| `starRating` | number | Official star rating of the hotel. | `4` |
| `loveholidaysRating` | number | Rating by loveholidays customers, out of 5. | `4.28` |
| `loveholidaysReviewCount` | integer | Number of reviews behind loveholidaysRating. | `358` |
| `tripadvisorRating` | number | Tripadvisor rating, out of 5. | `4.1` |
| `tripadvisorReviewCount` | integer | Number of reviews behind tripadvisorRating. | `2319` |
| `holidaycheckRating` | number | HolidayCheck rating, out of 5. Only on the DE and AT markets. | `4.01` |
| `holidaycheckReviewCount` | integer | Number of reviews behind holidaycheckRating. | `746` |
| `labels` | array | Badges of the hotel, e.g. 'Most Loved'. | `Sale` |
| `recentViews` | string | Text on recent views of the hotel page. | `Hotel viewed over 500 times in the last 24 hours` |
| `boardBasisCode` | string | Board code: AI, FB, HB, BB, SC or RO. | `BB` |
| `boardBasis` | string | Name of the board, e.g. 'All inclusive'. | `Bed and breakfast` |
| `checkIn` | string | Check-in date, YYYY-MM-DD. | `2027-05-18` |
| `checkOut` | string | Check-out date, YYYY-MM-DD. | `2027-05-25` |
| `nights` | integer | Length of the stay in nights. | `7` |
| `totalPrice` | number | Price for the whole party, in priceCurrency. | `1218` |
| `pricePerPerson` | number | Price per person. Children under 2 are not counted. | `609` |
| `hotelPrice` | number | Hotel part of the price for the whole party. For packages on the GB market, totalPrice is 2.50 GBP per person (children under 2 not counted) higher than hotelPrice + flightPrice. | `565.54` |
| `flightPrice` | number | Flight part of the price for the whole party. Null for hotel-only stays. | `647.46` |
| `originalTotalPrice` | number | Previous price for the whole party. Null without a discount. | `1482.46` |
| `discountAmount` | number | Saving compared with the previous price. Null without a discount. | `264.46` |
| `discountPercent` | number | Saving in percent of the previous price. Null without a discount. | `17.8` |
| `payAtHotel` | number | Amount due at the hotel. | `58.57` |
| `lowestDeposit` | number | Lowest deposit to book the offer. | `38` |
| `priceCurrency` | string | ISO 4217 currency code of the prices, e.g. 'GBP'. | `GBP` |
| `atolProtected` | boolean | Whether the offer is ATOL protected. | `true` |
| `financiallyProtected` | boolean | Whether the offer is financially protected. | `true` |
| `outboundFlight` | object | Flight to the destination. Null for hotel-only stays. |  |
| `outboundFlight.departureAirport` | object | Departure airport. |  |
| `outboundFlight.departureAirport.code` | string | IATA code of the airport. | `MAN` |
| `outboundFlight.departureAirport.name` | string | Name of the airport. | `Manchester (MAN)` |
| `outboundFlight.arrivalAirport` | object | Arrival airport. |  |
| `outboundFlight.arrivalAirport.code` | string | IATA code of the airport. | `HER` |
| `outboundFlight.arrivalAirport.name` | string | Name of the airport. | `Heraklion (HER)` |
| `outboundFlight.departureTime` | string | Local departure time, e.g. '2027-05-03T09:50'. | `2027-05-18T08:00` |
| `outboundFlight.arrivalTime` | string | Local arrival time, e.g. '2027-05-03T14:15'. | `2027-05-18T18:25` |
| `outboundFlight.durationMinutes` | integer | Duration in minutes. | `505` |
| `outboundFlight.stops` | integer | Number of stops, 0 for a direct flight. | `1` |
| `outboundFlight.airlines` | array | Names of the airlines. | `Eurowings` |
| `outboundFlight.flightNumbers` | array | Flight numbers, one per single flight. | `EW9341` |
| `outboundFlight.segments` | array | Each single flight of the journey. |  |
| `outboundFlight.segments[].flightNumber` | string | Flight number, e.g. 'EZY8035'. | `EW9341` |
| `outboundFlight.segments[].airline` | string | Name of the airline. | `Eurowings` |
| `outboundFlight.segments[].airlineCode` | string | Code of the airline. | `EW` |
| `outboundFlight.segments[].cabinClass` | string | Cabin class. | `ECONOMY` |
| `outboundFlight.segments[].departureAirport` | object | Departure airport. |  |
| `outboundFlight.segments[].departureAirport.code` | string | IATA code of the airport. | `MAN` |
| `outboundFlight.segments[].departureAirport.name` | string | Name of the airport. | `Manchester (MAN)` |
| `outboundFlight.segments[].arrivalAirport` | object | Arrival airport. |  |
| `outboundFlight.segments[].arrivalAirport.code` | string | IATA code of the airport. | `DUS` |
| `outboundFlight.segments[].arrivalAirport.name` | string | Name of the airport. | `Dusseldorf (DUS)` |
| `outboundFlight.segments[].departureTime` | string | Local departure time, e.g. '2027-05-03T09:50'. | `2027-05-18T08:00` |
| `outboundFlight.segments[].arrivalTime` | string | Local arrival time, e.g. '2027-05-03T14:15'. | `2027-05-18T10:25` |
| `outboundFlight.segments[].durationMinutes` | integer | Duration in minutes. | `85` |
| `inboundFlight` | object | Return flight. Null for hotel-only stays. |  |
| `inboundFlight.departureAirport` | object | Departure airport. |  |
| `inboundFlight.departureAirport.code` | string | IATA code of the airport. | `HER` |
| `inboundFlight.departureAirport.name` | string | Name of the airport. | `Heraklion (HER)` |
| `inboundFlight.arrivalAirport` | object | Arrival airport. |  |
| `inboundFlight.arrivalAirport.code` | string | IATA code of the airport. | `MAN` |
| `inboundFlight.arrivalAirport.name` | string | Name of the airport. | `Manchester (MAN)` |
| `inboundFlight.departureTime` | string | Local departure time, e.g. '2027-05-03T09:50'. | `2027-05-25T20:50` |
| `inboundFlight.arrivalTime` | string | Local arrival time, e.g. '2027-05-03T14:15'. | `2027-05-25T23:15` |
| `inboundFlight.durationMinutes` | integer | Duration in minutes. | `265` |
| `inboundFlight.stops` | integer | Number of stops, 0 for a direct flight. | `0` |
| `inboundFlight.airlines` | array | Names of the airlines. | `easyJet` |
| `inboundFlight.flightNumbers` | array | Flight numbers, one per single flight. | `EZY2058` |
| `inboundFlight.segments` | array | Each single flight of the journey. |  |
| `inboundFlight.segments[].flightNumber` | string | Flight number, e.g. 'EZY8035'. | `EZY2058` |
| `inboundFlight.segments[].airline` | string | Name of the airline. | `easyJet` |
| `inboundFlight.segments[].airlineCode` | string | Code of the airline. | `EZY` |
| `inboundFlight.segments[].cabinClass` | string | Cabin class. | `ECONOMY` |
| `inboundFlight.segments[].departureAirport` | object | Departure airport. |  |
| `inboundFlight.segments[].departureAirport.code` | string | IATA code of the airport. | `HER` |
| `inboundFlight.segments[].departureAirport.name` | string | Name of the airport. | `Heraklion (HER)` |
| `inboundFlight.segments[].arrivalAirport` | object | Arrival airport. |  |
| `inboundFlight.segments[].arrivalAirport.code` | string | IATA code of the airport. | `MAN` |
| `inboundFlight.segments[].arrivalAirport.name` | string | Name of the airport. | `Manchester (MAN)` |
| `inboundFlight.segments[].departureTime` | string | Local departure time, e.g. '2027-05-03T09:50'. | `2027-05-25T20:50` |
| `inboundFlight.segments[].arrivalTime` | string | Local arrival time, e.g. '2027-05-03T14:15'. | `2027-05-25T23:15` |
| `inboundFlight.segments[].durationMinutes` | integer | Duration in minutes. | `265` |
| `luggageIncluded` | boolean | Whether hold luggage is included. Null for hotel-only stays. | `false` |
| `luggage` | string | Luggage allowance text, e.g. 'Hand luggage only'. | `Hand luggage only` |
| `market` | string | loveholidays market of the search, e.g. 'GB'. | `GB` |
| `adults` | integer | Number of adults, as in the input. | `2` |
| `childAges` | array | Ages of the children, as in the input. |  |
| `rooms` | integer | Number of rooms, as in the input. | `1` |
| `scrapedAt` | string | Time the offer was scraped, ISO 8601 in UTC. | `2026-12-23T22:45:01Z` |
