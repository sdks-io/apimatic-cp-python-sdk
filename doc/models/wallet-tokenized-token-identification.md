
# Wallet Tokenized Token Identification

Card identification details.

*This model accepts additional fields of type Any.*

## Structure

`WalletTokenizedTokenIdentification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "scheme": "MASTERCARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

