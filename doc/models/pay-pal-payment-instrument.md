
# Pay Pal Payment Instrument

Represents a PayPal account or payment instrument used for transactions.
This schema is specific to PayPal and does not imply wallet storage.

*This model accepts additional fields of type Any.*

## Structure

`PayPalPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "PAYPAL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

