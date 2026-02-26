
# Authorization Group 1

*This model accepts additional fields of type Any.*

## Structure

`AuthorizationGroup1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique id within the order for the authorization group.<br>If an authorization group exists, all line items must correspond to an appropriate authorization group. |
| `total_amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total amount of authorization. Should match the total when adding all line items with authorization group identifier. |
| `external_supplier` | `str` | Optional | Should only be specified for payments handled by an external supplier.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `100` |
| `statement_descriptor` | `str` | Optional | Statement descriptors to explain the charges or payments on bank statements. |
| `merchant` | `str` | Optional | Merchant configured for authorization group to be processed with.<br><br>> NOTE: By default if not passed, this will be the main merchant.<br><br># !!!! This is future documentation, for once we have multi-merchant payments. !!!!<br><br># <br><br># Passing different merchants in authorization groups will cause multi-merchant payments,<br><br># where money will be processed into different merchant accounts (MIDs).<br><br># <br><br># These sub-merchant must be configured on the main account in order to process with them. |
| `mtype` | [`Type1`](../../doc/models/type-1.md) | Optional | Type of transaction that can be performed.<br><br><table><br><tbody><br>  <tr> <td>PAYMENT</td><br>  <td><br>  A standard payment transaction processed by CellPoint.<br>  <br/><br/><br>  This is the default type and represents a typical payment flow.<br>  </td><br>  </tr><br>  <tr> <td>EXTERNAL</td><br>  <td><br>  An external transaction is one that is not processed by CellPoint,<br>  but by an external third-party.<br>  <br/><br/><br>  CellPoint takes no part in this transaction and is not responsible for the state.<br>  <br/><br/><br>  This type of transaction will purely be created as an indicator to our system and in our<br>  reporting applications, that a transaction has happened externally.<br>  <br/><br/><br>  For the purposes of checking if an order is fully paid for, we will count external<br>  transactions towards the completion.<br></td><br></tr><br></tbody><br></table><br>> NOTE: By default, this will be a standard Payment.<br>**Default**: `"PAYMENT"`<br> |
| `transactions` | `List[str]` | Optional | List of payment transactions created against this authorization group.<br><br>Multiple transactions may exist in the case of split payment.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `skus` | `List[str]` | Optional | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "PACKAGE",
  "totalAmount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "externalSupplier": "AIG",
  "statementDescriptor": "Example Airways Flight",
  "merchant": "SUBMERCHANT_IDENTIFER",
  "type": "PAYMENT",
  "transactions": [
    "pay_a1b2c3d4e5f6g7h8i9j0k1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

