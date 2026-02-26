
# Order Transactions

List of transactions associated with an order.

*This model accepts additional fields of type Any.*

## Structure

`OrderTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactions` | List[[PaymentTransaction](../../doc/models/payment-transaction.md) \| [RefundTransaction](../../doc/models/refund-transaction.md) \| [ExternalTransaction](../../doc/models/external-transaction.md)] \| None | Optional | A transfer of funds from one party to another.<br><br>Available types of transactions are:<br><br>- Payment<br>- Refund<br>- External |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
    },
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
    },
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

