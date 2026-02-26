
# Airport

The travel airport details.

*This model accepts additional fields of type Any.*

## Structure

`Airport`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `str` | Required | Country code based on ISO 3166-1 alpha-2 standard.<br><br>Countries codes must be UPPERCASE.<br><br>E.g.<br><br><table><br>  <thead><br>    <tr><br>      <th>Alpha-2 Code</th><br>      <th>Country</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>US</td><br>      <td>United States of America</td><br>    </tr><br>    <tr><br>      <td>CN</td><br>      <td>China</td><br>    </tr><br>    <tr><br>      <td>JP</td><br>      <td>Japan</td><br>    </tr><br>    <tr><br>      <td>DE</td><br>      <td>Germany</td><br>    </tr><br>    <tr><br>      <td>GB</td><br>      <td>United Kingdom</td><br>    </tr><br>    <tr><br>      <td>IN</td><br>      <td>India</td><br>    </tr><br>    <tr><br>      <td>FR</td><br>      <td>France</td><br>    </tr><br>    <tr><br>      <td>IT</td><br>      <td>Italy</td><br>    </tr><br>    <tr><br>      <td>CA</td><br>      <td>Canada</td><br>    </tr><br>  </tbody><br></table><br>Full list: https://www.iso.org/obp/ui<br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `name` | `str` | Required | The name of airport and terminal. |
| `iata_code` | `str` | Required | The International Air Transport Association's (IATA) Location Identifier is a unique 3-letter code<br>(also commonly known as IATA code) used in aviation and also in logistics to identify an airport.<br>For example, JFK is the IATA code for, you might know it, New York's John F. Kennedy International Airport. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "country": "US",
  "name": "Atlanta Hartsfield-Jackson airport",
  "iataCode": "JFK",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

