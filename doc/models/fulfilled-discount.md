
# Fulfilled Discount

Fulfilled discount.

*This model accepts additional fields of type Any.*

## Structure

`FulfilledDiscount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"DISCOUNT"` |
| `fulfillment_status` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. |
| `fulfilled_price` | [`Amount`](../../doc/models/amount.md) | Optional | Conditional property that should be sent if `fulfillmentStatus` is `PARTIAL`.<br><br>`fulfilledPrice` must be less than or equal to original `price`. |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `discount_code` | `str` | Required | The code that has been applied as a promotion. |
| `discount_amount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "DISCOUNT",
  "fulfillmentStatus": "PARTIAL",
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
  "fulfilledPrice": {
    "currency": "currency4",
    "value": 204,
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

