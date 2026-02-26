# Bulk

Manage bulk orders

```python
bulk_api = client.bulk
```

## Class Name

`BulkApi`

## Methods

* [Get-Bulk-by-Id](../../doc/controllers/bulk.md#get-bulk-by-id)
* [Trigger-Bulk](../../doc/controllers/bulk.md#trigger-bulk)


# Get-Bulk-by-Id

Get summary information about a bulk.

```python
def get_bulk_by_id(self,
                  bulk_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bulk_id` | `str` | Template, Required | Bulk to retrieve<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^blk_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`payments:bulk`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Summary`](../../doc/models/summary.md).

## Example Usage

```python
bulk_id = 'blk_s5raFzPCU3yqlVJiTcI7FN'

result = bulk_api.get_bulk_by_id(bulk_id)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "results": [
    {
      "action": {
        "transactionId": "pay_s5raFzPCU3yqlVJiTcI7FN",
        "orderId": "ord_8f3k2j1h4l6m7n8o9p0qrs",
        "amount": {
          "currency": "USD",
          "value": 10000
        },
        "type": "CAPTURE"
      },
      "status": "SUCCEEDED"
    },
    {
      "action": {
        "transactionId": "rfd_7g6h5j4k3l2m1n0o9p8qrs",
        "orderId": "ord_1a2b3c4d5e6f7g8h9i0jkl",
        "amount": {
          "currency": "USD",
          "value": 5000
        },
        "type": "REFUND"
      },
      "status": "FAILED"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Trigger-Bulk

Trigger a bulk.

```python
def trigger_bulk(self,
                request)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request` | [`TriggerBulkRequest`](../../doc/models/trigger-bulk-request.md) | Query, Required | Bulk request to trigger. |

## Requires scope

### cpdIssuedJWT

`payments:bulk`, `payments:cancel`, `payments:capture`, `refunds:refund`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentsV1BulksResponse`](../../doc/models/payments-v1-bulks-response.md).

## Example Usage

```python
request = TriggerBulkRequest(
    bulk_actions=[
        TransactionAction(
            transaction_id='txn_abc123',
            order_id='ord_def456',
            amount=NonNegativeAmount(
                currency='USD',
                value=10000
            ),
            mtype=Type4.CAPTURE
        ),
        TransactionAction(
            transaction_id='txn_ghi789',
            order_id='ord_jkl012',
            amount=NonNegativeAmount(
                currency='USD',
                value=5000
            ),
            mtype=Type4.REFUND
        )
    ]
)

result = bulk_api.trigger_bulk(request)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "id": "blk_s5raFzPCU3yqlVJiTcI7FN"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |

