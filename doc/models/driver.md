
# Driver

Person who is put down as a driver for an auto rental.

*This model accepts additional fields of type Any.*

## Structure

`Driver`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `given_name` | `str` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `str` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

