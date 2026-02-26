
# Rental Location

Location of Rental company.

*This model accepts additional fields of type Any.*

## Structure

`RentalLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `str` | Required | Name of rental company location. |
| `is_airport` | `bool` | Required | Indicates if the location is an airport. |
| `airport_iata_code` | `str` | Optional | The International Air Transport Association's (IATA) Location Identifier is a unique 3-letter code<br>(also commonly known as IATA code) used in aviation and also in logistics to identify an airport.<br>For example, ORD is the IATA code for, you might know it, Chicago's O'Hare International Airport. |
| `street_address_1` | `str` | Required | The street address. For example, 1600 Amphitheatre Pkwy.<br><br>**Constraints**: *Maximum Length*: `50`, *Pattern*: `^[a-zA-Z0-9,. -]{2,50}$` |
| `street_address_2` | `str` | Optional | Additional information about the address, such as floor or apartment number.<br><br>**Constraints**: *Maximum Length*: `50`, *Pattern*: `^[a-zA-Z0-9,. -]{2,50}$` |
| `office_box_number` | `str` | Optional | The post office box number for PO box addresses. |
| `locality` | `str` | Optional | The locality in which the street address is, and which is in the region.<br><br>This is often the "City", for example: "Mountain View".<br><br>**Constraints**: *Maximum Length*: `60`, *Pattern*: `^[a-zA-Z0-9,. -]{2,60}$` |
| `region` | `str` | Optional | The region in which the locality is in, and which is in the country.<br><br>For US addresses this must be the state abbreviation consisting of two uppercase letters.<br><br>For example, "CA" for California or another appropriate first-level Administrative division.<br><br>**Constraints**: *Maximum Length*: `60`, *Pattern*: `^[a-zA-Z0-9,. -]{2,60}$` |
| `postal_code` | `str` | Required | The postal code. For example, 94043.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `^[A-Z0-9 -]{2,10}$` |
| `country` | `str` | Required | Country code based on ISO 3166-1 alpha-2 standard.<br><br>Countries codes must be UPPERCASE.<br><br>E.g.<br><br><table><br>  <thead><br>    <tr><br>      <th>Alpha-2 Code</th><br>      <th>Country</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>US</td><br>      <td>United States of America</td><br>    </tr><br>    <tr><br>      <td>CN</td><br>      <td>China</td><br>    </tr><br>    <tr><br>      <td>JP</td><br>      <td>Japan</td><br>    </tr><br>    <tr><br>      <td>DE</td><br>      <td>Germany</td><br>    </tr><br>    <tr><br>      <td>GB</td><br>      <td>United Kingdom</td><br>    </tr><br>    <tr><br>      <td>IN</td><br>      <td>India</td><br>    </tr><br>    <tr><br>      <td>FR</td><br>      <td>France</td><br>    </tr><br>    <tr><br>      <td>IT</td><br>      <td>Italy</td><br>    </tr><br>    <tr><br>      <td>CA</td><br>      <td>Canada</td><br>    </tr><br>  </tbody><br></table><br>Full list: https://www.iso.org/obp/ui<br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "location": "Rental Co. ORD",
  "isAirport": true,
  "airportIataCode": "ORD",
  "streetAddress1": "123 Airways Road",
  "locality": "Chicago",
  "region": "IL",
  "postalCode": "60666",
  "country": "US",
  "streetAddress2": "streetAddress24",
  "officeBoxNumber": "officeBoxNumber8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

