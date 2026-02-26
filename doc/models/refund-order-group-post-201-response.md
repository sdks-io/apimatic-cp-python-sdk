
# Refund Order Group Post 201 Response

Response containing the refunds created.

*This model accepts additional fields of type Any.*

## Structure

`RefundOrderGroupPost201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refunds` | [`List[RefundItem]`](../../doc/models/refund-item.md) | Required | - |
| `custom` | `Any` | Required | Custom data associated with the refund. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "refunds": [],
  "custom": {
    "customField": "customFieldValue"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

