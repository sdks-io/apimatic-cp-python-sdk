
# Order Status

Status on the order level.

*This model accepts additional fields of type Any.*

## Structure

`OrderStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`OrderStatusType`](../../doc/models/order-status-type.md) | Required | Status of the order.<br><br><table><br>  <thead><br>    <tr><br>      <th>Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ACTIVE</td><br>      <td>Order is currently active and is pending payment.</td><br>    </tr><br>    <tr><br>      <td>CANCELED</td><br>      <td>Order has been canceled. See `reason` for why order has been canceled.</td><br>    </tr><br>    <tr><br>      <td>PAID</td><br>      <td>Order has been fully paid for by the buyer. There are now transactions associated with the order.</td><br>    </tr><br>    <tr><br>      <td>FULFILLED</td><br>      <td>Order has been fulfilled by the merchant.</td><br>    </tr><br>    <tr><br>      <td>COMPLETED</td><br>      <td>Order has been marked as complete and all transactions have been captured.</td><br>    </tr><br>  </tbody><br></table><br> |
| `reason` | [`OrderCanceledReason`](../../doc/models/order-canceled-reason.md) | Optional | Reason that the order was canceled.<br><br>Will only be sent if order state is `CANCELED`.<br><br><table><br>  <thead><br>    <tr><br>      <th>Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ABANDONED</td><br>      <td>Order has been abandoned. Time is out to complete payment. Please create a new order.</td><br>    </tr><br>    <tr><br>      <td>FULFILLMENT_FAILURE</td><br>      <td>Order was unable to be fulfilled by the merchant. All transactions have been canceled.</td><br>    </tr><br>    <tr><br>      <td>FRAUD_REJECT</td><br>      <td>Order was canceled due to the detection of fraud.</td><br>    </tr><br>    <tr><br>      <td>MAXIMUM_NUMBER_OF_PAYMENT_ATTEMPTS_EXCEEDED</td><br>      <td>Order was canceled because the maximum number of payment attempts has been exceeded on every possible payment method</td><br>    </tr><br>  </tbody><br></table><br> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ACTIVE",
  "reason": "ABANDONED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

