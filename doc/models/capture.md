
# Capture

Contains the request object that is being sent on manual captures

*This model accepts additional fields of type Any.*

## Structure

`Capture`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capture_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `note` | `str` | Optional | Optional note to be added to the transaction. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "captureAmount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "note": "This is a note about the capture.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

