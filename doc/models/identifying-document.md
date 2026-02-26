
# Identifying Document

Documents that identify an individual.

*This model accepts additional fields of type Any.*

## Structure

`IdentifyingDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`IdentifyingDocumentType`](../../doc/models/identifying-document-type.md) | Required | Identification document types. |
| `number` | `str` | Required | Identification number.<br><br>**Constraints**: *Maximum Length*: `100` |
| `description` | `str` | Optional | Optional description or more information about the document. |
| `issuing_country` | `str` | Optional | Country where identifying document was issued.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuing_authority` | `str` | Optional | Authority that issued the identifying document. |
| `nationality` | `str` | Optional | Country that person belongs to via origin, birth, or naturalization.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `place_of_birth` | `str` | Optional | - |
| `issue_date` | `date` | Optional | Issue date of identifying document.<br><br>Format ISO-8601: YYYY-MM-DD |
| `expiry_date` | `date` | Optional | Expiry date of identification.<br><br>Format ISO-8601: YYYY-MM-DD |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "PASSPORT",
  "number": "010101011",
  "description": "Description for the document",
  "issuingCountry": "US",
  "issuingAuthority": "United States Department of State",
  "nationality": "US",
  "placeOfBirth": "NEW YORK, U.S.A.",
  "issueDate": "2000-01-01",
  "expiryDate": "2099-12-31",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

