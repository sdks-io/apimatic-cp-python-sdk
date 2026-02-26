
# Apple Pay Payment Instrument

A payment instrument that is stored in the user's wallet.

*This model accepts additional fields of type Any.*

## Structure

`ApplePayPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `apple_pay_payment` | [`ApplePayInstrumentApplePayNode`](../../doc/models/apple-pay-instrument-apple-pay-node.md) | Required | Apple Pay token that was used in the payment. |
| `billing_address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "APPLE_PAY",
  "applePayPayment": {
    "token": "ctk_abc123def4567637823727",
    "scheme": "VISA",
    "displayName": "Visa 4242",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US",
    "streetAddress2": "streetAddress26",
    "officeBoxNumber": "officeBoxNumber6",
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

