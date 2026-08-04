
# Document Search Request

Request body for `POST /documents/search`. Composes `DocumentSearchFilterItem` entries under `filters`, plus paging fields. Document search is not sortable. See [Searching](page:concepts/searching) for the two-step search pattern and [Filtering & Sorting](page:concepts/filtering-sorting) for the comparison semantics.

*This model accepts additional fields of type Any.*

## Structure

`DocumentSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scope` | `str` | Required | Scope token identifying the target. Must be a valid user token (`user-*`). |
| `scope_type` | `str` | Required | Indicates the type of value in the `scope` field. For this endpoint, only `TOKEN` is supported. |
| `filters` | [`List[DocumentSearchFilterItem]`](../../doc/models/document-search-filter-item.md) | Required | Filter criteria. Multiple filters are ANDed together. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.document_search_request import DocumentSearchRequest

document_search_request = DocumentSearchRequest(
    scope='user-9051a6a6-1c86-4666-8f93-79251ce7039d',
    scope_type='TOKEN',
    filters=[],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

