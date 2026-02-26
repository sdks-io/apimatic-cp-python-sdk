
# Property

Details of the property where the lodging is located

*This model accepts additional fields of type Any.*

## Structure

`Property`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the property |
| `code` | `str` | Required | Code of the property |
| `address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | Address of the property |
| `email` | `str` | Optional | Email of the property |
| `phone` | [`Phone`](../../doc/models/phone.md) | Required | Phone number of the property |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Hilton San Francisco Union Square",
  "code": "HSFUS",
  "address": {
    "streetAddress1": "1600 Amphitheatre Pkwy",
    "streetAddress2": "Apt 200",
    "officeBoxNumber": "P.O. Box 37",
    "locality": "Mountain View",
    "region": "CA",
    "postalCode": "94043",
    "country": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "phone": {
    "phoneNumber": "1234567890",
    "isPhoneVerified": false,
    "phoneCountryCode": "+1767",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "email": "email4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

