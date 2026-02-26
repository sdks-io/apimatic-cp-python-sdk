
# Failover

*This model accepts additional fields of type Any.*

## Structure

`Failover`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processor_name` | `str` | Optional | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` |
| `mid` | `str` | Optional | Merchant Id (MID) used with the payment processor. |
| `failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "processorName": "Chase",
  "mid": "MERCHANT-ID-123",
  "failure": {
    "module": "PAYMENT_PROCESSOR",
    "category": "TRANSACTION_ERROR",
    "reason": "reason8",
    "description": "description4",
    "attemptedAmount": {
      "currency": "currency2",
      "value": 82,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

