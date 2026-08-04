
# Document Requirement Search Filter Item

A single filter row inside a `POST /documents/requirements/search` request body's `filters` array. The `field` value comes from `DocumentRequirementSearchFilterField`; valid `comparison` values depend on the field's data type (see [Filtering & Sorting](page:concepts/filtering-sorting)). See [`KYC Enums`](page:additional-api-information/kyc-enums) for the complete catalog of supported field names.

*This model accepts additional fields of type Any.*

## Structure

`DocumentRequirementSearchFilterItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | Filterable fields for document requirement search. |
| `comparison` | `str` | Required | Comparison operator for filter expressions.<br>Not all operators are valid for every field — see per-endpoint<br>documentation for operator restrictions. |
| `value` | `str` | Required | The filter value (e.g., KYC, NAME_CHANGE). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.document_requirement_search_filter_item import DocumentRequirementSearchFilterItem

document_requirement_search_filter_item = DocumentRequirementSearchFilterItem(
    field='COUNTRY',
    comparison='EQUAL_TO',
    value='US',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

