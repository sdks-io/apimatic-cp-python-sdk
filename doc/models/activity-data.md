
# Activity Data

Activity that is being purchased, such as tickets to an event.

*This model accepts additional fields of type Any.*

## Structure

`ActivityData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | `str` | Optional | Language (ISO 639-1) code of the language that the activity will be in.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[a-z]{2}$` |
| `activity_type` | `str` | Optional | Type of activity.<br><br>Options are:<br><br>- comedy<br>- concert<br>- sports<br>- theater |
| `location` | [`Location`](../../doc/models/location.md) | Optional | Details about a particular location. |
| `supplier_name` | `str` | Optional | Name of company supplying this activity. |
| `start_time` | `datetime` | Required | Planned start time of the activity. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "language": "en",
  "activityType": "Theater",
  "supplierName": "ACME",
  "startTime": "11/15/2024 11:13:14",
  "location": {
    "country": "country8",
    "name": "name4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

