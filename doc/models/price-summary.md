
# Price Summary

Summary or breakdown of the pricing of each individual item
being purchased as part of an order, along with the total cost to the Buyer.

*This model accepts additional fields of type Any.*

## Structure

`PriceSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line_items` | List[[Product](../../doc/models/product.md) \| [Activity](../../doc/models/activity.md) \| [AirlineFare](../../doc/models/airline-fare.md) \| [AirlineAncillary](../../doc/models/airline-ancillary.md) \| [AutoRental](../../doc/models/auto-rental.md) \| [Bundle](../../doc/models/bundle.md) \| [Discount](../../doc/models/discount.md) \| [LodgingReservation](../../doc/models/lodging-reservation.md)] | Required | Represents a line item that is part of a bundle.<br><br>**Constraints**: *Minimum Items*: `1` |
| `tax_lines` | [`List[Tax]`](../../doc/models/tax.md) | Optional | Tax lines to be added to the entire order. |
| `sub_total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total of all lineItems, excluding all taxes and fees. |
| `total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total cost of order to the buyer. Includes all taxes and fees. |
| `authorization_groups` | [`List[AuthorizationGroupFull]`](../../doc/models/authorization-group-full.md) | Optional | > If an authorization group exists, all top-level line items must correspond to an appropriate authorization group.<br><br>A means of grouping line items together into separate authorizations for Aggregate Payments.<br><br>As an example, if a buyer has the following line items:<br><br>1. Flight<br>2. Airport Lounge Access<br>3. Hotel<br><br>And Flight + Airport Lounge Access should be an authorization, while hotel is a separate authorization, then two authorization groups should be created.<br><br>E.g.:<br><br>```json<br>[<br>  {<br>    "id": "PACKAGE",<br>    "totalAmount": {<br>      "currency": "USD",<br>      "value": 15000<br>    }<br>  },<br>  {<br>    "id": "INSURANCE",<br>    "totalAmount": {<br>      "currency": "USD",<br>      "value": 20000<br>    }<br>  }<br>]<br>```<br><br>**Constraints**: *Unique Items Required* |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "lineItems": [
    {
      "sku": "SKU-001",
      "title": "Product 1",
      "quantity": 1,
      "type": "PRODUCT",
      "unitPrice": {
        "currency": "USD",
        "value": 10000,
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
      "authorizationGroupId": "authorizationGroupId8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "taxLines": [],
  "subTotalPrice": {
    "currency": "USD",
    "value": 10000,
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
  "authorizationGroups": [
    {
      "id": "PACKAGE",
      "totalAmount": {
        "currency": "USD",
        "value": 15000,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "statementDescriptor": "Flight Package",
      "type": "PAYMENT",
      "externalSupplier": "externalSupplier8",
      "merchant": "merchant0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "INSURANCE",
      "totalAmount": {
        "currency": "USD",
        "value": 20000,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "statementDescriptor": "Travel Insurance",
      "merchant": "INSURANCE_PROVIDER",
      "type": "EXTERNAL",
      "externalSupplier": "externalSupplier8",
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

