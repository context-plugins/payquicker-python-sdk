
# User Doc Req Item Docs Items Metadata Items

A localized field-name + field-type entry attached to a document item in a document-requirements response. Used by client UIs to render localized labels and validate values for each required document field. See [Documents](page:resources/documents).

*This model accepts additional fields of type Any.*

## Structure

`UserDocReqItemDocsItemsMetadataItems`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data_type` | `str` | Optional | Data type of the metadata field |
| `field_type` | `str` | Optional | Type of the metadata field |
| `name` | `str` | Optional | Localized name for the metadata field, in the language specified by the request's Accept-Language header. Falls back to en-US if the requested language is unavailable. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.user_doc_req_item_docs_items_metadata_items import UserDocReqItemDocsItemsMetadataItems

user_doc_req_item_docs_items_metadata_items = UserDocReqItemDocsItemsMetadataItems(
    data_type='string',
    field_type='string',
    name='string',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

