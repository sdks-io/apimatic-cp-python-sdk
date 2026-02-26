
# Location

Details about a particular location.

*This model accepts additional fields of type Any.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `str` | Required | Country code based on ISO 3166-1 alpha-2 standard.<br><br>Countries codes must be UPPERCASE.<br><br>E.g.<br><br><table><br>  <thead><br>    <tr><br>      <th>Alpha-2 Code</th><br>      <th>Country</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>US</td><br>      <td>United States of America</td><br>    </tr><br>    <tr><br>      <td>CN</td><br>      <td>China</td><br>    </tr><br>    <tr><br>      <td>JP</td><br>      <td>Japan</td><br>    </tr><br>    <tr><br>      <td>DE</td><br>      <td>Germany</td><br>    </tr><br>    <tr><br>      <td>GB</td><br>      <td>United Kingdom</td><br>    </tr><br>    <tr><br>      <td>IN</td><br>      <td>India</td><br>    </tr><br>    <tr><br>      <td>FR</td><br>      <td>France</td><br>    </tr><br>    <tr><br>      <td>IT</td><br>      <td>Italy</td><br>    </tr><br>    <tr><br>      <td>CA</td><br>      <td>Canada</td><br>    </tr><br>  </tbody><br></table><br>Full list: https://www.iso.org/obp/ui<br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `name` | `str` | Required | Name of location. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "country": "US",
  "name": "ACME Headquarters New York",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

