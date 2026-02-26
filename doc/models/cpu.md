
# Cpu

Get type of CPU architecture from user-agent string.

*This model accepts additional fields of type Any.*

## Structure

`Cpu`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `architecture` | `str` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "architecture": "ARM",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

