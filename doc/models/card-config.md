
# Card Config

Credit/Debit Card Payment Method that involves a card number (PAN), expiry, and security code.

*This model accepts additional fields of type Any.*

## Structure

`CardConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `supported_schemes` | [`List[CardSchemeConfiguration]`](../../doc/models/card-scheme-configuration.md) | Required | Card Schemes supported for payment<br><br>**Constraints**: *Minimum Items*: `1` |
| `required_fields` | [`List[PaymentField]`](../../doc/models/payment-field.md) | Required | Required fields for processing a card payment<br><br>**Constraints**: *Minimum Items*: `4` |
| `max_splits` | `int` | Required | Maximum number of cards that the payment for the entire order can be split across |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "supportedSchemes": [
    {
      "scheme": "VISA",
      "configuration": {
        "securityCode": {
          "digits": 4,
          "required": false,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "cardNumber": {
          "minimumDigits": 19,
          "maximumDigits": 19,
          "visualFormats": {
            "key0": "visualFormats9",
            "key1": "visualFormats0",
            "key2": "visualFormats1"
          },
          "binRanges": "binRanges2",
          "luhnVerifiable": false,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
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
  ],
  "requiredFields": [
    "CARD_NUMBER",
    "CARD_SECURITY_CODE",
    "CARD_EXPIRY",
    "ADDRESS_OFFICE_BOX_NUMBER"
  ],
  "maxSplits": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

