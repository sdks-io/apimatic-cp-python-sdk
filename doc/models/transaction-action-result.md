
# Transaction Action Result

Result of a single action performed in bulk.

*This model accepts additional fields of type Any.*

## Structure

`TransactionActionResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action` | [`TransactionAction`](../../doc/models/transaction-action.md) | Required | Represents an action to be performed on a transaction within a bulk operation.<br>Used to specify operations such as cancellation, capture, refund, closing, reconciliation, or post-authorization fraud check.<br>Each action is applied to a specific transaction and order, with an associated amount.<br>The 'type' property determines the nature of the action:<br><br>- CANCEL: Cancel the transaction.<br>- CAPTURE: Capture funds for the transaction.<br>- REFUND: Refund the transaction.<br>- CLOSE: Close the transaction.<br>- RECONCILIATION: Reconcile the transaction.<br>- POST_AUTH_FRAUD_CHECK: Perform a fraud check after authorization. |
| `status` | [`ActionResultStatus`](../../doc/models/action-result-status.md) | Required | Result of the action. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "action": {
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
  },
  "status": "SUCCEEDED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

