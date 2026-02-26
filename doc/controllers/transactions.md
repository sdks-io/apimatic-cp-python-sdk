# Transactions

Manages Transactions created to pay for Orders.

```python
transactions_api = client.transactions
```

## Class Name

`TransactionsApi`

## Methods

* [Authorize](../../doc/controllers/transactions.md#authorize)
* [Order-Refund](../../doc/controllers/transactions.md#order-refund)
* [Transaction-Retry-Failed-Refund](../../doc/controllers/transactions.md#transaction-retry-failed-refund)
* [Transaction-Retry-Refund](../../doc/controllers/transactions.md#transaction-retry-refund)
* [Transaction-Close-Refund](../../doc/controllers/transactions.md#transaction-close-refund)
* [Transaction-Capture](../../doc/controllers/transactions.md#transaction-capture)
* [Transaction-Cancel](../../doc/controllers/transactions.md#transaction-cancel)
* [Transaction-Close](../../doc/controllers/transactions.md#transaction-close)
* [Action-Completed](../../doc/controllers/transactions.md#action-completed)
* [Post-Auth-Fraud-Check](../../doc/controllers/transactions.md#post-auth-fraud-check)
* [Payments](../../doc/controllers/transactions.md#payments)


# Authorize

Authorize a payment for an order.

A `payment instrument` (specific instance of a payment method) must be specified.

```python
def authorize(self,
             order_id,
             idempotency_key=None,
             body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | Order to authorize a payment against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Authorization`](../../doc/models/authorization.md) | Body, Optional | Request body containing the payment details. |

## Requires scope

### cpdIssuedJWT

`payments:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AuthorizeOrderByIdPost201Response`](../../doc/models/authorize-order-by-id-post-201-response.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = Authorization(
    payment_instrument=CardPaymentInstrument(
        method=PaymentMethod.CARD,
        card=CardInstrumentCardNode(
            token='ctk_1234567890123456jhdg35',
            scheme=jsonpickle.decode('"VISA"'),
            cardholder_full_name='Jane Doe'
        ),
        billing_address=PostalAddress(
            street_address_1='123 Main Street',
            postal_code='94107',
            country='US',
            locality='San Francisco',
            region='CA'
        ),
        phone=Phone(
            phone_number='5555555555',
            phone_country_code='+1'
        )
    ),
    has_accepted_terms_and_conditions=True,
    amount=NonNegativeAmount(
        currency='USD',
        value=1000
    ),
    custom={
        'property1': 'value1'
    }
)

result = transactions_api.authorize(
    order_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Order-Refund

Refund an order.

This API call will refund money for the transaction(s) on an order.

```python
def order_refund(self,
                order_id,
                idempotency_key=None,
                body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`RefundRequest`](../../doc/models/refund-request.md) | Body, Optional | Request body containing the refund details. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = RefundRequest(
    refund_type=RefundType.FULL,
    amount=NonNegativeAmount(
        currency='USD',
        value=10000
    ),
    reason=RefundReason(
        code='FULL_REFUND',
        description='Customer requested a full refund for order #12345'
    ),
    channel='AZH',
    note='Customer requested a full refund for order #12345',
    custom={
        'internal_reason_code': jsonpickle.decode('{"value":"12345","description":"Reason code provided by the merchant"}')
    }
)

result = transactions_api.order_refund(
    order_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Transaction-Retry-Failed-Refund

Retries a refund transaction with the given transaction id.

```python
def transaction_retry_failed_refund(self,
                                   refund_id,
                                   idempotency_key=None,
                                   body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refund_id` | `str` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsRetryFailedRefundsRequest`](../../doc/models/payments-v1-refunds-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```python
refund_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = PaymentsV1RefundsRetryFailedRefundsRequest(
    note='Retrying refund due to previous failure'
)

result = transactions_api.transaction_retry_failed_refund(
    refund_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Retry-Refund

Retries a refund transaction with the given transaction id.

```python
def transaction_retry_refund(self,
                            order_id,
                            refund_id,
                            idempotency_key=None,
                            body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `refund_id` | `str` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1OrdersPaymentsRetryFailedRefundsRequest`](../../doc/models/payments-v1-orders-payments-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

refund_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = PaymentsV1OrdersPaymentsRetryFailedRefundsRequest(
    note='Retrying refund due to previous failure'
)

result = transactions_api.transaction_retry_refund(
    order_id,
    refund_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Close-Refund

Close the refund transaction that has previously failed to avoid its stagnation in review pools.

```python
def transaction_close_refund(self,
                            refund_id,
                            idempotency_key=None,
                            body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refund_id` | `str` | Template, Required | Refund transaction the refund closure is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsClosuresRequest`](../../doc/models/payments-v1-refunds-closures-request.md) | Body, Optional | Refund closure request body. |

## Requires scope

### cpdIssuedJWT

`refunds:close`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CloseRefundResponse`](../../doc/models/close-refund-response.md).

## Example Usage

```python
refund_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = PaymentsV1RefundsClosuresRequest(
    note='Closing the refund'
)

result = transactions_api.transaction_close_refund(
    refund_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Capture

Manually retry a failed capture of a transaction.

```python
def transaction_capture(self,
                       order_id,
                       transaction_id,
                       idempotency_key=None,
                       body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transaction_id` | `str` | Template, Required | Transaction the capture is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Capture`](../../doc/models/capture.md) | Body, Optional | Capture request body. |

## Requires scope

### cpdIssuedJWT

`payments:capture`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CapturePaymentResponse`](../../doc/models/capture-payment-response.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

transaction_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = Capture(
    capture_amount=NonNegativeAmount(
        currency='USD',
        value=101
    ),
    note='This is a note about the capture.'
)

result = transactions_api.transaction_capture(
    order_id,
    transaction_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Cancel

Manually retry a failed cancellation of a transaction.

```python
def transaction_cancel(self,
                      order_id,
                      transaction_id,
                      idempotency_key=None,
                      body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transaction_id` | `str` | Template, Required | Transaction to cancel.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Cancel`](../../doc/models/cancel.md) | Body, Optional | Request body containing the cancellation details. |

## Requires scope

### cpdIssuedJWT

`payments:cancel`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CancelledPaymentTransactions`](../../doc/models/cancelled-payment-transactions.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

transaction_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = Cancel(
    note='This is a note about the cancel.',
    custom={
        'property1': 'value1'
    }
)

result = transactions_api.transaction_cancel(
    order_id,
    transaction_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Transaction-Close

Close the transaction that has previously failed to avoid its stagnation in review pools.

```python
def transaction_close(self,
                     order_id,
                     transaction_id,
                     idempotency_key=None,
                     body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transaction_id` | `str` | Template, Required | Transaction to close.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Close`](../../doc/models/close.md) | Body, Optional | Request body containing the cancellation details. |

## Requires scope

### cpdIssuedJWT

`payments:close`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ClosedPaymentTransactions`](../../doc/models/closed-payment-transactions.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

transaction_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = Close(
    note='This is a note about the closure.',
    custom={
        'property1': 'value1'
    }
)

result = transactions_api.transaction_close(
    order_id,
    transaction_id,
    idempotency_key=idempotency_key,
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Action-Completed

Notify the backend that an action has been completed.

```python
def action_completed(self,
                    order_id,
                    transaction_id,
                    idempotency_key=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | Order the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transaction_id` | `str` | Template, Required | Transaction the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ActionCompletionResponse`](../../doc/models/action-completion-response.md).

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

transaction_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

result = transactions_api.action_completed(
    order_id,
    transaction_id,
    idempotency_key=idempotency_key
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Post-Auth-Fraud-Check

This triggers post auth fraud check for a given order. Note that the transactions of the order
should have last fraud event as FraudPreAuthCheckTechnicalErrorEvent

```python
def post_auth_fraud_check(self,
                         order_id,
                         idempotency_key=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `str` | Template, Required | Order to trigger post auth fraud check for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `uuid\|str` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`orders:retry_fraud`, `review_pool:postauth_fraud_retry`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

result = transactions_api.post_auth_fraud_check(
    order_id,
    idempotency_key=idempotency_key
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Payments

Triggers reconciliation for a specific payment method.

```python
def payments(self,
            transaction_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_id` | `str` | Template, Required | Transaction the that we want to trigger reconciliation for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`payments:capture_reconcile`, `refunds:refund_reconcile`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
transaction_id = 'pay_s5raFzPCU3yqlVJiTcI7FN'

result = transactions_api.payments(transaction_id)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 404 | Resource Not Found | `ApiException` |

