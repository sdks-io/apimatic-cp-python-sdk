# Notes

Manage notes

```python
notes_api = client.notes
```

## Class Name

`NotesApi`

## Methods

* [Create-Note](../../doc/controllers/notes.md#create-note)
* [Get-Note-by-Id](../../doc/controllers/notes.md#get-note-by-id)


# Create-Note

Create a new note for a payment.

```python
def create_note(self,
               body=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`NoteRequest`](../../doc/models/note-request.md) | Body, Optional | Request body containing the note details. |

## Requires scope

### cpdIssuedJWT

`notes:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```python
body = NoteRequest(
    entity_id='ord_1234567890',
    entity_type='TRANSACTION_EVENT',
    text='This is a note about the transaction.'
)

result = notes_api.create_note(
    body=body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Get-Note-by-Id

Retrieve a specific note by its ID.

```python
def get_note_by_id(self,
                  note_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note_id` | `str` | Template, Required | Unique identifier of the note.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^not_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`notes:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```python
note_id = 'not_s5raFzPCU3yqlVJiTcI7FN'

result = notes_api.get_note_by_id(note_id)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |

