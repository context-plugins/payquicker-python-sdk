
# Invitation Job Search Sort Item

A single sort row inside a `POST /jobs/invitations/search` request body's `sort` array. The `field` value comes from `InvitationJobSearchSortField`; `direction` is `ASC` or `DESC` (see [Filtering & Sorting](page:concepts/filtering-sorting)). Exactly one sort row is supported. See [`Invitation Job Search Fields`](page:additional-api-information/invitation-job-search-fields#sort-fields) for the catalog of sortable fields.

*This model accepts additional fields of type Any.*

## Structure

`InvitationJobSearchSortItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Sortable fields for invitation job search. |
| `direction` | `str` | Required | Sort direction. Defaults to descending.<br><br>**Default**: `"DESC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.invitation_job_search_sort_item import InvitationJobSearchSortItem

invitation_job_search_sort_item = InvitationJobSearchSortItem(
    field='CREATED_AT',
    direction='DESC',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

