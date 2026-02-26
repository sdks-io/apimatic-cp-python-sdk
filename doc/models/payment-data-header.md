
# Payment Data Header

Payment data header for EC token, RSA is not supported

*This model accepts additional fields of type Any.*

## Structure

`PaymentDataHeader`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `public_key_hash` | `str` | Required | Hash of the X.509 encoded public key bytes of the merchant’s certificate.<br><br>**Constraints**: *Minimum Length*: `1` |
| `ephemeral_public_key` | `str` | Required | X.509 encoded key bytes, Base64 encoded as a string.<br><br>**Constraints**: *Minimum Length*: `1` |
| `transaction_id` | `str` | Required | Transaction identifier, generated on the client device.<br><br>**Constraints**: *Minimum Length*: `1` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "publicKeyHash": "UJbYfNz7V3JxPPr513ktdJPLhD0mJo13V6XyUXcuyJc=",
  "ephemeralPublicKey": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHmpf/DsfnXuzaAW+uz7cKWPlU+sMqlOz12ApXHtcWbViR/P8AgudvJtHL1gb7y/TpHZfXxfknnAIT5zlC3SqBA==",
  "transactionId": "f69ad1faf5c79def970ef8bfed4cbbf6c95e69a4d2818eec813c99ce8a28d507",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

