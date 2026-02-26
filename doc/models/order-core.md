
# Order Core

Core information about the order.

*This model accepts additional fields of type Any.*

## Structure

`OrderCore`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | **Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `status` | [`OrderStatus`](../../doc/models/order-status.md) | Optional | - |
| `has_accepted_terms_and_conditions` | `bool` | Optional | Whether the Terms and Conditions have been accepted.<br>Before the order can transition to a PAID state, the terms and conditions must be accepted.<br>See the `confirm-payments` and `authorize` operations. |
| `merchant_order_reference` | `str` | Required | Reference for identifying an order. |
| `order_group_id` | `str` | Optional | Unique Identifier to use to create an Order Group.<br><br>An Order Group will allow for new orders to be linked against this order in the future.<br><br>Currently, we only support this feature if this id is passed at order creation time.<br>Orders created without this cannot have it added to them later.<br><br>To link another order against this, make a call to [Create Connected Order](#tag/Orders/operation/create-connected-order). with a new order.<br><br>> Note: It is on the callers side to generate the unique id for this. It could be a UUID or something that hold business significance.<br><br>> **Creation of an order will fail, if this field has a value, that already exists.**<br><br>> **Creation of a connected order will fail, if this field is specified, as it should instead be specified as part of the URL.**<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` |
| `created_at` | `datetime` | Optional | When the order was created. |
| `expires_at` | `datetime` | Optional | When the order expires for payment.<br><br>If no payments have been taken by this time,<br>the order will be canceled with the reason of `ABANDONED` |
| `paid_at` | `datetime` | Optional | When the order has finished being paid for.<br><br>At this time, there should be transactions with authorizations to cover the complete amount of the order. |
| `canceled_at` | `datetime` | Optional | When the order was canceled.<br><br>Cancel reason can be found in `status.reason`. |
| `fulfilled_at` | `datetime` | Optional | When the order was fulfilled. |
| `completed_at` | `datetime` | Optional | When the order has been completed and closed. |
| `total_price` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total price of order to the buyer.<br>Is the same as `priceSummary.totalPrice` |
| `fulfilled_order_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total Amount in the order that was fulfilled by merchant during their fulfillment process.<br><br>Merchant sends the `fulfilledOrderAmount` in the [/orders/\<orderId\>/fulfillments endpoint](#tag/Orders/operation/fulfill-order). |
| `processing_fees_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total amount of processing fees added to the order total, which is paid by the buyer.<br><br>Applicable only when a payment method requires a fee for processing payment.<br><br>If the `totalPrice` of the order is $1000, but the buyer uses a payment method with a $10 fee,<br>then `processingFeesAmount` would be $10 and `paymentAmount` will be $1010. |
| `payment_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total amount paid by a buyer.<br><br>If order `status` is `PAID`, it is equal to the sum of `totalPrice` and `processingFeesAmount`.<br><br>If order `status` is `FULFILLED` or `COMPLETED`, it is the sum of `fulfilledOrderAmount` and `processingFeesAmount`. |
| `links` | [`Links`](../../doc/models/links.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "status": {
    "reason": "FULFILLMENT_FAILURE",
    "state": "PENDING",
    "description": "The order failed to be fulfilled.\nThe reason for the failure is given in the `reason` field.\n",
    "type": "ACTIVE"
  },
  "hasAcceptedTermsAndConditions": false,
  "merchantOrderReference": "PNR01",
  "orderGroupId": "SPNR123-20241102",
  "createdAt": "08/24/2019 14:15:22",
  "expiresAt": "08/24/2019 14:15:22",
  "paidAt": "08/24/2019 14:15:22",
  "canceledAt": "08/24/2019 14:15:22",
  "fulfilledAt": "08/24/2019 14:15:22",
  "completedAt": "08/24/2019 14:15:22",
  "totalPrice": {
    "currency": "USD",
    "value": 10000
  },
  "fulfilledOrderAmount": {
    "currency": "USD",
    "value": 5000
  },
  "processingFeesAmount": {
    "currency": "USD",
    "value": 100
  },
  "paymentAmount": {
    "currency": "USD",
    "value": 10000
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

