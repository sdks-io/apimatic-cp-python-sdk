
# Airline Fare Data

Airline specific data.

*This model accepts additional fields of type Any.*

## Structure

`AirlineFareData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pnr` | `str` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. |
| `carrier_name` | `str` | Required | - |
| `passenger_ids` | `List[str]` | Optional | **Constraints**: *Unique Items Required* |
| `fare_basis_codes` | `List[str]` | Required | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `8`, *Pattern*: `^[a-zA-Z0-9]{3,8}$` |
| `itinerary_type` | [`ItineraryType`](../../doc/models/itinerary-type.md) | Required | Type of itinerary being booked for travel.<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>Only a single journey is being taken, with no return journey booked.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>Two journeys are being booked, one outbound and one inbound. Final inbound journey will be returning to where the traveler started.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>Multiple journeys are being booked at once between various cities.</td><br>  </tr><br></tbody><br></table><br> |
| `journey_segment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Optional | Segment of the journey.<br><br>Given an the following `ItineraryType`, here are the example JourneySegment to use:<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Journey Segment</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>OUTBOUND</td><br>    <td>Single Journey</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>OUTBOUND</td><br>    <td>First Journey, leaving.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>INBOUND</td><br>    <td>Second Journey, returning.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_1</td><br>    <td>First Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_2</td><br>    <td>Second Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_3</td><br>    <td>Third Journey </td><br>  </tr><br></tbody><br></table><br> |
| `passenger_type_code` | `str` | Optional | Passenger type code (PTC). IATA PTC values are 3-letter alphabetical. Example: ADT, SRC, CNN, INS.<br><br>Commonly used codes include (but definitely not limited to):<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant without a seat<br>- `INS`: Infant with a seat<br>- `SRC`: Senior Citizen<br><br>However, several carriers use non-standard codes that can be up to 5 alphanumeric characters.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `6` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "pnr": "PNR001",
  "carrierName": "Example Airlines",
  "fareBasisCodes": [
    "fareBasisCodes4"
  ],
  "itineraryType": "ONE_WAY",
  "journeySegment": "OUTBOUND",
  "passengerTypeCode": "ADT",
  "passengerIds": [
    "passengerIds7",
    "passengerIds8",
    "passengerIds9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

