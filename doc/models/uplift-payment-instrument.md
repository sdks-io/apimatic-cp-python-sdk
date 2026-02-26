
# Uplift Payment Instrument

The Uplift payment instrument used in the transaction.

*This model accepts additional fields of type Any.*

## Structure

`UpliftPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | `str` | Required, Constant | Discriminator for Uplift payment instrument.<br><br>**Value**: `"UPLIFT"` |
| `up_id` | `str` | Required | Merchant's Uplift client ID |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "UPLIFT",
  "upId": "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

