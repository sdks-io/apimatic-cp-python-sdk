
# Payment Status

States that a transaction can be in.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AUTHORIZED</td>
      <td>A transaction has been fully authorized and the funds are being held.</td>
    </tr>
    <tr>
      <td>AUTHORIZE_FAILED</td>
      <td>Authorization has failed. No funds are being held.</td>
    </tr>
    <tr>
      <td>AUTHORIZE_INITIATED</td>
      <td>A payment authorization has been initiated with CellPoint Digital.</td>
    </tr>
    <tr>
      <td>CANCELED</td>
      <td>Authorization has been canceled and no funds are being held anymore.</td>
    </tr>
    <tr>
      <td>CANCELLATION_FAILED</td>
      <td>Cancellation has failed. Funds are still held as part of the authorization.</td>
    </tr>
    <tr>
      <td>CANCELLATION_INITIATED</td>
      <td>Cancellation of funds have been initiated and is pending completion.</td>
    </tr>
    <tr>
      <td>CAPTURED</td>
      <td>
        Authorized transaction that has been fully captured.
        Depending on how settlement is done by payment processor, funds have been moved from buyer's account to merchant's account.
      </td>
    </tr>
    <tr>
      <td>CAPTURE_FAILED</td>
      <td>Capture has failed. Funds are still held as part of the authorization, but have not moved.</td>
    </tr>
    <tr>
      <td>CAPTURE_INITIATED</td>
      <td>Capture has been initiated, but is pending completion.</td>
    </tr>
    <tr>
      <td>CAPTURE_PENDING</td>
      <td>Authorization has already happened, and the transaction has now been marked as pending for capture. Capture will take place automatically as per configured schedule.</td>
    </tr>
    <tr>
      <td>CAPTURE_BATCHED</td>
      <td>Authorization has already happened, and the transaction has been sent for capturing in a batch. Capture will finally take place automatically as per configured schedule.</td>
    </tr>
    <tr>
      <td>PARTIALLY_CANCELED</td>
      <td>Authorized transaction is partially canceled<td>
    </tr>
    <tr>
      <td>PARTIALLY_CAPTURED</td>
      <td>Authorized transaction is partially captured<td>
    </tr>
    <tr>
      <td>PENDING_ACTION_COMPLETION</td>
      <td>The transaction is in a state where an action has been initiated, but is pending completion.</td>
    </tr>
    <tr>
      <td>CLOSED</td>
      <td>The transaction that has previously failed has been closed to avoid its stagnation in review pools.</td>
    </tr>
  </tbody>
</table>


## Enumeration

`PaymentStatus`

## Fields

| Name |
|  --- |
| `AUTHORIZED` |
| `AUTHORIZE_FAILED` |
| `AUTHORIZE_INITIATED` |
| `CANCELED` |
| `CANCELLATION_FAILED` |
| `CANCELLATION_INITIATED` |
| `CAPTURED` |
| `CAPTURE_FAILED` |
| `CAPTURE_INITIATED` |
| `CAPTURE_PENDING` |
| `CAPTURE_BATCHED` |
| `PARTIALLY_CANCELED` |
| `PARTIALLY_CAPTURED` |
| `PENDING_ACTION_COMPLETION` |
| `CLOSED` |

## Example

```
AUTHORIZED
```

