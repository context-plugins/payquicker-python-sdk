
# Document Request

Request object for creating or updating a document with upload

*This model accepts additional fields of type Any.*

## Structure

`DocumentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_token` | `str` | Required | Auto-generated unique identifier representing a user, prefixed with `user-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^user-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `fields` | [`DocumentFields`](../../doc/models/document-fields.md) | Required | Document fields for creating or updating a document |
| `upload` | `Any` | Required | Document to be uploaded |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.document_details import DocumentDetails
from pqapiv2.models.document_fields import DocumentFields
from pqapiv2.models.document_request import DocumentRequest

document_request = DocumentRequest(
    user_token='user-2bbfc967-d12e-4647-a887-d905172fb4bc',
    fields=DocumentFields(
        fields=[
            DocumentDetails(
                key='EXPIRATION_DATE',
                value='string',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        ],
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    upload=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

