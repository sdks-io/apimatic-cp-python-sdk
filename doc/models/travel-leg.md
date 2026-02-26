
# Travel Leg

Leg in the journey.

*This model accepts additional fields of type Any.*

## Structure

`TravelLeg`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Identifier for leg that is unique within this order.<br>This identifier should be used for any reference to this travel leg elsewhere,<br>such as linking this specific leg to an ancillary in the price summary.<br><br>How this identifier is generated is up to the merchant, as long as it is unique within the order. |
| `origin` | [`Airport`](../../doc/models/airport.md) | Required | The travel airport details. |
| `destination` | [`Airport`](../../doc/models/airport.md) | Required | The travel airport details. |
| `departure_time` | `datetime` | Required | The date and time of departure. |
| `arrival_time` | `datetime` | Required | The date and time of arrival. |
| `booking_class_code` | `str` | Optional | IATA code for the class of service for this leg of the trip, such as coach or first class.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{1,2}$` |
| `service_level` | `str` | Optional | Service level purchased, i.e. Economy, Business, First. |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Carrier of this flight.<br><br>> In case of codeshare, this is the marketing flight number. |
| `flight_number` | `str` | Optional | Number assigned to this individual flight.<br><br>> In case of codeshare, this is the marketing flight number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `7`, *Pattern*: `^[a-zA-Z0-9]{1,7}$` |
| `codeshare` | [`Codeshare`](../../doc/models/codeshare.md) | Optional | Information about codesharing agreement for this flight. |
| `stop_over_allowed` | `bool` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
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
```

