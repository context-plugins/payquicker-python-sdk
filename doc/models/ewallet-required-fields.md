
# Ewallet Required Fields

Classifies the required electronic-wallet fields.

*This model accepts additional fields of type Any.*

## Structure

`EwalletRequiredFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `format` | [`EwalletRequirementFormat`](../../doc/models/ewallet-requirement-format.md) | Optional | - |
| `requirement` | `str` | Optional | Classifies the field types submitted when creating or updating an electronic-wallet [Instrument](page:resources/instruments) — for example, the wallet's account ID, the registered phone number, or the recipient name. Required fields vary by provider, country, and currency; discover them via `POST /instruments/requirements/search`. |
| `description` | `str` | Optional | Localized requirement description for display purposes, in the language specified by the request's Accept-Language header. Falls back to en-US if the requested language is unavailable. |
| `validators` | [`List[EwalletRequirementValidator]`](../../doc/models/ewallet-requirement-validator.md) | Optional | Array of validation rules for this electronic wallet field |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_required_fields import EwalletRequiredFields
from pqapiv2.models.ewallet_requirement_format import EwalletRequirementFormat
from pqapiv2.models.ewallet_requirement_format_legend import EwalletRequirementFormatLegend
from pqapiv2.models.ewallet_requirement_validator import EwalletRequirementValidator

ewallet_required_fields = EwalletRequiredFields(
    format=EwalletRequirementFormat(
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
    ),
    requirement='UNDEFINED',
    description='string',
    validators=[
        EwalletRequirementValidator(
            expression='string',
            validator_type='LENGTH',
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

