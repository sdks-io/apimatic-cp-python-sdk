
# Related Refund

Contains the refund transaction that is being refunded.

*This model accepts additional fields of type Any.*

## Structure

`RelatedRefund`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `amount` | [`RefundTransactionAmount`](../../doc/models/refund-transaction-amount.md) | Required | Amount that was attempted. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
  "amount": {
    "value": 1000,
    "currency": "USD",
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

