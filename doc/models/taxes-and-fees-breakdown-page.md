
# Taxes and Fees Breakdown Page

Information to fill the taxes and fees breakdown page.

*This model accepts additional fields of type Any.*

## Structure

`TaxesAndFeesBreakdownPage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sections` | [`List[InformationalPriceSection]`](../../doc/models/informational-price-section.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "sections": [
    {
      "type": "AIR",
      "rows": [
        {
          "title": "US Transportation Tax",
          "amount": {
            "currency": "USD",
            "value": 101,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "amountDescriptor": "x3 Passengers",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "totalRow": {
        "title": "Total Taxes and Fees",
        "amount": {
          "currency": "USD",
          "value": 101,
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

