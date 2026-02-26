
# Transaction Failure

Details about a failure that happened on a transaction.

*This model accepts additional fields of type Any.*

## Structure

`TransactionFailure`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `module` | [`FailureModule`](../../doc/models/failure-module.md) | Required | Which business module the failure happened in.<br><br><table><br>  <thead><br>    <tr><br>      <th>Module</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>PRE_AUTHORIZATION</td><br>      <td>Failure happened during pre-authorization checks.</td><br>    </tr><br>    <tr><br>      <td>PAYMENT_PROCESSOR</td><br>      <td>Failure happened when processing the payment.</td>                          <br>    </tr><br>    <tr><br>      <td>FOREIGN_EXCHANGE</td><br>      <td>Failure happened in foreign exchange (FX).</td><br>    </tr><br>    <tr><br>      <td>THREE_D_SECURE</td><br>      <td>Failure happened during 3DSecure flow.</td><br>    </tr><br>    <tr><br>      <td>FRAUD</td><br>      <td>Failure happened in fraud checks.</td><br>    </tr><br>  </tbody><br></table><br> |
| `category` | [`FailureCategory`](../../doc/models/failure-category.md) | Required | Category of transaction failure.<br><br><table><br>  <thead><br>    <tr><br>      <th>Category</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>USER_ERROR</td><br>      <td>The buyer has entered invalid details during the payment session.</td><br>    </tr><br>    <tr><br>      <td>INTEGRATION_ERROR</td><br>      <td>There is an error with the integration between us and an external system for this request. Example - provider does not support decimal. Or MID does not exist.</td><br>    </tr><br>    <tr><br>      <td>SECURITY_ERROR</td><br>      <td><br>        Payment failed to pass additional security screening verification.<br>        EXAMPLES:<br>          - CARD_BLOCKED<br>          - AVS_FAILED<br>          - FRAUD_SUSPICION<br>          - 3DS_FAILED<br>      </td><br>    </tr><br>    <tr><br>      <td>TECHNICAL_ERROR</td><br>      <td>Transient errors that are happening due to unavailable of some system (possibly downstream).</td><br>    </tr><br>    <tr><br>      <td>TRANSACTION_ERROR</td><br>      <td>Transaction related errors.</td><br>    </tr><br>  </tbody><br></table><br> |
| `reason` | `str` | Required | Exact reason for the failure.<br><br>Examples:<br><br>- INVALID_CARD_NUMBER<br>- CARD_BLOCKED<br>- AVS_FAILED<br>- FRAUD_SUSPICION<br>- 3DS_FAILED<br>- INVALID_MID<br>- CONNECTION_TIMEOUT<br><br>**Constraints**: *Maximum Length*: `50` |
| `description` | `str` | Required | Human readable reason for the failure.<br><br>**Constraints**: *Maximum Length*: `200` |
| `attempted_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Amount that was attempted. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "module": "PAYMENT_PROCESSOR",
  "category": "SECURITY_ERROR",
  "reason": "CARD_BLOCKED",
  "description": "Card was blocked by card holder.",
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
}
```

