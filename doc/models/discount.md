
# Discount

Represents a discount that is part of a bundle.

*This model accepts additional fields of type Any.*

## Structure

`Discount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"DISCOUNT"` |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `discount_code` | `str` | Required | The code that has been applied as a promotion. |
| `discount_amount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "DISCOUNT",
  "title": "Flight & Hotel Package",
  "authorizationGroupId": "PACKAGE",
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

