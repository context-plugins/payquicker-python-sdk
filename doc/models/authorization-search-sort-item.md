
# Authorization Search Sort Item

A single sort row inside a `POST /authorizations/search` request body's `sort` array. The `field` value comes from `AuthorizationSearchSortField`; `direction` is `ASC` or `DESC` (see [Filtering & Sorting](page:concepts/filtering-sorting)). Exactly one sort row is supported. See [`Authorization Search Fields`](page:additional-api-information/authorization-search-fields#sort-fields) for the catalog of sortable fields.

*This model accepts additional fields of type Any.*

## Structure

`AuthorizationSearchSortItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Sortable fields for authorization search. |
| `direction` | `str` | Required | Sort direction. Defaults to descending.<br><br>**Default**: `"DESC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.authorization_search_sort_item import AuthorizationSearchSortItem

authorization_search_sort_item = AuthorizationSearchSortItem(
    field='CREATED_AT',
    direction='DESC',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

