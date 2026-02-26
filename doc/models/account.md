
# Account

Account information for the buyer.

*This model accepts additional fields of type Any.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username of the buyer. |
| `email_address` | `str` | Required | User email address |
| `account_type` | [`AccountType`](../../doc/models/account-type.md) | Optional | - |
| `account_status` | [`AccountStatus`](../../doc/models/account-status.md) | Optional | **Default**: `"ACTIVE"` |
| `account_level` | `str` | Optional | Merchant defined level of the account. |
| `date_of_birth` | `date` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD |
| `gender` | [`Gender`](../../doc/models/gender.md) | Optional | Genders for individuals |
| `history` | [`BuyerHistory`](../../doc/models/buyer-history.md) | Optional | Buyer's account history, used for fraud checks. |
| `is_mobile_app_installed` | `bool` | Optional | If buyer has installed the merchant's mobile app. |
| `loyalty_account` | [`LoyaltyAccount`](../../doc/models/loyalty-account.md) | Optional | Loyalty account information. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "johnsmith001",
  "emailAddress": "john.smith@example.com",
  "accountType": "INDIVIDUAL",
  "accountStatus": "ACTIVE",
  "accountLevel": "GOLD",
  "dateOfBirth": "1970-01-01",
  "gender": "FEMALE",
  "isMobileAppInstalled": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

