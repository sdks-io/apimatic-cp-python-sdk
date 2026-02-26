
# Contact Data

Contains contact data for the cardholder.

*This model accepts additional fields of type Any.*

## Structure

`ContactData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `billing_address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. |
| `phone` | [`Phone`](../../doc/models/phone.md) | Required | Telephone number. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "billingAddress": {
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

