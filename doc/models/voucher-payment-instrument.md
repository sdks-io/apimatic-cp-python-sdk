
# Voucher Payment Instrument

A payment instrument used for voucher-based transactions.

*This model accepts additional fields of type Any.*

## Structure

`VoucherPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `id` | `str` | Required | **Constraints**: *Maximum Length*: `50` |
| `merchant_order_reference` | `str` | Optional | Reference for identifying an order in the merchant's system. This is mandatory for some issuers, such as SWAV.<br><br>**Constraints**: *Maximum Length*: `50` |
| `issuer` | `str` | Required, Constant | Issuer of the voucher<br><br>**Value**: `"SWAV_PAYMENT_GATEWAY"` |
| `number` | `str` | Optional | The type number of the voucher.<br><br>**Constraints**: *Maximum Length*: `50` |
| `mtype` | [`VoucherType`](../../doc/models/voucher-type.md) | Optional | Type of voucher |
| `owner` | [`Owner`](../../doc/models/owner.md) | Optional | - |
| `amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | The amount available on the voucher, at the latest transaction event. In a refund scenario, this is the amount that will be refunded to this voucher. |
| `created_at` | `datetime` | Optional | Date-time that asset was created. |
| `expires_at` | `datetime` | Optional | Date-time that asset is set to expire. |
| `custom` | `Dict[str, str]` | Optional | Custom data to attach as a pass through for the voucher.<br><br>**No sensative data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `is_valid` | `bool` | Optional | Indicates whether this voucher is currently valid and can be used for payment or refund operations.<br>This reflects the usability of the voucher at the time of the request considering issuer status,<br>activation, expiration and any other business rules. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "VOUCHER",
  "id": "vch_abc123def456",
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
  "isValid": true,
  "merchantOrderReference": "merchantOrderReference6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

