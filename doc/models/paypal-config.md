
# Paypal Config

Configuration for PayPal.

*This model accepts additional fields of type Any.*

## Structure

`PaypalConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_id` | `str` | Required | Merchant's PayPal client ID |
| `merchant_id` | `str` | Optional | Merchant's PayPal merchant ID |
| `bn_code` | `str` | Optional | Merchant's PayPal business number code, used for tracking and reporting. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "clientId": "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "merchantId": "FY4YC66TBU3EW",
  "bnCode": "FLAVORsb-i478hj29867728_XY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

