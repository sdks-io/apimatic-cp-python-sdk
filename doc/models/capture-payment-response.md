
# Capture Payment Response

The response object that is returned when the capture is completed.

*This model accepts additional fields of type Any.*

## Structure

`CapturePaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`PaymentStatus`](../../doc/models/payment-status.md) | Required | States that a transaction can be in.<br><br><table><br>  <thead><br>    <tr><br>      <th>Status</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>AUTHORIZED</td><br>      <td>A transaction has been fully authorized and the funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_FAILED</td><br>      <td>Authorization has failed. No funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_INITIATED</td><br>      <td>A payment authorization has been initiated with CellPoint Digital.</td><br>    </tr><br>    <tr><br>      <td>CANCELED</td><br>      <td>Authorization has been canceled and no funds are being held anymore.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_FAILED</td><br>      <td>Cancellation has failed. Funds are still held as part of the authorization.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_INITIATED</td><br>      <td>Cancellation of funds have been initiated and is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURED</td><br>      <td><br>        Authorized transaction that has been fully captured.<br>        Depending on how settlement is done by payment processor, funds have been moved from buyer's account to merchant's account.<br>      </td><br>    </tr><br>    <tr><br>      <td>CAPTURE_FAILED</td><br>      <td>Capture has failed. Funds are still held as part of the authorization, but have not moved.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_INITIATED</td><br>      <td>Capture has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_PENDING</td><br>      <td>Authorization has already happened, and the transaction has now been marked as pending for capture. Capture will take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_BATCHED</td><br>      <td>Authorization has already happened, and the transaction has been sent for capturing in a batch. Capture will finally take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CANCELED</td><br>      <td>Authorized transaction is partially canceled<td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CAPTURED</td><br>      <td>Authorized transaction is partially captured<td><br>    </tr><br>    <tr><br>      <td>PENDING_ACTION_COMPLETION</td><br>      <td>The transaction is in a state where an action has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CLOSED</td><br>      <td>The transaction that has previously failed has been closed to avoid its stagnation in review pools.</td><br>    </tr><br>  </tbody><br></table><br> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "status": "AUTHORIZED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

