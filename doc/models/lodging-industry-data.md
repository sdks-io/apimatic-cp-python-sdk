
# Lodging Industry Data

Lodging industry data for the order.

*This model accepts additional fields of type Any.*

## Structure

`LodgingIndustryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `booking_reference` | `str` | Required | Reference number for the booking<br><br>**Constraints**: *Minimum Length*: `1` |
| `group_name` | `str` | Optional | Name of the lodging group |
| `group_code` | `str` | Optional | Code of the lodging group |
| `brand_name` | `str` | Optional | Name of the lodging brand |
| `brand_code` | `str` | Optional | Code of the lodging brand |
| `check_in_date` | `date` | Required | The date of check-in. |
| `check_out_date` | `date` | Required | The date of check-out. |
| `number_of_guests` | `int` | Optional | Number of guests staying at the lodging |
| `guests` | [`List[PersonName]`](../../doc/models/person-name.md) | Required | **Constraints**: *Minimum Items*: `1` |
| `property` | [`Property`](../../doc/models/property.md) | Required | Details of the property where the lodging is located |
| `customer_service_phone` | [`Phone`](../../doc/models/phone.md) | Optional | Phone number for customer service at the lodging |
| `fire_safety_indicator` | `bool` | Optional | Defines if the facility conforms to the Hotel and Motel Fire Safety Act of 1990 or similar legislation |
| `rooms` | [`List[Room]`](../../doc/models/room.md) | Required | **Constraints**: *Minimum Items*: `1` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "bookingReference": "REF001",
  "groupName": "Hilton Worldwide",
  "groupCode": "HH",
  "brandName": "Hilton Hotels & Resorts",
  "brandCode": "HI",
  "checkInDate": "2024-11-15",
  "checkOutDate": "2024-11-16",
  "numberOfGuests": 2,
  "guests": [
    {
      "givenName": "John",
      "familyName": "Smith",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "property": {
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
    "email": "email8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "fireSafetyIndicator": true,
  "rooms": [
    {
      "id": "HH-1234",
      "roomType": "DELUXE",
      "bedType": "KING",
      "description": "Deluxe room with king bed",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

