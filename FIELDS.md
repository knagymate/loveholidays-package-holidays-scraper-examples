# Output fields of the Loveholidays Scraper

Based on the dataset schema and real results of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
The results describe hotels, flights and prices. There are no fields about guests or other people.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | Hotel ID on loveholidays | `6165` |
| `name` | string | Hotel name | `Blue Bay Resort` |
| `url` | string | Hotel page | `https://www.loveholidays.com/holidays/crete/aghia-pelagia/bl…` |
| `offerUrl` | string | Offer page for your dates and guests | `https://www.loveholidays.com/holidays/l/?date=2027-05-18&dep…` |
| `searchType` | string | `package` or `hotel`, as in the input | `package` |
| `image` | string | Main photo | `https://a.loveholidays.com/hotels/6165/84c6aec2a72e85874cdda…` |
| `images` | array | Photo links | `https://a.loveholidays.com/hotels/6165/84c6aec2a72e85874cdda…` |
| `imageCount` | integer | Number of photos of the hotel | `41` |
| `address` | object | Place of the hotel |  |
| `address.resort` | string | Resort or town | `Aghia Pelagia` |
| `address.region` | string | Island or region | `Crete` |
| `address.area` | string | Country or island group | `Greek Islands` |
| `location` | object | Coordinates of the hotel |  |
| `location.latitude` | number | Latitude | `35.415346584` |
| `location.longitude` | number | Longitude | `25.016201735` |
| `destinationId` | string | ID of the resort | `621` |
| `nearby` | array | Notes on the surroundings | `Close to the beach` |
| `starRating` | number | Official stars, 0 when loveholidays gives none | `4` |
| `loveholidaysRating` | number | loveholidays rating out of 5 | `4.28` |
| `loveholidaysReviewCount` | integer | Reviews behind the loveholidays rating | `358` |
| `tripadvisorRating` | number | Tripadvisor rating out of 5, empty on the German and Austrian sites | `4.1` |
| `tripadvisorReviewCount` | integer | Reviews behind the Tripadvisor rating | `2319` |
| `holidaycheckRating` | number | HolidayCheck rating, German and Austrian sites only | `4.01` |
| `holidaycheckReviewCount` | integer | Reviews behind the HolidayCheck rating | `746` |
| `labels` | array | Badges shown on the offer | `Sale` |
| `recentViews` | string | Text on recent page views | `Hotel viewed over 500 times in the last 24 hours` |
| `boardBasisCode` | string | `AI`, `FB`, `HB`, `BB`, `SC` or `RO` | `BB` |
| `boardBasis` | string | Meal plan in English | `Bed and breakfast` |
| `checkIn` | string | First day of the stay | `2027-05-18` |
| `checkOut` | string | Last day of the stay | `2027-05-25` |
| `nights` | integer | Length of the stay | `7` |
| `totalPrice` | number | Price for the whole party | `1218` |
| `pricePerPerson` | number | Price per person | `609` |
| `hotelPrice` | number | Hotel part of the price | `565.54` |
| `flightPrice` | number | Flight part of the price, packages only | `647.46` |
| `originalTotalPrice` | number | Previous price for the whole party, empty without a discount | `1482.46` |
| `discountAmount` | number | Previous price minus current price | `264.46` |
| `discountPercent` | number | Discount in percent | `17.8` |
| `payAtHotel` | number | Amount due at the hotel | `58.57` |
| `lowestDeposit` | number | Lowest deposit to book | `38` |
| `priceCurrency` | string | Currency of all prices | `GBP` |
| `atolProtected` | boolean | ATOL protection | `true` |
| `financiallyProtected` | boolean | Financial protection | `true` |
| `outboundFlight` | object | Flight to the destination, packages only |  |
| `outboundFlight.departureAirport` | object | Airport of departure |  |
| `outboundFlight.departureAirport.code` | string | IATA code | `MAN` |
| `outboundFlight.departureAirport.name` | string | Airport name | `Manchester (MAN)` |
| `outboundFlight.arrivalAirport` | object | Airport of arrival |  |
| `outboundFlight.arrivalAirport.code` | string | IATA code | `HER` |
| `outboundFlight.arrivalAirport.name` | string | Airport name | `Heraklion (HER)` |
| `outboundFlight.departureTime` | string | Local time of departure | `2027-05-18T08:00` |
| `outboundFlight.arrivalTime` | string | Local time of arrival | `2027-05-18T18:25` |
| `outboundFlight.durationMinutes` | integer | Duration in minutes | `505` |
| `outboundFlight.stops` | integer | Number of stops, 0 for a direct flight | `1` |
| `outboundFlight.airlines` | array | Airlines | `Eurowings` |
| `outboundFlight.flightNumbers` | array | Flight numbers | `EW9341` |
| `outboundFlight.segments` | array | Every single flight of the journey |  |
| `outboundFlight.segments[].flightNumber` | string | Flight number | `EW9341` |
| `outboundFlight.segments[].airline` | string | Airline | `Eurowings` |
| `outboundFlight.segments[].airlineCode` | string | Airline code | `EW` |
| `outboundFlight.segments[].cabinClass` | string | Cabin class | `ECONOMY` |
| `outboundFlight.segments[].departureAirport` | object | Airport of departure |  |
| `outboundFlight.segments[].departureAirport.code` | string | IATA code | `MAN` |
| `outboundFlight.segments[].departureAirport.name` | string | Airport name | `Manchester (MAN)` |
| `outboundFlight.segments[].arrivalAirport` | object | Airport of arrival |  |
| `outboundFlight.segments[].arrivalAirport.code` | string | IATA code | `DUS` |
| `outboundFlight.segments[].arrivalAirport.name` | string | Airport name | `Dusseldorf (DUS)` |
| `outboundFlight.segments[].departureTime` | string | Local time of departure | `2027-05-18T08:00` |
| `outboundFlight.segments[].arrivalTime` | string | Local time of arrival | `2027-05-18T10:25` |
| `outboundFlight.segments[].durationMinutes` | integer | Duration in minutes | `85` |
| `inboundFlight` | object | Flight home, packages only |  |
| `inboundFlight.departureAirport` | object | Airport of departure |  |
| `inboundFlight.departureAirport.code` | string | IATA code | `HER` |
| `inboundFlight.departureAirport.name` | string | Airport name | `Heraklion (HER)` |
| `inboundFlight.arrivalAirport` | object | Airport of arrival |  |
| `inboundFlight.arrivalAirport.code` | string | IATA code | `MAN` |
| `inboundFlight.arrivalAirport.name` | string | Airport name | `Manchester (MAN)` |
| `inboundFlight.departureTime` | string | Local time of departure | `2027-05-25T20:50` |
| `inboundFlight.arrivalTime` | string | Local time of arrival | `2027-05-25T23:15` |
| `inboundFlight.durationMinutes` | integer | Duration in minutes | `265` |
| `inboundFlight.stops` | integer | Number of stops, 0 for a direct flight | `0` |
| `inboundFlight.airlines` | array | Airlines | `easyJet` |
| `inboundFlight.flightNumbers` | array | Flight numbers | `EZY2058` |
| `inboundFlight.segments` | array | Every single flight of the journey |  |
| `inboundFlight.segments[].flightNumber` | string | Flight number | `EZY2058` |
| `inboundFlight.segments[].airline` | string | Airline | `easyJet` |
| `inboundFlight.segments[].airlineCode` | string | Airline code | `EZY` |
| `inboundFlight.segments[].cabinClass` | string | Cabin class | `ECONOMY` |
| `inboundFlight.segments[].departureAirport` | object | Airport of departure |  |
| `inboundFlight.segments[].departureAirport.code` | string | IATA code | `HER` |
| `inboundFlight.segments[].departureAirport.name` | string | Airport name | `Heraklion (HER)` |
| `inboundFlight.segments[].arrivalAirport` | object | Airport of arrival |  |
| `inboundFlight.segments[].arrivalAirport.code` | string | IATA code | `MAN` |
| `inboundFlight.segments[].arrivalAirport.name` | string | Airport name | `Manchester (MAN)` |
| `inboundFlight.segments[].departureTime` | string | Local time of departure | `2027-05-25T20:50` |
| `inboundFlight.segments[].arrivalTime` | string | Local time of arrival | `2027-05-25T23:15` |
| `inboundFlight.segments[].durationMinutes` | integer | Duration in minutes | `265` |
| `luggageIncluded` | boolean | Whether hold luggage is included | `false` |
| `luggage` | string | Luggage allowance in the language of the site | `Hand luggage only` |
| `market` | string | Country site, as in the input | `GB` |
| `adults` | integer | Number of adults, as in the input | `2` |
| `childAges` | array | Ages of the children, as in the input |  |
| `rooms` | integer | Number of rooms, as in the input | `1` |
| `scrapedAt` | string | Time of the scrape in UTC | `2026-12-23T22:45:01Z` |
