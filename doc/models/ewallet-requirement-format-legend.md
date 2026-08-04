
# Ewallet Requirement Format Legend

Human-readable legend describing the format of a required electronic-wallet field.

*This model accepts additional fields of type Any.*

## Structure

`EwalletRequirementFormatLegend`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Optional | Placeholder key used in the format example |
| `description` | `str` | Optional | Localized requirement description for display purposes, in the language specified by the request's Accept-Language header. Falls back to en-US if the requested language is unavailable. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_requirement_format_legend import EwalletRequirementFormatLegend

ewallet_requirement_format_legend = EwalletRequirementFormatLegend(
    key='string',
    description='string',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

