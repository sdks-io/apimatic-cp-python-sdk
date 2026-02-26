
# Screen

Buyer screen data.

*This model accepts additional fields of type Any.*

## Structure

`Screen`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `screen_width` | `int` | Required | The total width of the buyer's device screen in pixels.<br>This should be obtained by using the browser's `screen.width` property. |
| `screen_height` | `int` | Required | The total height of the buyer's device screen in pixels.<br>This should be obtained by using the browser's `screen.height` property. |
| `color_depth` | `int` | Required | The color depth of the buyer's browser in bits per pixel.<br>This should be obtained by using the browser's `screen.colorDepth` property.<br><br>Accepted values: 1, 4, 8, 15, 16, 24, 30, 32 or 48 bit color depth." |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "screenWidth": 1080,
  "screenHeight": 768,
  "colorDepth": 32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

