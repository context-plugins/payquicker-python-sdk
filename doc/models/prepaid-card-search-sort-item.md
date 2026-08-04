
# Prepaid Card Search Sort Item

A single sort row inside a `POST /prepaid-cards/search` request body's `sort` array. The `field` value comes from `PrepaidCardSearchSortField`; `direction` is `ASC` or `DESC` (see [Filtering & Sorting](page:concepts/filtering-sorting)). Exactly one sort row is supported. See [`Prepaid Card Search Fields`](page:additional-api-information/prepaid-card-search-fields#sort-fields) for the catalog of sortable fields.

*This model accepts additional fields of type Any.*

## Structure

`PrepaidCardSearchSortItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Sortable fields for prepaid card search. |
| `direction` | `str` | Required | Sort direction. Defaults to descending.<br><br>**Default**: `"DESC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.prepaid_card_search_sort_item import PrepaidCardSearchSortItem

prepaid_card_search_sort_item = PrepaidCardSearchSortItem(
    field='CREATED_AT',
    direction='DESC',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

