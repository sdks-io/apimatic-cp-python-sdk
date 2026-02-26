
# Airline Ancillary Data

Airline specific data

*This model accepts additional fields of type Any.*

## Structure

`AirlineAncillaryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pnr` | `str` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. |
| `passenger_id` | `str` | Optional | If ancillary is linked to a specific passenger, include id linking it to that passenger. |
| `journey_segment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Optional | Optional journey segment that ancillary is tied to.<br><br>Example:<br>If a bag is being sold for an entire journey segment, regardless of number of layovers (legs), this should be provided. |
| `travel_leg_id` | `str` | Optional | If ancillary is linked to a specific leg of travel, include id linking it to that leg. |
| `details` | [`AncillaryDetails`](../../doc/models/ancillary-details.md) | Required | Airline Ancillary details and codes. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "pnr": "PNR001",
  "passengerId": "7d71c9eb-723f-4f30-8da8-54374bd01b00",
  "travelLegId": "ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00",
  "details": {
    "subcode": "0MJ",
    "group": "BG",
    "subgroup": "CY",
    "rficCode": "A",
    "descriptions": {
      "10": "Up to 22 lb/10 kg",
      "80": "Between 80 li/201 lcm and 109 li/277 lcm"
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "journeySegment": "MULTI_CITY_7",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

