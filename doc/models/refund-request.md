
# Refund Request

Contains the refund request object.

*This model accepts additional fields of type Any.*

## Structure

`RefundRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | Unique identifier for this refund action. |
| `reason` | [`RefundReason`](../../doc/models/refund-reason.md) | Optional | Optional merchant-defined reason for the refund. |
| `refund_type` | [`RefundType`](../../doc/models/refund-type.md) | Required | Type of refund to do, either partial or full. The actual refund however can be for any amount regardless of this type.<br>The reason being that there may be fees so the refund can be full even though some amount is kept. |
| `amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Amount to refund.<br><br>- The currency must be the same as the one used to pay.<br>- The value must be equal to or smaller than the total paid amount minus the already refunded amount. |
| `authorization_groups` | [`List[AuthorizationGroup]`](../../doc/models/authorization-group.md) | Optional | A means of grouping line items together into separate authorizations for Aggregate Payments. |
| `channel` | `str` | Optional | Merchant configured channels, must be 1-5 alpha-characters.<br><br>Typical examples include:<br><br>- IBE - Internet Booking Engine<br>- CC - Customer Care<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `5`, *Pattern*: `^[A-Z]{1,5}$` |
| `note` | `str` | Optional | Optional note to be added to the transaction. |
| `custom` | `Dict[str, Any]` | Optional | Custom data to send as part of the refund request. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "14067fc6-f03b-4436-ac5b-46ac5a3d4207",
  "refundType": "FULL",
  "amount": {
    "value": 1000,
    "currency": "EUR",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "authorizationGroups": [
    {
      "id": "INSURANCE",
      "totalAmount": {
        "value": 1000,
        "currency": "EUR",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "channel": "MMB",
  "note": "This is a note about the refund.",
  "custom": {
    "property1": {
      "property2": "value"
    }
  },
  "reason": {
    "code": "code2",
    "description": "description4",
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

