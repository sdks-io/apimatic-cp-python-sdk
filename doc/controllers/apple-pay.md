# Apple Pay

```python
apple_pay_api = client.apple_pay
```

## Class Name

`ApplePayApi`


# Apple-Pay-Store-Encrypted-Token

**This endpoint is deprecated.**

Stores an Apple Pay token for later use.

```python
def apple_pay_store_encrypted_token(self,
                                   order_id,
                                   idempotency_key=None,
                                   body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | The order to store the Apple Pay token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`SavePkPaymentTokenRequest`](../../doc/models/save-pk-payment-token-request.md) | Body, Optional | RequestBody containing the encrypted Apple Pay token. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AppleTokenizedToken`](../../doc/models/apple-tokenized-token.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = SavePkPaymentTokenRequest(
    merchant_id='MERCH123',
    pk_payment_token=PkPaymentToken(
        transaction_identifier='a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6',
        payment_method=PkPaymentMethod(
            network='Visa',
            mtype='debit'
        ),
        payment_data=PaymentData(
            data='ZGF0YQ==',
            signature='c2lnbmF0dXJl',
            header=PaymentDataHeader(
                public_key_hash='aGFzaA==',
                ephemeral_public_key='cHVibGljX2tleQ==',
                transaction_id='a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6'
            )
        )
    )
)

result = apple_pay_api.apple_pay_store_encrypted_token(
    order_id,
    idempotency_key=idempotency_key,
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
  "displayName": "Visa 4242",
  "orderId": "ord_abc123kljasds98ds1KJD7",
  "scheme": "MASTERCARD"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

