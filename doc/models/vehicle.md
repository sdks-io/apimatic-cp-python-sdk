
# Vehicle

A vehicle that is being rented from an automobile rental company.

*This model accepts additional fields of type Any.*

## Structure

`Vehicle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Required | - |
| `vehicle_type` | `str` | Optional | - |
| `manufacturer` | `str` | Optional | - |
| `model` | `str` | Optional | - |
| `num_doors` | `int` | Optional | Number of doors the vehicle has. |
| `passenger_capacity` | `int` | Optional | Number of passengers (excluding driver) that the vehicle can hold.<br><br>> Example: A four seat car can hold 3 passengers.<br><br>**Constraints**: `>= 0`, `<= 100` |
| `airconditioned` | `bool` | Optional | If vehicle has air conditioning. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

