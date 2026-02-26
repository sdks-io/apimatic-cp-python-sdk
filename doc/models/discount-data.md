
# Discount Data

Promotion code applied to the order.

*This model accepts additional fields of type Any.*

## Structure

`DiscountData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `discount_code` | `str` | Required | The code that has been applied as a promotion. |
| `discount_amount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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

