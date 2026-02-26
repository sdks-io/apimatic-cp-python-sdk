
# Payment Methods for Order Get 200 Response

Available payment methods for the order.

*This model accepts additional fields of type Any.*

## Structure

`PaymentMethodsForOrderGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `available_payment_methods` | [`List[PaymentMethod]`](../../doc/models/payment-method.md) | Required | **Constraints**: *Unique Items Required* |
| `card_method_configuration` | [`CardConfig`](../../doc/models/card-config.md) | Optional | Credit/Debit Card Payment Method that involves a card number (PAN), expiry, and security code. |
| `apple_pay_method_configuration` | [`ApplePayConfig`](../../doc/models/apple-pay-config.md) | Optional | Configuration for Apple Pay. |
| `paypal_method_configuration` | [`PaypalConfig`](../../doc/models/paypal-config.md) | Optional | Configuration for PayPal. |
| `uplift_method_configuration` | [`UpliftConfig`](../../doc/models/uplift-config.md) | Optional | Configuration for Uplift. |
| `voucher_method_configuration` | [`VoucherConfig`](../../doc/models/voucher-config.md) | Optional | Configuration for Voucher. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "availablePaymentMethods": [
    "CARD"
  ],
  "cardMethodConfiguration": {
    "supportedSchemes": [
      null,
      {},
      {}
    ],
    "requiredFields": [
      "ADDRESS_POSTAL_CODE",
      "ADDRESS_COUNTRY"
    ],
    "maxSplits": 68,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "applePayMethodConfiguration": {
    "merchantId": "merchantId6",
    "supportedSchemes": [
      "MASTERCARD"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "paypalMethodConfiguration": {
    "clientId": "clientId0",
    "merchantId": "merchantId2",
    "bnCode": "bnCode6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "upliftMethodConfiguration": {
    "upId": "upId2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "voucherMethodConfiguration": {
    "issuer": "issuer6",
    "maxVouchers": 218,
    "maxAmount": 240,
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

