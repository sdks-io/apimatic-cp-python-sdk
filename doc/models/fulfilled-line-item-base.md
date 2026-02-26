
# Fulfilled Line Item Base

*This model accepts additional fields of type Any.*

## Structure

`FulfilledLineItemBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fulfillment_status` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. |
| `fulfilled_price` | [`Amount`](../../doc/models/amount.md) | Optional | Conditional property that should be sent if `fulfillmentStatus` is `PARTIAL`.<br><br>`fulfilledPrice` must be less than or equal to original `price`. |
| `title` | `str` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `mtype` | [`Type5`](../../doc/models/type-5.md) | Required | The type of line item.<br><br>Note that while in [Create Order](#tag/Orders/operation/create-order), there are<br>additional fields with certain types of line items, on fulfillment -- as this data is<br>already known from [Create Order](#tag/Orders/operation/create-order), it is unnecessary.<br><br>Anything other than a `Discount`, just requires the level of details of a normal `Product` type.<br><br><table><br>  <thead><br>    <tr><br>      <th>Line Item Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ACTIVITY</td><br>      <td>Activities, such as tours, museum tickets, etc.</td><br>    </tr><br>    <tr><br>      <td>AIRLINE_ANCILLARY</td><br>      <td>Ancillary services offered by airlines, such as baggage fees, seat upgrades, etc.</td><br>    </tr><br>    <tr><br>      <td>AIRLINE_FARE</td><br>      <td>Fares for a flight.</td><br>    </tr><br>    <tr><br>      <td>AUTO_RENTAL</td><br>      <td>Auto rental</td><br>    </tr><br>    <tr><br>      <td>BUNDLE</td><br>      <td>A collection of line items and products have been packaged together into a single unit.</td><br>    </tr><br>    <tr><br>      <td>DISCOUNT</td><br>      <td>Discount</td><br>    </tr><br>    <tr><br>      <td>LODGING_RESERVATION</td><br>      <td>Bookings of a room at a hotel, hostel, etc.</td><br>    </tr><br>    <tr><br>      <td>PRODUCT</td><br>      <td>Product is a catch-all for any other line item type not listed here.</td><br>    </tr><br>  </tbody><br></table><br> |
| `authorization_group_id` | `str` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "fulfillmentStatus": "PARTIAL",
  "title": "Flight & Hotel Package",
  "type": "PRODUCT",
  "authorizationGroupId": "PACKAGE",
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

