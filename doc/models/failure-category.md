
# Failure Category

Category of transaction failure.

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>USER_ERROR</td>
      <td>The buyer has entered invalid details during the payment session.</td>
    </tr>
    <tr>
      <td>INTEGRATION_ERROR</td>
      <td>There is an error with the integration between us and an external system for this request. Example - provider does not support decimal. Or MID does not exist.</td>
    </tr>
    <tr>
      <td>SECURITY_ERROR</td>
      <td>
        Payment failed to pass additional security screening verification.
        EXAMPLES:
          - CARD_BLOCKED
          - AVS_FAILED
          - FRAUD_SUSPICION
          - 3DS_FAILED
      </td>
    </tr>
    <tr>
      <td>TECHNICAL_ERROR</td>
      <td>Transient errors that are happening due to unavailable of some system (possibly downstream).</td>
    </tr>
    <tr>
      <td>TRANSACTION_ERROR</td>
      <td>Transaction related errors.</td>
    </tr>
  </tbody>
</table>


## Enumeration

`FailureCategory`

## Fields

| Name |
|  --- |
| `USER_ERROR` |
| `INTEGRATION_ERROR` |
| `SECURITY_ERROR` |
| `TECHNICAL_ERROR` |
| `TRANSACTION_ERROR` |

## Example

```
SECURITY_ERROR
```

