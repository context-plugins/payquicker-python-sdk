
# Statement Search Filter Item

A single filter row inside a `POST /statements/search` request body's `filters` array. The `field` value comes from `StatementSearchFilterField`; valid `comparison` values depend on the field's data type (see [Filtering & Sorting](page:concepts/filtering-sorting)). See [`Statement Search Fields`](page:additional-api-information/statement-search-fields#filter-fields) for the complete catalog of supported field names.

*This model accepts additional fields of type Any.*

## Structure

`StatementSearchFilterItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Filterable fields for statement search. |
| `comparison` | `str` | Required | Comparison operator for filter expressions.<br>Not all operators are valid for every field — see per-endpoint<br>documentation for operator restrictions. |
| `value` | `str` | Required | The filter value. Dates should be ISO 8601 format. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.statement_search_filter_item import StatementSearchFilterItem

statement_search_filter_item = StatementSearchFilterItem(
    field='FROM',
    comparison='GREATER_THAN',
    value='2024-01-01',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

