
# Authorize Order by Id Post 201 Response

Response containing the authorized payment transactions and all newly created transactions.

*This model accepts additional fields of type Any.*

## Structure

`AuthorizeOrderByIdPost201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorized_payment_transactions` | [`List[PaymentTransaction]`](../../doc/models/payment-transaction.md) | Required | A list of only the authorized payment transactions.<br><br>This field is now deprecated. All the payment transactions are contained in the `allCreatedTransactions` list,<br>along with other types of transactions as well. |
| `all_created_transactions` | List[[PaymentTransaction](../../doc/models/payment-transaction.md) \| [RefundTransaction](../../doc/models/refund-transaction.md) \| [ExternalTransaction](../../doc/models/external-transaction.md)] | Required | A transfer of funds from one party to another.<br><br>Available types of transactions are:<br><br>- Payment<br>- Refund<br>- External |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "authorizedPaymentTransactions": [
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
  "allCreatedTransactions": [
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

