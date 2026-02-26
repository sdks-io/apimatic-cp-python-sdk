
# Buyer Fingerprint

Buyer fingerprint data.

*This model accepts additional fields of type Any.*

## Structure

`BuyerFingerprint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `device_os` | [`DeviceOs`](../../doc/models/device-os.md) | Optional | The device operating system. |
| `cpu` | [`Cpu`](../../doc/models/cpu.md) | Optional | Get type of CPU architecture from user-agent string. |
| `browser_info` | [`BrowserInfo`](../../doc/models/browser-info.md) | Optional | Information about the browser a buyer is using during their purchase. |
| `network_info` | [`NetworkInfo`](../../doc/models/network-info.md) | Optional | Information about the users ip. |
| `fingerprints` | [`List[Fingerprint]`](../../doc/models/fingerprint.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "deviceOs": "IOS",
  "fingerprints": [
    {
      "fingerprint": "1234567890",
      "service": "Accertify",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "cpu": {
    "architecture": "architecture4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "browserInfo": {
    "cookieEnabled": false,
    "language": "language0",
    "screen": {
      "screenWidth": 38,
      "screenHeight": 58,
      "colorDepth": 32,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "userAgent": "userAgent4",
    "capabilities": {
      "supportsApplePay": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "networkInfo": {
    "ipAddress": "ipAddress2",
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

