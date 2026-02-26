
# Complete Person Name

Full name of an individual.

*This model accepts additional fields of type Any.*

## Structure

`CompletePersonName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `given_name` | `str` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `str` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `middle_name` | `str` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. |
| `name_prefix` | `str` | Optional | The portion of a name's full form of address that precedes the name itself. |
| `name_suffix` | `str` | Optional | The portion of a name's full form of address that follows the name itself. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "middleName": "Francis",
  "namePrefix": "Mr.",
  "nameSuffix": "IV",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

