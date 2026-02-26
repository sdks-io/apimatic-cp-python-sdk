
# Fraud Assessment

Assessment of if the transaction chance of fraud is considered acceptable or not.

*This model accepts additional fields of type Any.*

## Structure

`FraudAssessment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type3`](../../doc/models/type-3.md) | Optional | Type of fraud assessment being performed.<br><br>Options:<br><br>  <table><br>    <thead><br>      <tr><br>        <th>Type</th><br>        <th>Description</th><br>      </tr><br>    </thead><br>    <tbody><br>      <tr><br>        <td>PRE_AUTHORIZATION</td><br>        <td>Assessment is performed before authorization.</td><br>      </tr><br>      <tr><br>        <td>POST_AUTHORIZATION</td><br>        <td>Assessment is performed after authorization.</td><br>      </tr><br>    </tbody><br>  </table><br> |
| `status` | [`Status1`](../../doc/models/status-1.md) | Optional | The status of the fraud assessment. |
| `created_at` | `datetime` | Optional | When the fraud assessment was created. |
| `reviewed_at` | `datetime` | Optional | When the fraud assessment was reviewed. |
| `provider` | [`Provider`](../../doc/models/provider.md) | Optional | Provider that performed the fraud assessment. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "POST_AUTHORIZATION",
  "status": "ACCEPTED",
  "createdAt": "08/24/2019 14:15:22",
  "reviewedAt": "08/24/2019 14:15:22",
  "provider": {
    "name": "Accertify",
    "externalId": "eaaa71e4-b174-4b54-922e-88470954c7c2",
    "externalStatus": "PASSED",
    "externalCode": "0202",
    "externalDescription": "Details about success",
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

