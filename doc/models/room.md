
# Room

Details of a room

*This model accepts additional fields of type Any.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the room |
| `room_type` | `str` | Required | Type of room |
| `bed_type` | `str` | Required | Type of bed in the room |
| `description` | `str` | Required | Description of the room |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "HH-1234",
  "roomType": "DELUXE",
  "bedType": "KING",
  "description": "Deluxe room with king bed",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

