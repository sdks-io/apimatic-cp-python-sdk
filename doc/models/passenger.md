
# Passenger

Passenger that is traveling.

*This model accepts additional fields of type Any.*

## Structure

`Passenger`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `given_name` | `str` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `str` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `middle_name` | `str` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. |
| `name_prefix` | `str` | Optional | The portion of a name's full form of address that precedes the name itself. |
| `name_suffix` | `str` | Optional | The portion of a name's full form of address that follows the name itself. |
| `date_of_birth` | `date` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD |
| `gender` | [`Gender`](../../doc/models/gender.md) | Optional | Genders for individuals |
| `email` | `str` | Optional | User email address |
| `phone` | [`Phone`](../../doc/models/phone.md) | Optional | Telephone number. |
| `id` | `str` | Required | Identifier for passenger that is unique within this order.<br>This identifier should be used for any reference to this passenger elsewhere,<br>such as fares or ancillaries in the price summary.<br><br>How this identifier is generated is up to the merchant, as long as it is unique within the order. |
| `mtype` | `str` | Required | Passenger type code (PTC). IATA PTC values are 3-letter alphabetical. Example: ADT, SRC, CNN, INS.<br><br>Commonly used codes include (but definitely not limited to):<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant without a seat<br>- `INS`: Infant with a seat<br>- `SRC`: Senior Citizen<br><br>However, several carriers use non-standard codes that can be up to 5 alphanumeric characters.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `6` |
| `documents` | [`List[IdentifyingDocument]`](../../doc/models/identifying-document.md) | Optional | **Constraints**: *Unique Items Required* |
| `loyalty_account` | [`LoyaltyAccount`](../../doc/models/loyalty-account.md) | Optional | Loyalty account information. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "middleName": "Francis",
  "namePrefix": "Mr.",
  "nameSuffix": "IV",
  "dateOfBirth": "1970-01-01",
  "gender": "FEMALE",
  "email": "john.smith@example.com",
  "id": "7d71c9eb-723f-4f30-8da8-54374bd01b00",
  "type": "ADT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

