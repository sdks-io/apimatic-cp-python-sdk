
# Payment Processor

Acquirer or Payment Service Provider (PSP) that processed the payment.

*This model accepts additional fields of type Any.*

## Structure

`PaymentProcessor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` |
| `mid` | `str` | Optional | Merchant Id (MID) used with the payment processor. |
| `external_transaction_id` | `str` | Optional | Transaction Identifer in the external payment processor's system. |
| `authorization_code` | `str` | Optional | Authorization code received from payment processor. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Chase",
  "mid": "MERCHANT-ID-123",
  "externalTransactionId": "CHASEsID-5115-4fb0-aaeb-bd7d92ecbbc2",
  "authorizationCode": "authorizationCode",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

