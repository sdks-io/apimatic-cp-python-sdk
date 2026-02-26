
# Activity

Represents an activity that is part of a bundle.

*This model accepts additional fields of type Any.*

## Structure

`Activity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"ACTIVITY"` |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `sku` | `str` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unit_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `language` | `str` | Optional | Language (ISO 639-1) code of the language that the activity will be in.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[a-z]{2}$` |
| `activity_type` | `str` | Optional | Type of activity.<br><br>Options are:<br><br>- comedy<br>- concert<br>- sports<br>- theater |
| `location` | [`Location`](../../doc/models/location.md) | Optional | Details about a particular location. |
| `supplier_name` | `str` | Optional | Name of company supplying this activity. |
| `start_time` | `datetime` | Required | Planned start time of the activity. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ACTIVITY",
  "title": "Flight & Hotel Package",
  "authorizationGroupId": "PACKAGE",
  "sku": "SKU-001",
  "quantity": 1,
  "unitPrice": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "totalPrice": {
    "currency": "USD",
    "value": 10000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "language": "en",
  "activityType": "Theater",
  "supplierName": "ACME",
  "startTime": "11/15/2024 11:13:14",
  "location": {
    "country": "country8",
    "name": "name4",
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

