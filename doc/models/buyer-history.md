
# Buyer History

Buyer's account history, used for fraud checks.

*This model accepts additional fields of type Any.*

## Structure

`BuyerHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `created_at` | `datetime` | Optional | Date and time of when the account was created. |
| `email_modifed_at` | `datetime` | Optional | Date and time of when the email on the account was last updated. |
| `email_verified_at` | `datetime` | Optional | Date and time of when the email on the account was last verified. |
| `password_modified_at` | `datetime` | Optional | Date and time of when the password on the account was last updated. |
| `password_history_type` | [`PasswordChangeType`](../../doc/models/password-change-type.md) | Optional | If the buyer has changed their password before and if it was recent or historical. |
| `purchases_past_day` | `int` | Optional | Number of purchases made in the past day by this account.<br><br>**Constraints**: `>= 0` |
| `purchases_past_year` | `int` | Optional | Number of purchases made in the past year by this account.<br><br>**Constraints**: `>= 0` |
| `purchases_total` | `int` | Optional | Total number of purchases made during the lifetime of this account.<br><br>**Constraints**: `>= 0` |
| `refunds_total` | `int` | Optional | Total number of refunds made during the lifetime of this account.<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "createdAt": "08/24/2019 14:15:22",
  "emailModifedAt": "08/24/2019 14:15:22",
  "emailVerifiedAt": "08/24/2019 14:15:22",
  "passwordModifiedAt": "08/24/2019 14:15:22",
  "passwordHistoryType": "NEVER_CHANGED",
  "purchasesPastDay": 0,
  "purchasesPastYear": 7,
  "purchasesTotal": 18,
  "refundsTotal": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

