
# Pk Payment Method

Apple Pay payment method.

*This model accepts additional fields of type Any.*

## Structure

`PkPaymentMethod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `network` | `str` | Optional | - |
| `display_name` | `str` | Optional | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. |
| `mtype` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "network": "Visa",
  "displayName": "MasterCard 5678",
  "type": "credit",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

