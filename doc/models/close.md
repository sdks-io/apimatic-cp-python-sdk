
# Close

Contains the closure request object.

*This model accepts additional fields of type Any.*

## Structure

`Close`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `str` | Optional | Note to be added to the transaction. |
| `custom` | `Dict[str, str]` | Optional | Custom data to attach to the closure request for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "note": "This is a note about the closure.",
  "custom": {
    "property1": "value1"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

