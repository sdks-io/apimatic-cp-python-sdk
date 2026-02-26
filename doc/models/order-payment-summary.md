
# Order Payment Summary

Summary of an order and all associated transactions.

*This model accepts additional fields of type Any.*

## Structure

`OrderPaymentSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`OrderCore`](../../doc/models/order-core.md) | Optional | - |
| `transactions` | List[[PaymentTransaction](../../doc/models/payment-transaction.md) \| [RefundTransaction](../../doc/models/refund-transaction.md) \| [ExternalTransaction](../../doc/models/external-transaction.md)] \| None | Optional | A transfer of funds from one party to another.<br><br>Available types of transactions are:<br><br>- Payment<br>- Refund<br>- External |
| `authorization_groups` | [`List[AuthorizationGroup1]`](../../doc/models/authorization-group-1.md) | Optional | A means of grouping line items together into separate authorizations. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "order": {
    "id": "ord_z9y8x7w6v5u4t3s2r1q0p9",
    "status": {
      "type": "ACTIVE",
      "state": "PENDING",
      "reason": "FULFILLMENT_FAILURE",
      "description": "The order failed to be fulfilled."
    },
    "merchantOrderReference": "PNR01",
    "hasAcceptedTermsAndConditions": false,
    "orderGroupId": "orderGroupId4",
    "createdAt": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "authorizationGroups": [
    {
      "id": "PACKAGE",
      "totalAmount": {
        "currency": "NZD",
        "value": 1500,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "transactions": [
        "pay_a1b2c3d4e5f6g7h8i9j0k1"
      ],
      "skus": [
        "SKU-001"
      ],
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "transactions": [
    {
      "type": "PAYMENT",
      "id": "id2",
      "orderId": "orderId0",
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
      "createdAt": "2016-03-13T12:52:32.123Z",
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
      "status": "CLOSED",
      "authorizedAt": "2016-03-13T12:52:32.123Z",
      "paymentInstrument": {
        "method": "CARD",
        "card": {
          "token": "token0",
          "scheme": {
            "key1": "val1",
            "key2": "val2"
          },
          "cardholderFullName": "cardholderFullName6",
          "maskedNumber": "maskedNumber8",
          "displayName": "displayName6",
          "fundingType": "CREDIT",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "billingAddress": {
          "streetAddress1": "streetAddress16",
          "streetAddress2": "streetAddress26",
          "officeBoxNumber": "officeBoxNumber6",
          "locality": "locality8",
          "region": "region8",
          "postalCode": "postalCode6",
          "country": "country6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "phone": {
          "phoneNumber": "phoneNumber0",
          "isPhoneVerified": false,
          "phoneCountryCode": "phoneCountryCode8",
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

