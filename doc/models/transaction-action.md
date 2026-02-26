
# Transaction Action

Represents an action to be performed on a transaction within a bulk operation.
Used to specify operations such as cancellation, capture, refund, closing, reconciliation, or post-authorization fraud check.
Each action is applied to a specific transaction and order, with an associated amount.
The 'type' property determines the nature of the action:

- CANCEL: Cancel the transaction.
- CAPTURE: Capture funds for the transaction.
- REFUND: Refund the transaction.
- CLOSE: Close the transaction.
- RECONCILIATION: Reconcile the transaction.
- POST_AUTH_FRAUD_CHECK: Perform a fraud check after authorization.

*This model accepts additional fields of type Any.*

## Structure

`TransactionAction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_id` | `str` | Required | - |
| `order_id` | `str` | Required | - |
| `amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `mtype` | [`Type4`](../../doc/models/type-4.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "transactionId": "123456",
  "orderId": "123456",
  "amount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "type": "CANCEL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

