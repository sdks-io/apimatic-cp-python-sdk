
# Tokenized Card With Contact Data

Card tokenized data with contact data.

*This model accepts additional fields of type Any.*

## Structure

`TokenizedCardWithContactData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` |
| `expires_at` | `datetime` | Optional | When card token will expire.<br><br>Tokenized cards will last 15 minutes. If the card should be persisted longer term as a stored card, then the save card endpoint should be used. |
| `cardholder_full_name` | `str` | Optional | Full name of the cardholder. As per IEC 7813, between 2-26 characters and using the T.50 character set.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `26`, *Pattern*: `^[-a-zA-Z'][-a-zA-Z'.!$%"#&*+,/:;=?@\\^_\x60~ ]{1,25}$` |
| `masked_number` | `str` | Optional | Masked Payment Card Number (PAN). As per IEC 7813, up to 19 digits.<br><br>At most the last four digits will be visible, and at least 6 digits will be replaced with '*'s.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `19`, *Pattern*: `^[*]{6,}\d{0,4}$` |
| `display_name` | `str` | Optional | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. |
| `expiry_month` | `str` | Optional | The month at the end of which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` |
| `expiry_year` | `str` | Optional | The year in which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` |
| `order_id` | `str` | Optional | **Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional | - |
| `funding_type` | [`FundingType`](../../doc/models/funding-type.md) | Optional | - |
| `country` | `str` | Optional | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuing_bank` | `str` | Optional | - |
| `category` | [`Category`](../../doc/models/category.md) | Optional | - |
| `level` | `str` | Optional | **Constraints**: *Maximum Length*: `50` |
| `billing_address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. |
| `phone` | [`Phone`](../../doc/models/phone.md) | Required | Telephone number. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "ctk_5gP3tCHQfavrPJkcvJT8KC",
  "expiresAt": "08/24/2027 14:15:22",
  "cardholderFullName": "John Francis Smith",
  "maskedNumber": "************0492",
  "displayName": "MasterCard 5678",
  "expiryMonth": "11",
  "expiryYear": "22",
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "fundingType": "CREDIT",
  "issuingBank": "CITIBANK N.A.",
  "category": "CONSUMER",
  "level": "Infinite",
  "billingAddress": {
    "streetAddress1": "1600 Amphitheatre Pkwy",
    "streetAddress2": "Apt 200",
    "officeBoxNumber": "P.O. Box 37",
    "locality": "Mountain View",
    "region": "CA",
    "postalCode": "94043",
    "country": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "phone": {
    "phoneNumber": "1234567890",
    "isPhoneVerified": false,
    "phoneCountryCode": "+1767",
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

