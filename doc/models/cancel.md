
# Cancel

Contains the cancel request object.

*This model accepts additional fields of type Any.*

## Structure

`Cancel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | Unique identifier for this cancel action. |
| `cancel_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `note` | `str` | Optional | Optional note to be added to the transaction. |
| `custom` | `Dict[str, str]` | Optional | Custom data to attach to the cancel request for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "14067fc6-f03b-4436-ac5b-46ac5a3d4207",
  "note": "This is a note about the cancel.",
  "custom": {
    "property1": "value1"
  },
  "cancelAmount": {
    "currency": "currency4",
    "value": 114,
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

