
# Document Requirement Search Request

Request body for `POST /documents/requirements/search`. Composes `DocumentRequirementSearchFilterItem` entries under `filters`, plus paging fields. Document requirement search is not sortable. See [Searching](page:concepts/searching) for the two-step search pattern and [Filtering & Sorting](page:concepts/filtering-sorting) for the comparison semantics.

*This model accepts additional fields of type Any.*

## Structure

`DocumentRequirementSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scope` | `str` | Required | Scope token identifying the target. Must be a valid user token (`user-*`). |
| `scope_type` | `str` | Required | Indicates the type of value in the `scope` field. For this endpoint, only `TOKEN` is supported. |
| `filters` | [`List[DocumentRequirementSearchFilterItem]`](../../doc/models/document-requirement-search-filter-item.md) | Required | Filter criteria. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.document_requirement_search_filter_item import DocumentRequirementSearchFilterItem
from pqapiv2.models.document_requirement_search_request import DocumentRequirementSearchRequest

document_requirement_search_request = DocumentRequirementSearchRequest(
    scope='user-9051a6a6-1c86-4666-8f93-79251ce7039d',
    scope_type='TOKEN',
    filters=[
        DocumentRequirementSearchFilterItem(
            field='COUNTRY',
            comparison='EQUAL_TO',
            value='US',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

