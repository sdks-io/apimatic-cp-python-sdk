
# Provider

Provider that performed the fraud assessment.

*This model accepts additional fields of type Any.*

## Structure

`Provider`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the fraud provider. |
| `external_id` | `str` | Optional | Provider's identifier for the fraud assessment. |
| `external_status` | `str` | Optional | Provider's status for the fraud assessment. |
| `external_code` | `str` | Optional | Provider's response code for the fraud assessment. |
| `external_description` | `str` | Optional | Details provided by the provider about the result. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Accertify",
  "externalId": "eaaa71e4-b174-4b54-922e-88470954c7c2",
  "externalStatus": "PASSED",
  "externalCode": "0202",
  "externalDescription": "Details about success",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

