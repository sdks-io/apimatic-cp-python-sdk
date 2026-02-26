
# Cancelled Payment Transactions

List of cancelled payment transactions.

*This model accepts additional fields of type Any.*

## Structure

`CancelledPaymentTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cancelled_payment_transactions` | [`List[PaymentTransaction]`](../../doc/models/payment-transaction.md) | Required | **Constraints**: *Minimum Items*: `1` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cancelledPaymentTransactions": [
    {
      "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
      "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
      "type": "PAYMENT",
      "createdAt": "08/24/2019 14:15:22",
      "status": "AUTHORIZED",
      "authorizedAt": "08/24/2019 14:15:22",
      "capturedAt": "08/24/2019 14:15:22",
      "canceledAt": "08/24/2019 14:15:22",
      "hasFailedOver": true,
      "paymentInstrument": {
        "method": "CARD",
        "card": {
          "token": "ctk_abc123def4567637823727",
          "scheme": "VISA",
          "cardholderFullName": "John Doe",
          "maskedNumber": "************1111",
          "displayName": "Visa 1111",
          "fundingType": "CREDIT",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "billingAddress": {
          "streetAddress1": "123 Main Street",
          "locality": "San Francisco",
          "region": "CA",
          "postalCode": "94107",
          "country": "US",
          "streetAddress2": "streetAddress26",
          "officeBoxNumber": "officeBoxNumber6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "phone": {
          "phoneCountryCode": "+1",
          "phoneNumber": "5555555555",
          "isPhoneVerified": false,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "authorizationGroupId": "INSURANCE",
      "addressVerificationStatus": "MATCH",
      "securityCodeStatus": "MATCH",
      "failure": {
        "module": "PAYMENT_PROCESSOR",
        "category": "TRANSACTION_ERROR",
        "reason": "reason8",
        "description": "description4",
        "attemptedAmount": {
          "currency": "currency2",
          "value": 82,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "paymentProcessor": {
        "name": "name8",
        "mid": "mid8",
        "externalTransactionId": "externalTransactionId8",
        "authorizationCode": "authorizationCode4",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

