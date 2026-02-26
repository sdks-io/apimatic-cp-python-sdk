
# Order Status Type

Status of the order.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ACTIVE</td>
      <td>Order is currently active and is pending payment.</td>
    </tr>
    <tr>
      <td>CANCELED</td>
      <td>Order has been canceled. See `reason` for why order has been canceled.</td>
    </tr>
    <tr>
      <td>PAID</td>
      <td>Order has been fully paid for by the buyer. There are now transactions associated with the order.</td>
    </tr>
    <tr>
      <td>FULFILLED</td>
      <td>Order has been fulfilled by the merchant.</td>
    </tr>
    <tr>
      <td>COMPLETED</td>
      <td>Order has been marked as complete and all transactions have been captured.</td>
    </tr>
  </tbody>
</table>


## Enumeration

`OrderStatusType`

## Fields

| Name |
|  --- |
| `ACTIVE` |
| `CANCELED` |
| `PAID` |
| `FULFILLED` |
| `COMPLETED` |

## Example

```
ACTIVE
```

