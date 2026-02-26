
# Card

Card details.

*This model accepts additional fields of type Any.*

## Structure

`Card`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cardholder_full_name` | `str` | Required | Full name of the cardholder. As per IEC 7813, between 2-26 characters and using the T.50 character set.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `26`, *Pattern*: `^[-a-zA-Z'][-a-zA-Z'.!$%"#&*+,/:;=?@\\^_\x60~ ]{1,25}$` |
| `number` | `str` | Required | Payment Card Number (PAN). As per IEC 7813, up to 19 digits.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `19`, *Pattern*: `^\d{8,19}$` |
| `expiry_month` | `str` | Required | The month at the end of which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` |
| `expiry_year` | `str` | Required | The year in which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` |
| `security_code` | `str` | Required | 3-4 digit [card security code](https://en.wikipedia.org/wiki/Card_security_code).<br><br>The security code may be referred to by different names based on the card and acquirer/psp:<br><br>- "CAV" or "card authentication value": JCB<br>- "CID": "card ID", "card identification number", or "card identification code": Discover, American Express (four digits on front of card). American Express usually uses the four-digit code on the front of the card, referred to as the card identification code (CID), but also has a three-digit code on the back of the card, referred to as the card security code (CSC). American Express also sometimes refers to a "unique card code".<br>- "CSC" or "card security code": debit cards,[which?] American Express (three digits on back of card, also referred to as 3CSC)<br>- "CVC" or "card validation code": Mastercard<br>- "CVD" or "card verification data": Discover<br>- "CVE" or "Elo verification code": Elo in Brazil<br>- "CVN" or "card validation number": China UnionPay<br>- "CVV" or "card verification value": Visa<br>- "SPC" or "signature panel code"<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `4`, *Pattern*: `^\d{3,4}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cardholderFullName": "John Francis Smith",
  "number": "4761120010000492",
  "expiryMonth": "11",
  "expiryYear": "22",
  "securityCode": "123",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

