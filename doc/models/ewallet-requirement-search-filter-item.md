
# Ewallet Requirement Search Filter Item

A single filter row inside a `POST /instruments/requirements/search` request body's `filters` array. The `field` value comes from `EwalletRequirementSearchFilterField`; valid `comparison` values depend on the field's data type (see [Filtering & Sorting](page:concepts/filtering-sorting)). See [`Transfer Method Types`](page:additional-api-information/transfer-method-types) for the complete catalog of supported field names.

*This model accepts additional fields of type Any.*

## Structure

`EwalletRequirementSearchFilterItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Filterable fields for electronic wallet requirement search. |
| `comparison` | `str` | Required | Comparison operator for filter expressions.<br>Not all operators are valid for every field — see per-endpoint<br>documentation for operator restrictions. |
| `value` | `str` | Required | The filter value. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_requirement_search_filter_item import EwalletRequirementSearchFilterItem

ewallet_requirement_search_filter_item = EwalletRequirementSearchFilterItem(
    field='CURRENCY',
    comparison='EQUAL_TO',
    value='USD',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

