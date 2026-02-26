
# Bundled Discount

Represents a discount that is part of a bundle.

*This model accepts additional fields of type Any.*

## Structure

`BundledDiscount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"DISCOUNT"` |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `discount_code` | `str` | Required | The code that has been applied as a promotion. |
| `discount_amount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "DISCOUNT",
  "title": "Hotel Reservation",
  "discountCode": "DISCOUNT100",
  "discountAmount": {
    "currency": "USD",
    "value": -101,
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

