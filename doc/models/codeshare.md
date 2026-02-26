
# Codeshare

Information about codesharing agreement for this flight.

*This model accepts additional fields of type Any.*

## Structure

`Codeshare`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operating_carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Details of the carrier for this leg of the trip. |
| `operating_flight_number` | `str` | Optional | Number assigned to this individual flight<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `7`, *Pattern*: `^[a-zA-Z0-9]{1,7}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "operatingFlightNumber": "BA98",
  "operatingCarrier": {
    "code": "code8",
    "name": "name0",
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

