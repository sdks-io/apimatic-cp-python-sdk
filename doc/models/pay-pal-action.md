
# Pay Pal Action

An action that needs to be completed by the end-user.

*This model accepts additional fields of type Any.*

## Structure

`PayPalAction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_type` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. |
| `id` | `str` | Required | External identifier of the order in PayPal's system. |
| `url` | `str` | Required | Specifies the URL to redirect to. |
| `method` | `str` | Required | The HTTP method required to make the related call. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "actionType": "REDIRECT",
  "id": "5O8739334X",
  "url": "https://example.com/paypal-redirect",
  "method": "POST",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

