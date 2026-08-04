
# Invitation Search Filter Item

A single filter row inside a `POST /invitations/search` request body's `filters` array. The `field` value comes from `InvitationSearchFilterField`; valid `comparison` values depend on the field's data type (see [Filtering & Sorting](page:concepts/filtering-sorting)). See [`Invitation Search Fields`](page:additional-api-information/invitation-search-fields#filter-fields) for the complete catalog of supported field names.

*This model accepts additional fields of type Any.*

## Structure

`InvitationSearchFilterItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Filterable fields for invitation search. |
| `comparison` | `str` | Required | Comparison operator for filter expressions.<br>Not all operators are valid for every field — see per-endpoint<br>documentation for operator restrictions. |
| `value` | `str` | Required | The filter value. Dates should be ISO 8601 format. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.invitation_search_filter_item import InvitationSearchFilterItem

invitation_search_filter_item = InvitationSearchFilterItem(
    field='STATUS',
    comparison='EQUAL_TO',
    value='PENDING',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

