
# Related Payment

Contains the payment transaction that is being refunded.

*This model accepts additional fields of type Any.*

## Structure

`RelatedPayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `amount` | [`PaymentTransactionRefundedAmount`](../../doc/models/payment-transaction-refunded-amount.md) | Required | Amount refunded from a captured transaction. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "pay_abc123kjhg76asdfgewjhg",
  "amount": {
    "currency": "USD",
    "value": 10000,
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

