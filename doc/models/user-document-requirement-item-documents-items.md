
# User Document Requirement Item Documents Items

A document item nested inside a `UserDocumentRequirementItem` — includes example images, accepted file formats, and per-field metadata. See [Documents](page:resources/documents).

*This model accepts additional fields of type Any.*

## Structure

`UserDocumentRequirementItemDocumentsItems`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `example_image` | `str` | Optional | Full path of the URI used for this object |
| `supplemental_documents` | [`List[UserDocReqItemDocsItemsSupplementalDocsItems]`](../../doc/models/user-doc-req-item-docs-items-supplemental-docs-items.md) | Optional | Additional documents that may be required |
| `metadata` | [`List[UserDocReqItemDocsItemsMetadataItems]`](../../doc/models/user-doc-req-item-docs-items-metadata-items.md) | Optional | Metadata fields for the document |
| `status` | `str` | Optional | Review status of a [Document](page:resources/documents) submitted for KYC or business verification — values progress from `NOT_PROVIDED` → `PROVIDED` → `UNDER_REVIEW` → `APPROVED` or `REJECTED`. See [Document Status Types](page:additional-api-information/document-status-types) for the full list and meaning of each value. |
| `mtype` | `str` | Optional | Kind of [document](page:resources/documents) being uploaded — for example, government ID, proof of address, business registration. Required document types vary by user country and scenario; discover them via `POST /documents/requirements/search`. See [KYC Enums](page:additional-api-information/kyc-enums) for the full value list. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.user_doc_req_item_docs_items_metadata_items import UserDocReqItemDocsItemsMetadataItems
from pqapiv2.models.user_doc_req_item_docs_items_supplemental_docs_items import UserDocReqItemDocsItemsSupplementalDocsItems
from pqapiv2.models.user_document_requirement_item_documents_items import UserDocumentRequirementItemDocumentsItems

user_document_requirement_item_documents_items = UserDocumentRequirementItemDocumentsItems(
    example_image='string',
    supplemental_documents=[
        UserDocReqItemDocsItemsSupplementalDocsItems(
            example_image='string',
            status='NOT_PROVIDED',
            mtype='UNDEFINED',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    metadata=[
        UserDocReqItemDocsItemsMetadataItems(
            data_type='string',
            field_type='string',
            name='string',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    status='NOT_PROVIDED',
    mtype='UNDEFINED',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

