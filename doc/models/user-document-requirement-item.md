
# User Document Requirement Item

A single (country × document-type) entry returned by `POST /documents/requirements/search` — describes which documents a user from a given country must supply for KYC. See [Documents](page:resources/documents) and [KYC Enums](page:additional-api-information/kyc-enums).

*This model accepts additional fields of type Any.*

## Structure

`UserDocumentRequirementItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_of_birth` | `str` | Optional | Country where the user was born |
| `country_of_nationality` | `str` | Optional | Country of the user's nationality |
| `documents` | [`List[UserDocumentRequirementItemDocumentsItems]`](../../doc/models/user-document-requirement-item-documents-items.md) | Optional | Array of document items required for verification |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.user_doc_req_item_docs_items_metadata_items import UserDocReqItemDocsItemsMetadataItems
from pqapiv2.models.user_doc_req_item_docs_items_supplemental_docs_items import UserDocReqItemDocsItemsSupplementalDocsItems
from pqapiv2.models.user_document_requirement_item import UserDocumentRequirementItem
from pqapiv2.models.user_document_requirement_item_documents_items import UserDocumentRequirementItemDocumentsItems

user_document_requirement_item = UserDocumentRequirementItem(
    country_of_birth='string',
    country_of_nationality='string',
    documents=[
        UserDocumentRequirementItemDocumentsItems(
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
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

