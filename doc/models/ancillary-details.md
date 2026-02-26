
# Ancillary Details

Airline Ancillary details and codes.

*This model accepts additional fields of type Any.*

## Structure

`AncillaryDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subcode` | `str` | Required | Ancillary subcode defined by IATA.<br><br>Example:<br><br>  <table><br>  <tr><br>    <th>Sub Code</th><br>    <th>Group</th><br>    <th>Sub Group</th><br>    <th>Description 1</th><br>    <th>Description 2</th><br>    <th>Commercial Name</th><br>    <th>RFIC</th><br>  </tr><br>  <tr><br>    <td>0MJ</td><br>    <td>BG - Baggage</td><br>    <td>CY - Carry On Hand Baggage</td><br>    <td>10 - Up to 22 lb/10kg</td><br>    <td>4U - Up to 45 li/115 lcm</td><br>    <td>CARRY 10KG 22LB UPTO 45LI 115LCM C</td><br>    <td>C</td><br>  </tr><br></table><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3`<br> |
| `group` | `str` | Required | <table><br><tr><br>  <th>Group</th><br>  <th>Description</th><br></tr><br><tr><br>  <td>BD</td><br>  <td>Bundled Service</td><br></tr><br><tr><br>  <td>BF</td><br>  <td>Branded Fares</td><br></tr><br><tr><br>  <td>BG</td><br>  <td>Baggage</td><br></tr><br><tr><br>  <td>CO</td><br>  <td>Carbon Offset</td><br></tr><br><tr><br>  <td>FF</td><br>  <td>Frequent Flyer</td><br></tr><br><tr><br>  <td>GT</td><br>  <td>Ground Transportation and Non Air Services</td><br></tr><br><tr><br>  <td>IE</td><br>  <td>In-flight entertainment</td><br></tr><br><tr><br>  <td>LG</td><br>  <td>Lounge</td><br></tr><br><tr><br>  <td>MD</td><br>  <td>Medical</td><br></tr><br><tr><br>  <td>ML</td><br>  <td>Meal/Beverage</td><br></tr><br><tr><br>  <td>PT</td><br>  <td>Pets</td><br></tr><br><tr><br>  <td>RO</td><br>  <td>Rule Override *</td><br></tr><br><tr><br>  <td>SA</td><br>  <td>Pre-reserved Seat Assignment</td><br></tr><br><tr><br>  <td>SB</td><br>  <td>Standby</td><br></tr><br><tr><br>  <td>ST</td><br>  <td>Store</td><br></tr><br><tr><br>  <td>TS</td><br>  <td>Travel Services</td><br></tr><br><tr><br>  <td>UN</td><br>  <td>Unaccompanied Travel (Escort)</td><br></tr><br><tr><br>  <td>UP</td><br>  <td>Upgrades</td><br></tr><br><tr><br>  <td>UU</td><br>  <td>Unaccompanied Travel (Unescorted)</td><br></tr><br></table><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`<br> |
| `subgroup` | `str` | Required | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `rfic_code` | `str` | Optional | <table><br><thead><br>  <tr><br>    <th>RFIC</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>A</td><br>    <td>Air Transportation</td><br>  </tr><br>  <tr><br>    <td>B</td><br>    <td>Surface Transportation /Non Air Services</td><br>  </tr><br>  <tr><br>    <td>C</td><br>    <td>Baggage</td><br>  </tr><br>  <tr><br>    <td>D</td><br>    <td>Financial Impact</td><br>  </tr><br>  <tr><br>    <td>E</td><br>    <td>Airport Services</td><br>  </tr><br>  <tr><br>    <td>F</td><br>    <td>Merchandise</td><br>  </tr><br>  <tr><br>    <td>G</td><br>    <td>In-flight Services</td><br>  </tr><br>  <tr><br>    <td>H</td><br>    <td>Reserved for future use</td><br>  </tr><br>  <tr><br>    <td>I</td><br>    <td>Individual Airline Use</td><br>  </tr><br></tbody><br></table><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `1`<br> |
| `descriptions` | `Dict[str, str]` | Optional | Ancillary description codes defined by IATA. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "subcode": "0MJ",
  "group": "BG",
  "subgroup": "CY",
  "rficCode": "A",
  "descriptions": {
    "10": "Up to 22 lb/10 kg",
    "80": "Between 80 li/201 lcm and 109 li/277 lcm"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

