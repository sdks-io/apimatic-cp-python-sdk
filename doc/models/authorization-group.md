
# Authorization Group

A means of grouping line items together into separate authorizations for Aggregate Payments.

*This model accepts additional fields of type Any.*

## Structure

`AuthorizationGroup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique id within the order for the authorization group.<br>If an authorization group exists, all line items must correspond to an appropriate authorization group. |
| `total_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total amount of authorization. Should match the total when adding all line items with authorization group identifier. |
| `external_supplier` | `str` | Optional | Should only be specified for payments handled by an external supplier.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "PACKAGE",
  "totalAmount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "externalSupplier": "AIG",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

