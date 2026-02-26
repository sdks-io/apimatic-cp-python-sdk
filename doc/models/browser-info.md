
# Browser Info

Information about the browser a buyer is using during their purchase.

*This model accepts additional fields of type Any.*

## Structure

`BrowserInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cookie_enabled` | `bool` | Required | Boolean value indicating if the buyer's browser has enabled cookies.<br>This should be obtained by using the browser's `navigator.cookieEnabled` property. |
| `language` | `str` | Required | The `navigator.language` value of the buyer's browser (as defined in IETF BCP 47).<br>This should be obtained by using the browser's `navigator.language` property.<br><br>**Constraints**: *Pattern*: `^[a-z]{2,4}(-[A-Z][a-z]{3})?(-([A-Z]{2}\|[0-9]{3}))?$` |
| `screen` | [`Screen`](../../doc/models/screen.md) | Required | Buyer screen data. |
| `user_agent` | `str` | Required | The user agent value of the buyer's browser. |
| `capabilities` | [`Capabilities`](../../doc/models/capabilities.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cookieEnabled": true,
  "language": "en-US",
  "screen": {
    "screenWidth": 1080,
    "screenHeight": 768,
    "colorDepth": 32,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "userAgent": "Mozilla/5.0 (Windows NT 10.0; rv:100.0) Gecko/20100101 Firefox/100.0",
  "capabilities": {
    "supportsApplePay": true,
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

