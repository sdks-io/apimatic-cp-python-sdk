
# Address Verification Status

Address Verification Status (AVS)

<table>
<thead>
  <tr>
    <th>AVS Status</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>MATCH</td>
    <td>Both address or postal code match</td>
  </tr>
  <tr>
    <td>PARTIAL_MATCH_POSTAL_CODE_ONLY</td>
    <td>postal code matches but address does not</td>
  </tr>
  <tr>
    <td>PARTIAL_MATCH_ADDRESS_ONLY</td>
    <td>address matches but postal code does not</td>
  </tr>
  <tr>
    <td>FAILURE</td>
    <td>neither address or postal code match</td>
  </tr>
  <tr>
    <td>UNAVAILABLE</td>
    <td>AVS is unavailable for card/country</td>
  </tr>
</tbody>
</table>


## Enumeration

`AddressVerificationStatus`

## Fields

| Name |
|  --- |
| `MATCH` |
| `PARTIAL_MATCH_POSTAL_CODE_ONLY` |
| `PARTIAL_MATCH_ADDRESS_ONLY` |
| `FAILURE` |
| `UNAVAILABLE` |

## Example

```
MATCH
```

