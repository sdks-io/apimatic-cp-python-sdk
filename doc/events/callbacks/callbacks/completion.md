
# Completion

Called upon completion of the Hosted Payment Page (HPP).

Will send a server-to-server response with the ultimate result and information about the payments that happened.

## Headers

This event's request contains the following headers.

| Name |
|  --- |
| Content-Type |

## Payload Type

This event's request payload is of type [OrderPaymentSummary](../../../../doc/models/order-payment-summary.md).

## Payload Example

### Abandoned Order

```json
{
  "order": {
    "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
    "status": {
      "type": "CANCELED",
      "reason": "ABANDONED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "merchantOrderReference": "PNR01",
    "createdAt": "2019-08-24T14:15:22Z",
    "canceledAt": "2019-08-24T14:30:22Z",
    "totalPrice": {
      "value": 138900,
      "currency": "USD"
    },
    "links": {
      "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
    },
    "hasAcceptedTermsAndConditions": false,
    "orderGroupId": "orderGroupId4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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
  "authorizationGroups": [
    null,
    {
      "id": "id4",
      "totalAmount": {
        "currency": "currency4",
        "value": 180,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "transactions": [
        "transactions1",
        "transactions2",
        "transactions3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "totalAmount": {
        "currency": "currency4",
        "value": 180,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "transactions": [
        "transactions1",
        "transactions2",
        "transactions3"
      ],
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

### Paid Order

```json
{
  "order": {
    "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
    "status": {
      "type": "PAID",
      "reason": "ABANDONED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "merchantOrderReference": "PNR01",
    "createdAt": "2019-08-24T14:15:22Z",
    "paidAt": "2019-08-24T14:15:22Z",
    "totalPrice": {
      "value": 138900,
      "currency": "USD"
    },
    "paymentAmount": {
      "value": 138900,
      "currency": "USD"
    },
    "links": {
      "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
    },
    "hasAcceptedTermsAndConditions": false,
    "orderGroupId": "orderGroupId4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "transactions": [
    {
      "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
      "type": "PAYMENT",
      "status": "AUTHORIZED",
      "createdAt": "2019-08-24T14:15:22Z",
      "authorizedAt": "2019-08-24T14:15:22Z",
      "paymentProcessor": {
        "name": "Chase",
        "mid": "MERCHANT-ID-123",
        "externalTransactionId": "CHASEsID-5115-4fb0-aaeb-bd7d92ecbbc2",
        "authorizationCode": "123456",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "authorizedAmount": {
        "currency": "USD",
        "value": 138900
      },
      "paymentInstrument": {
        "method": "CARD",
        "phone": {
          "phoneCountryCode": "+1",
          "phoneNumber": "5551234567",
          "isPhoneVerified": false,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "card": {
          "token": "ctk_5gP3tCHQfavrPJkcvJT8KC",
          "scheme": "VISA",
          "cardholderFullName": "John Francis Smith",
          "maskedNumber": "************0492",
          "fundingType": "CREDIT",
          "country": "US",
          "issuingBank": "CITIBANK N.A.",
          "category": "CONSUMER",
          "level": "Infinite",
          "displayName": "displayName6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "billingAddress": {
          "streetAddress1": "1600 Amphitheatre Pkwy",
          "officeBoxNumber": "P.O. Box 37",
          "locality": "Mountain View",
          "region": "CA",
          "postalCode": "94043",
          "country": "US",
          "streetAddress2": "streetAddress26",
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
      "fraudAssessments": [
        {
          "type": "POST_AUTHORIZATION",
          "status": "ACCEPTED",
          "createdAt": "2019-08-24T14:15:22Z",
          "provider": {
            "name": "Accertify",
            "externalId": "ACCERTIFY_ID_ABC123",
            "externalStatus": "PASSED",
            "externalCode": "0202",
            "externalDescription": "OK"
          }
        }
      ],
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
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "authorizationGroups": [
    {
      "id": "id4",
      "totalAmount": {
        "currency": "currency4",
        "value": 180,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "transactions": [
        "transactions1",
        "transactions2",
        "transactions3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "totalAmount": {
        "currency": "currency4",
        "value": 180,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "transactions": [
        "transactions1",
        "transactions2",
        "transactions3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "totalAmount": {
        "currency": "currency4",
        "value": 180,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "externalSupplier": "externalSupplier8",
      "statementDescriptor": "statementDescriptor0",
      "merchant": "merchant0",
      "type": "PAYMENT",
      "transactions": [
        "transactions1",
        "transactions2",
        "transactions3"
      ],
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

## SDK Usage Example

```python
from flask import (
    Flask,
    Response,
    request,
)

from cellpointapi.events.callbacks.callbacks_handler import (
    CallbacksHandler,
)
from cellpointapi.events.unknown_event import (
    UnknownEvent,
)
from cellpointapi.models.order_payment_summary import (
    OrderPaymentSummary,
)
from cellpointapi.utilities.request_adapter import (
    to_core_request,
)

app = Flask(__name__)

@app.route("/callbacks", methods=[
    "POST",
])
def Callbacks() -> Response:
    # Step 1: Convert the incoming request using to_core_request (Django/Flask)
    #         or await to_core_request_async (FastAPI).
    core_req = to_core_request(request)

    # Step 2: Parse the request into a typed event.
    event = CallbacksHandler.parse_event(core_req)

    # Step 3: Pattern match for completion only.
    if isinstance(event, OrderPaymentSummary):
        print("completion received")
        # TODO: add handling logic
    elif isinstance(event, UnknownEvent):
        print("Unknown event")
        # TODO: add unknown event handling

    # Step 4: Return 200 OK to acknowledge receipt (adjust with other codes if needed).
    return Response(status=200)
```

## Accepted Server Responses

The server should responds with one of the following status codes:

| Status Code | Description |
|  --- | --- |
| 200 | Your server returns this code if it accepts the callback |
| 400 | Bad Request |

