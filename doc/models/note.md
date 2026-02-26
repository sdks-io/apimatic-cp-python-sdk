
# Note

Represents a note associated with a specific entity, such as a transaction or order.

*This model accepts additional fields of type Any.*

## Structure

`Note`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the note. |
| `entity_type` | `str` | Required | Type of the entity associated with the note, such as "PAYMENT_EVENT" or "ORDER". |
| `entity_id` | `str` | Required | Unique identifier of the entity associated with the note, such as an order or transaction. |
| `text` | `str` | Required | The text content of the note. |
| `created_at` | `datetime` | Required | The date and time when the note was created. |
| `created_by` | `str` | Required | Identifier of the user or system that created the note. |
| `action_type` | `str` | Optional | Type of action associated with the note, such as "CREATE", "UPDATE", or "DELETE". |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "not_s5raFzPCU3yqlVJiTcI7FN",
  "entityType": "PAYMENT_EVENT",
  "entityId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "text": "This is a note about the transaction.",
  "createdAt": "02/03/2023 12:22:22",
  "createdBy": "abiodun.alugbin@cellpointmobile.com",
  "actionType": "Cancel",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

