
# Apple Pay Config

Configuration for Apple Pay.

*This model accepts additional fields of type Any.*

## Structure

`ApplePayConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_id` | `str` | Required | Merchant identifier to be used for the payment |
| `supported_schemes` | [`List[CardScheme]`](../../doc/models/card-scheme.md) | Required | Card Schemes(without configuration) supported for payment |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "merchantId": "merchant.app.companyname.api.payments.test",
  "supportedSchemes": [
    "UNION_PAY",
    "VISA"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

