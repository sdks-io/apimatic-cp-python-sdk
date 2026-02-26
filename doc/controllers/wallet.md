# Wallet

Manage Digital wallet tokens

```python
wallet_api = client.wallet
```

## Class Name

`WalletApi`


# Wallet-Store-Original-Token

Store original wallet token

```python
def wallet_store_original_token(self,
                               order_id,
                               body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | The order to store the wallet token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`SaveWalletPaymentTokenRequest`](../../doc/models/save-wallet-payment-token-request.md) | Body, Optional | Request body containing the wallet token details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`WalletTokenizedToken`](../../doc/models/wallet-tokenized-token.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

body = SaveWalletPaymentTokenRequest(
    wallet_type=WalletType.APPLE_PAY,
    token=jsonpickle.decode('{"version":"EC_v1","data":"base64_encoded_payment_data","signature":"base64_encoded_signature","header":{"ephemeralPublicKey":"base64_encoded_public_key","publicKeyHash":"base64_encoded_hash","transactionId":"a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"}}')
)

result = wallet_api.wallet_store_original_token(
    order_id,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "token": "ctk_abc123kljasds98ds1KJD7",
  "expiresAt": "2027-08-24T14:15:22Z",
  "displayName": "Visa 4242"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

