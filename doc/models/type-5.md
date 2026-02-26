
# Type 5

The type of line item.

Note that while in [Create Order](#tag/Orders/operation/create-order), there are
additional fields with certain types of line items, on fulfillment -- as this data is
already known from [Create Order](#tag/Orders/operation/create-order), it is unnecessary.

Anything other than a `Discount`, just requires the level of details of a normal `Product` type.

<table>
  <thead>
    <tr>
      <th>Line Item Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ACTIVITY</td>
      <td>Activities, such as tours, museum tickets, etc.</td>
    </tr>
    <tr>
      <td>AIRLINE_ANCILLARY</td>
      <td>Ancillary services offered by airlines, such as baggage fees, seat upgrades, etc.</td>
    </tr>
    <tr>
      <td>AIRLINE_FARE</td>
      <td>Fares for a flight.</td>
    </tr>
    <tr>
      <td>AUTO_RENTAL</td>
      <td>Auto rental</td>
    </tr>
    <tr>
      <td>BUNDLE</td>
      <td>A collection of line items and products have been packaged together into a single unit.</td>
    </tr>
    <tr>
      <td>DISCOUNT</td>
      <td>Discount</td>
    </tr>
    <tr>
      <td>LODGING_RESERVATION</td>
      <td>Bookings of a room at a hotel, hostel, etc.</td>
    </tr>
    <tr>
      <td>PRODUCT</td>
      <td>Product is a catch-all for any other line item type not listed here.</td>
    </tr>
  </tbody>
</table>


## Enumeration

`Type5`

## Fields

| Name |
|  --- |
| `ACTIVITY` |
| `AIRLINE_ANCILLARY` |
| `AIRLINE_FARE` |
| `AUTO_RENTAL` |
| `BUNDLE` |
| `DISCOUNT` |
| `LODGING_RESERVATION` |
| `PRODUCT` |

## Example

```
PRODUCT
```

