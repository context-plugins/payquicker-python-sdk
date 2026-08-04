
# Document Fields

Document fields for creating or updating a document

*This model accepts additional fields of type Any.*

## Structure

`DocumentFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | [`List[DocumentDetails]`](../../doc/models/document-details.md) | Optional | Array of document field key-value pairs |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.document_details import DocumentDetails
from pqapiv2.models.document_fields import DocumentFields

document_fields = DocumentFields(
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
)
```

