
# Ewallet Requirement Format

*This model accepts additional fields of type Any.*

## Structure

`EwalletRequirementFormat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `example` | `str` | Optional | Example of a requirement generated from the validator(s) |
| `legend` | [`List[EwalletRequirementFormatLegend]`](../../doc/models/ewallet-requirement-format-legend.md) | Optional | Array of legend items explaining field format placeholders |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_requirement_format import EwalletRequirementFormat
from pqapiv2.models.ewallet_requirement_format_legend import EwalletRequirementFormatLegend

ewallet_requirement_format = EwalletRequirementFormat(
    example='string',
    legend=[
        EwalletRequirementFormatLegend(
            key='string',
            description='string',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

