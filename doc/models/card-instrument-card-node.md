
# Card Instrument Card Node

Card that was used in the payment.

*This model accepts additional fields of type Any.*

## Structure

`CardInstrumentCardNode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` |
| `scheme` | `Any` | Optional | - |
| `cardholder_full_name` | `str` | Optional | Full name of the cardholder. As per IEC 7813, between 2-26 characters and using the T.50 character set.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `26`, *Pattern*: `^[-a-zA-Z'][-a-zA-Z'.!$%"#&*+,/:;=?@\\^_\x60~ ]{1,25}$` |
| `masked_number` | `str` | Optional | Masked Payment Card Number (PAN). As per IEC 7813, up to 19 digits.<br><br>At most the last four digits will be visible, and at least 6 digits will be replaced with '*'s.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `19`, *Pattern*: `^[*]{6,}\d{0,4}$` |
| `display_name` | `str` | Optional | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. |
| `funding_type` | [`FundingType`](../../doc/models/funding-type.md) | Optional | - |
| `country` | `str` | Optional | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuing_bank` | `str` | Optional | - |
| `category` | [`Category`](../../doc/models/category.md) | Optional | - |
| `level` | `str` | Optional | **Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "ctk_5gP3tCHQfavrPJkcvJT8KC",
  "cardholderFullName": "John Francis Smith",
  "maskedNumber": "************0492",
  "displayName": "MasterCard 5678",
  "fundingType": "CREDIT",
  "issuingBank": "CITIBANK N.A.",
  "category": "CONSUMER",
  "level": "Infinite",
  "scheme": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

