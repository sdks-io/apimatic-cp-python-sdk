
# Airline Fare

Represents an airline fare that is part of a bundle.

*This model accepts additional fields of type Any.*

## Structure

`AirlineFare`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"AIRLINE_FARE"` |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `sku` | `str` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unit_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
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
  "type": "AIRLINE_FARE",
  "title": "Flight & Hotel Package",
  "authorizationGroupId": "PACKAGE",
  "sku": "SKU-001",
  "quantity": 1,
  "unitPrice": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "totalPrice": {
    "currency": "USD",
    "value": 10000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "pnr": "PNR001",
  "carrierName": "Example Airlines",
  "fareBasisCodes": [
    "fareBasisCodes4",
    "fareBasisCodes5"
  ],
  "itineraryType": "ONE_WAY",
  "journeySegment": "OUTBOUND",
  "passengerTypeCode": "ADT",
  "passengerIds": [
    "passengerIds7",
    "passengerIds8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

