
# Card Scheme Configuration

How to configure a given card scheme.

*This model accepts additional fields of type Any.*

## Structure

`CardSchemeConfiguration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Required | Card Scheme networks connects acquiring banks to issuing banks so that a customer transaction can be verified.<br><br>Is a middle man that also provide additional services, such as data processing, international transactions, etc. |
| `configuration` | [`Configuration`](../../doc/models/configuration.md) | Optional | How to configure a given card scheme. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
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
```

