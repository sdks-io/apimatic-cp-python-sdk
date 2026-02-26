
# Authorization

Contains the authorization request object.

*This model accepts additional fields of type Any.*

## Structure

`Authorization`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_instrument` | [CardPaymentInstrument](../../doc/models/card-payment-instrument.md) \| [ApplePayPaymentInstrument](../../doc/models/apple-pay-payment-instrument.md) \| [PayPalPaymentInstrument](../../doc/models/pay-pal-payment-instrument.md) \| [VoucherPaymentInstrument](../../doc/models/voucher-payment-instrument.md) \| [WalletPaymentInstrument](../../doc/models/wallet-payment-instrument.md) \| [UpliftPaymentInstrument](../../doc/models/uplift-payment-instrument.md) | Required | The payment instrument to be used for the authorization. |
| `amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Amount to be authorized related to the order, if it's null, the order's total amount will be authorized, if it's bigger than the order's total amount, no authorization will happen |
| `has_accepted_terms_and_conditions` | `bool` | Required | Whether the Terms and Conditions have been accepted.<br>Before the order can transition to a PAID state, the terms and conditions must be accepted.<br>Each payment can mark itself as accepting those terms, but if the payments weren't marked so,<br>an additional call to this `confirm-payments` operation in `Orders` would be required after all the payments have been made.<br>The first payment to accept the terms and conditions accepts it for all further payments for the same order.<br>Further requests to accept the terms and conditions do nothing. |
| `custom` | `Dict[str, str]` | Optional | Custom data to attach to the authorization for tracking and analytical reasons by a merchant.<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentInstrument": {
    "method": "CARD",
    "card": {
      "token": "ctk_1234567890123456jhdg35",
      "scheme": "VISA",
      "cardholderFullName": "Jane Doe",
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
  "amount": {
    "currency": "USD",
    "value": 1000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "hasAcceptedTermsAndConditions": true,
  "custom": {
    "property1": "value1"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

