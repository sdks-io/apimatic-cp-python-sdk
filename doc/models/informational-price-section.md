
# Informational Price Section

Section of the informational price breakdown.

*This model accepts additional fields of type Any.*

## Structure

`InformationalPriceSection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | Optional type of row that can be passed.<br><br>Depending on where this displayed, this field may or may not be used.<br><br>**Constraints**: *Maximum Length*: `50` |
| `rows` | [`List[InformationalPriceRow]`](../../doc/models/informational-price-row.md) | Required | - |
| `total_row` | [`TotalRow`](../../doc/models/total-row.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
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
```

