
# Breadcrumb

*This model accepts additional fields of type Any.*

## Structure

`Breadcrumb`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `str` | Required | Title of the breadcrumb item. |
| `status` | [`Status`](../../doc/models/status.md) | Required | Status of this breadcrumb item, so we can show it properly.<br><br>Options:<br><br>- `DONE`: Buyer has already completed this step.<br>- `IN_PROGRESS`: Buyer is currently on this step.<br>- `PENDING`: Buyer has yet to get to this step, it is in the future. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Payment",
  "status": "IN_PROGRESS",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

