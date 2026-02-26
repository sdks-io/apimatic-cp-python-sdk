
# Auto Rental Industry Data

Auto rental data for the order.

*This model accepts additional fields of type Any.*

## Structure

`AutoRentalIndustryData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `booking_reference` | `str` | Required | The booking reference number for the rental.<br><br>**Constraints**: *Minimum Length*: `1` |
| `vehicle` | [`Vehicle`](../../doc/models/vehicle.md) | Required | A vehicle that is being rented from an automobile rental company. |
| `is_similar_model_allowed` | `bool` | Required | If the rental company allows a similar model to be rented if the requested model is not available. |
| `unlimited_miles` | `bool` | Required | If the rental company allows unlimited miles. |
| `drivers` | [`List[Driver]`](../../doc/models/driver.md) | Required | The drivers of the vehicle.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `company_name` | `str` | Required | The name of the rental company. |
| `pickup_time` | `datetime` | Required | The date and time to pickup the vehicle. |
| `return_time` | `datetime` | Required | The date and time the vehicle must be returned before. |
| `pickup_location` | [`RentalLocation`](../../doc/models/rental-location.md) | Required | Location of Rental company. |
| `return_location` | [`RentalLocation`](../../doc/models/rental-location.md) | Required | Location of Rental company. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "bookingReference": "REF001",
  "vehicle": {
    "description": "Standard-Sized SUV",
    "vehicleType": "SUV",
    "manufacturer": "Ford",
    "model": "Explorer",
    "numDoors": 5,
    "passengerCapacity": 5,
    "airconditioned": true,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "isSimilarModelAllowed": true,
  "unlimitedMiles": true,
  "drivers": [
    {
      "givenName": "John",
      "familyName": "Smith",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "companyName": "Rental Co.",
  "pickupTime": "11/15/2024 11:13:14",
  "returnTime": "11/15/2024 11:13:14",
  "pickupLocation": {
    "location": "Rental Co. ORD",
    "isAirport": true,
    "airportIataCode": "ORD",
    "streetAddress1": "123 Airways Road",
    "locality": "Chicago",
    "region": "IL",
    "postalCode": "60666",
    "country": "US",
    "streetAddress2": "streetAddress24",
    "officeBoxNumber": "officeBoxNumber8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "returnLocation": {
    "location": "Rental Co. ORD",
    "isAirport": true,
    "airportIataCode": "ORD",
    "streetAddress1": "123 Airways Road",
    "locality": "Chicago",
    "region": "IL",
    "postalCode": "60666",
    "country": "US",
    "streetAddress2": "streetAddress20",
    "officeBoxNumber": "officeBoxNumber2",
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

