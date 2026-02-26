
# Airline Industry Data

AirlineIndustryData for the order.

*This model accepts additional fields of type Any.*

## Structure

`AirlineIndustryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pnr` | `str` | Required | - |
| `itinerary_type` | [`ItineraryType`](../../doc/models/itinerary-type.md) | Required | Type of itinerary being booked for travel.<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>Only a single journey is being taken, with no return journey booked.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>Two journeys are being booked, one outbound and one inbound. Final inbound journey will be returning to where the traveler started.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>Multiple journeys are being booked at once between various cities.</td><br>  </tr><br></tbody><br></table><br> |
| `passengers` | [`List[Passenger]`](../../doc/models/passenger.md) | Required | Passengers that are traveling as part of this itinerary.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `itinerary` | [`List[TravelJourney]`](../../doc/models/travel-journey.md) | Required | A collection of Journeys that Passengers have booked.<br><br>#### Journey<br><br>Traveling from an origin to a destination. May have multiple Travel Legs as part of a journey to get to the final destination.<br><br>> Note that during a One-Way itinerary, there will be exactly 1 journey.<br>> <br>> On a Round-Trip itinerary, there will be exactly 2 journeys.<br>> <br>> Multi-City may have between 2+ journeys.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "pnr": "PNR001",
  "itineraryType": "ONE_WAY",
  "passengers": [
    {
      "givenName": "John",
      "familyName": "Smith",
      "middleName": "Francis",
      "namePrefix": "Mr.",
      "nameSuffix": "IV",
      "dateOfBirth": "1970-01-01",
      "gender": "FEMALE",
      "email": "john.smith@example.com",
      "id": "7d71c9eb-723f-4f30-8da8-54374bd01b00",
      "type": "ADT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "itinerary": [
    {
      "journeySegment": "OUTBOUND",
      "legs": [
        {
          "id": "ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00",
          "origin": {
            "country": "US",
            "name": "Atlanta Hartsfield-Jackson airport",
            "iataCode": "JFK",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "destination": {
            "country": "US",
            "name": "Atlanta Hartsfield-Jackson airport",
            "iataCode": "JFK",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "departureTime": "11/15/2024 11:13:14",
          "arrivalTime": "11/15/2024 11:13:14",
          "bookingClassCode": "H",
          "serviceLevel": "Economy",
          "flightNumber": "BA98",
          "stopOverAllowed": false,
          "carrier": {
            "code": "code0",
            "name": "name2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "codeshare": {
            "operatingCarrier": {
              "code": "code8",
              "name": "name0",
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "operatingFlightNumber": "operatingFlightNumber2",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

