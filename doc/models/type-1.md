
# Type 1

Type of transaction that can be performed.

<table>
<tbody>
  <tr> <td>PAYMENT</td>
  <td>
  A standard payment transaction processed by CellPoint.
  <br/><br/>
  This is the default type and represents a typical payment flow.
  </td>
  </tr>
  <tr> <td>EXTERNAL</td>
  <td>
  An external transaction is one that is not processed by CellPoint,
  but by an external third-party.
  <br/><br/>
  CellPoint takes no part in this transaction and is not responsible for the state.
  <br/><br/>
  This type of transaction will purely be created as an indicator to our system and in our
  reporting applications, that a transaction has happened externally.
  <br/><br/>
  For the purposes of checking if an order is fully paid for, we will count external
  transactions towards the completion.
</td>
</tr>
</tbody>
</table>
> NOTE: By default, this will be a standard Payment.


## Enumeration

`Type1`

## Fields

| Name |
|  --- |
| `PAYMENT` |
| `EXTERNAL` |

## Example

```
PAYMENT
```

