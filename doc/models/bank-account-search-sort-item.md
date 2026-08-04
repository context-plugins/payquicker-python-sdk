
# Bank Account Search Sort Item

A single sort row inside a `POST /bank-accounts/search` request body's `sort` array. The `field` value comes from `BankAccountSearchSortField`; `direction` is `ASC` or `DESC` (see [Filtering & Sorting](page:concepts/filtering-sorting)). Exactly one sort row is supported. See [`Bank Account Search Fields`](page:additional-api-information/bank-account-search-fields#sort-fields) for the catalog of sortable fields.

*This model accepts additional fields of type Any.*

## Structure

`BankAccountSearchSortItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Sortable fields for bank account search. |
| `direction` | `str` | Required | Sort direction. Defaults to descending.<br><br>**Default**: `"DESC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_search_sort_item import BankAccountSearchSortItem

bank_account_search_sort_item = BankAccountSearchSortItem(
    field='CREATED_AT',
    direction='DESC',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

