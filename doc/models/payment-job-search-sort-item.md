
# Payment Job Search Sort Item

A single sort row inside a `POST /jobs/payments/search` request body's `sort` array. The `field` value comes from `PaymentJobSearchSortField`; `direction` is `ASC` or `DESC` (see [Filtering & Sorting](page:concepts/filtering-sorting)). Exactly one sort row is supported. See [`Payment Job Search Fields`](page:additional-api-information/payment-job-search-fields#sort-fields) for the catalog of sortable fields.

*This model accepts additional fields of type Any.*

## Structure

`PaymentJobSearchSortItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Sortable fields for payment job search. |
| `direction` | `str` | Required | Sort direction. Defaults to descending.<br><br>**Default**: `"DESC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.payment_job_search_sort_item import PaymentJobSearchSortItem

payment_job_search_sort_item = PaymentJobSearchSortItem(
    field='CREATED_AT',
    direction='DESC',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

