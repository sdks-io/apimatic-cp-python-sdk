
# Payment Methods Search Vouchers Post 200 Response

Available vouchers

*This model accepts additional fields of type Any.*

## Structure

`PaymentMethodsSearchVouchersPost200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vouchers` | [`List[VoucherPaymentInstrument]`](../../doc/models/voucher-payment-instrument.md) | Required | **Constraints**: *Unique Items Required* |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "vouchers": [
    {
      "method": "VOUCHER",
      "id": "vch_abc123def456",
      "merchantOrderReference": "PNR123",
      "issuer": "SWAV_PAYMENT_GATEWAY",
      "number": "1100000000000001",
      "type": "VTC",
      "owner": {
        "givenName": "Jane",
        "familyName": "Doe",
        "id": "id4",
        "loyaltyAccountId": "loyaltyAccountId4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "amount": {
        "currency": "USD",
        "value": 10000,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "createdAt": "2023-01-01T12:00:00Z",
      "expiresAt": "2025-01-01T12:00:00Z",
      "isValid": true,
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

