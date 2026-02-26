
# Lodging Reservation Data

Lodging reservation data for the order.

*This model accepts additional fields of type Any.*

## Structure

`LodgingReservationData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `booking_reference` | `str` | Required | Reference number for the booking.<br><br>MUST match a bookingReference in `IndustryData.LodgingData`.<br><br>**Constraints**: *Minimum Length*: `1` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "bookingReference": "REF001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

