
# Card Payment Instrument

The card payment instrument.

*This model accepts additional fields of type Any.*

## Structure

`CardPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `card` | [`CardInstrumentCardNode`](../../doc/models/card-instrument-card-node.md) | Required | Card that was used in the payment. |
| `billing_address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. |
| `phone` | [`Phone`](../../doc/models/phone.md) | Required | Telephone number. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "CARD",
  "card": {
    "token": "ctk_abc123def4567637823727",
    "scheme": "VISA",
    "cardholderFullName": "John Doe",
    "maskedNumber": "************1111",
    "displayName": "Visa 1111",
    "fundingType": "CREDIT",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "billingAddress": {
    "streetAddress1": "123 Main Street",
    "locality": "San Francisco",
    "region": "CA",
    "postalCode": "94107",
    "country": "US",
    "streetAddress2": "streetAddress26",
    "officeBoxNumber": "officeBoxNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "phone": {
    "phoneCountryCode": "+1",
    "phoneNumber": "5555555555",
    "isPhoneVerified": false,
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

