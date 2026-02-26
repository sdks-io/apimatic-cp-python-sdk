
# Bundle

Represents a collection of products and/or services sold as a single unit.

*This model accepts additional fields of type Any.*

## Structure

`Bundle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `"BUNDLE"` |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `sku` | `str` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unit_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `bundled_items` | List[[BundledProduct](../../doc/models/bundled-product.md) \| [BundledActivity](../../doc/models/bundled-activity.md) \| [BundledAirlineAncillary](../../doc/models/bundled-airline-ancillary.md) \| [BundledAirlineFare](../../doc/models/bundled-airline-fare.md) \| [BundledAutoRental](../../doc/models/bundled-auto-rental.md) \| [BundledDiscount](../../doc/models/bundled-discount.md) \| [BundledLodgingReservation](../../doc/models/bundled-lodging-reservation.md)] | Required | Represents a line item that is part of a bundle.<br><br>**Constraints**: *Minimum Items*: `1` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "BUNDLE",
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
  "bundledItems": [
    {
      "type": "PRODUCT",
      "title": "title2",
      "sku": "sku2",
      "quantity": 152,
      "unitPrice": {
        "currency": "currency6",
        "value": 100,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "totalPrice": null,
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

