
# Order Canceled Reason

Reason that the order was canceled.

Will only be sent if order state is `CANCELED`.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ABANDONED</td>
      <td>Order has been abandoned. Time is out to complete payment. Please create a new order.</td>
    </tr>
    <tr>
      <td>FULFILLMENT_FAILURE</td>
      <td>Order was unable to be fulfilled by the merchant. All transactions have been canceled.</td>
    </tr>
    <tr>
      <td>FRAUD_REJECT</td>
      <td>Order was canceled due to the detection of fraud.</td>
    </tr>
    <tr>
      <td>MAXIMUM_NUMBER_OF_PAYMENT_ATTEMPTS_EXCEEDED</td>
      <td>Order was canceled because the maximum number of payment attempts has been exceeded on every possible payment method</td>
    </tr>
  </tbody>
</table>


## Enumeration

`OrderCanceledReason`

## Fields

| Name |
|  --- |
| `ABANDONED` |
| `FULFILLMENT_FAILURE` |
| `FRAUD_REJECT` |
| `MAXIMUM_NUMBER_OF_PAYMENT_ATTEMPTS_EXCEEDED` |

## Example

```
ABANDONED
```

