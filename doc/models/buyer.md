
# Buyer

Buyer information.

*This model accepts additional fields of type Any.*

## Structure

`Buyer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | [`CompletePersonName`](../../doc/models/complete-person-name.md) | Optional | Full name of an individual. |
| `is_guest` | `bool` | Required | If the buyer is using a guest account. If `true`, then `account` should not be passed. `account` *must* be passed if this is `false`. |
| `account` | [`Account`](../../doc/models/account.md) | Optional | Account information for the buyer. |
| `merchant_customer_id` | `str` | Required | Identifier of the customer in the merchant's system. |
| `locale` | `str` | Optional | Buyer's set locale.<br><br>A combined string using a combination of standards for a language description - the ISO 639-1 standard<br>and a locale description - the ISO 3166 standard, which together make up the BCP-47 standard.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `5`, *Pattern*: `^[A-Za-z]{2}(-[A-Za-z]{2})?$` |
| `country` | `str` | Optional | Country of residence set by Buyer.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "isGuest": false,
  "merchantCustomerId": "A012345678",
  "locale": "en-GB",
  "country": "US",
  "name": {
    "givenName": "givenName4",
    "familyName": "familyName8",
    "middleName": "middleName8",
    "namePrefix": "namePrefix2",
    "nameSuffix": "nameSuffix0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "account": {
    "username": "username0",
    "emailAddress": "emailAddress0",
    "accountType": "INDIVIDUAL",
    "accountStatus": "SUSPENDED",
    "accountLevel": "accountLevel2",
    "dateOfBirth": "2016-03-13",
    "gender": "OTHER",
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

