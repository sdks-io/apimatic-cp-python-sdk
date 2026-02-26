
# External Transaction

An External Transaction is one that is not processed by CellPoint,
but by an external third-party.

CellPoint takes no part in this transaction and is not responsible for the state.

This type of transaction is purely created as an indicator to our system and in our
reporting applications, that a transaction has happened externally.

For the purposes of checking if an order is fully paid for, we will count external
transactions towards the completion.

*This model accepts additional fields of type Any.*

## Structure

`ExternalTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `order_id` | `str` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `mtype` | [`Type2`](../../doc/models/type-2.md) | Required | Discriminator used to identify the type of transaction. |
| `failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. |
| `created_at` | `datetime` | Optional | When the transaction was created. |
| `payment_processor` | [`PaymentProcessor`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. |
| `supplier` | `str` | Required | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `100` |
| `external_type` | `str` | Required, Constant | **Value**: `"PROXY"` |
| `amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. |
| `payment_instrument` | [CardPaymentInstrument](../../doc/models/card-payment-instrument.md) \| [ApplePayPaymentInstrument](../../doc/models/apple-pay-payment-instrument.md) \| [PayPalPaymentInstrument](../../doc/models/pay-pal-payment-instrument.md) \| [VoucherPaymentInstrument](../../doc/models/voucher-payment-instrument.md) \| [WalletPaymentInstrument](../../doc/models/wallet-payment-instrument.md) \| [UpliftPaymentInstrument](../../doc/models/uplift-payment-instrument.md) | Required | The payment instrument that is being used in the transaction. |
| `authorization_group_id` | `str` | Optional | Authorization group ID that this transaction belongs to. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "type": "PAYMENT",
  "createdAt": "08/24/2019 14:15:22",
  "supplier": "AIG",
  "externalType": "PROXY",
  "amount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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
```

