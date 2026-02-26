
# Line Item Base

Line item base. Represents the common fields shared across all
billable items on an order.

*This model accepts additional fields of type Any.*

## Structure

`LineItemBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `mtype` | [`LineItemType`](../../doc/models/line-item-type.md) | Required | The type of line item. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Flight & Hotel Package",
  "type": "PRODUCT",
  "authorizationGroupId": "PACKAGE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

