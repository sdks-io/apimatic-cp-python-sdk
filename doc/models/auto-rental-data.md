
# Auto Rental Data

Auto rental data for the order.

*This model accepts additional fields of type Any.*

## Structure

`AutoRentalData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `booking_reference` | `str` | Required | The booking reference number for the rental.<br><br>MUST match a bookingReference in `IndustryData.AutoRentalData`<br><br>**Constraints**: *Minimum Length*: `1` |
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

