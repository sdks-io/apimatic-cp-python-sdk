
# Note Request

Request object for creating a note.

*This model accepts additional fields of type Any.*

## Structure

`NoteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entity_id` | `str` | Required | Unique identifier of whatever ID we decide to use. |
| `entity_type` | `str` | Required | Type of the ID that's connected to the note. |
| `text` | `str` | Required | The text of the note. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "entityId": "ord_1234567890",
  "entityType": "TRANSACTION_EVENT",
  "text": "This is a note about the transaction.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

