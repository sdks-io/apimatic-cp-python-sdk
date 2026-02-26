
# Failure Module

Which business module the failure happened in.

<table>
  <thead>
    <tr>
      <th>Module</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PRE_AUTHORIZATION</td>
      <td>Failure happened during pre-authorization checks.</td>
    </tr>
    <tr>
      <td>PAYMENT_PROCESSOR</td>
      <td>Failure happened when processing the payment.</td>                          
    </tr>
    <tr>
      <td>FOREIGN_EXCHANGE</td>
      <td>Failure happened in foreign exchange (FX).</td>
    </tr>
    <tr>
      <td>THREE_D_SECURE</td>
      <td>Failure happened during 3DSecure flow.</td>
    </tr>
    <tr>
      <td>FRAUD</td>
      <td>Failure happened in fraud checks.</td>
    </tr>
  </tbody>
</table>


## Enumeration

`FailureModule`

## Fields

| Name |
|  --- |
| `PRE_AUTHORIZATION` |
| `PAYMENT_PROCESSOR` |
| `FOREIGN_EXCHANGE` |
| `THREE_D_SECURE` |
| `FRAUD` |

## Example

```
PAYMENT_PROCESSOR
```

