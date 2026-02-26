
# Payments V1 Schemes Response

*This model accepts additional fields of type Any.*

## Structure

`PaymentsV1SchemesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card_schemes` | [`List[CardScheme]`](../../doc/models/card-scheme.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cardSchemes": [
    "VISA",
    "UATP"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

