
# Loyalty Account

Loyalty account information.

*This model accepts additional fields of type Any.*

## Structure

`LoyaltyAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `program` | `str` | Required | Name of the loyalty program. |
| `number` | `str` | Required | Unique loyalty number associated with an individual customer. |
| `tier` | `str` | Optional | Tier that customer has achieved in the program. |
| `joined` | `date` | Optional | Date that the program was joined by the customer. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "program": "Airline SkyKilometers",
  "number": "39455X23",
  "tier": "Lifetime Diamond",
  "joined": "2011-05-12",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

