
# Travel Journey

Traveling from an origin to a destination. May have multiple Travel Legs as part of a journey to get to the final destination.

Note that during a One-Way itinerary, there will be exactly 1 journey.

On a Round-Trip itinerary, there will be exactly 2 journeys.

Multi-City may have between 2+ journeys.

*This model accepts additional fields of type Any.*

## Structure

`TravelJourney`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `journey_segment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Required | Segment of the journey.<br><br>Given an the following `ItineraryType`, here are the example JourneySegment to use:<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Journey Segment</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>OUTBOUND</td><br>    <td>Single Journey</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>OUTBOUND</td><br>    <td>First Journey, leaving.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>INBOUND</td><br>    <td>Second Journey, returning.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_1</td><br>    <td>First Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_2</td><br>    <td>Second Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_3</td><br>    <td>Third Journey </td><br>  </tr><br></tbody><br></table><br> |
| `legs` | [`List[TravelLeg]`](../../doc/models/travel-leg.md) | Required | A collection of travel legs that make up the journey.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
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
```

