
# Authorization Search Filter Item

A single filter row inside a `POST /authorizations/search` request body's `filters` array. The `field` value comes from `AuthorizationSearchFilterField`; valid `comparison` values depend on the field's data type (see [Filtering & Sorting](page:concepts/filtering-sorting)). See [`Authorization Search Fields`](page:additional-api-information/authorization-search-fields#filter-fields) for the complete catalog of supported field names.

*This model accepts additional fields of type Any.*

## Structure

`AuthorizationSearchFilterItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Filterable fields for authorization search. |
| `comparison` | `str` | Required | Comparison operator for filter expressions.<br>Not all operators are valid for every field — see per-endpoint<br>documentation for operator restrictions. |
| `value` | `str` | Required | The filter value. Dates should be ISO 8601 format. Monetary amounts should be numeric strings (e.g., "100.00"). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.authorization_search_filter_item import AuthorizationSearchFilterItem

authorization_search_filter_item = AuthorizationSearchFilterItem(
    field='CREATED_AT',
    comparison='GREATER_THAN',
    value='2024-01-01T00:00:00Z',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

