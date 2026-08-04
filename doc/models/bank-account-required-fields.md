
# Bank Account Required Fields

Classifies the required [bank account fields](page:additional-api-information/bank-account-field-types).

*This model accepts additional fields of type Any.*

## Structure

`BankAccountRequiredFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `format` | [`BankAccountRequirementFormat`](../../doc/models/bank-account-requirement-format.md) | Optional | Classifies the format (e.g., regex pattern, max length) of a required bank-account field. |
| `requirement` | `str` | Optional | Classifies bank account [field types](page:additional-api-information/bank-account-field-types) |
| `description` | `str` | Optional | Localized requirement description for display purposes, in the language specified by the request's Accept-Language header. Falls back to en-US if the requested language is unavailable. |
| `validators` | [`List[BankAccountRequirementValidator]`](../../doc/models/bank-account-requirement-validator.md) | Optional | Array of validation rules for this bank account field |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_required_fields import BankAccountRequiredFields
from pqapiv2.models.bank_account_requirement_format import BankAccountRequirementFormat
from pqapiv2.models.bank_account_requirement_format_legend import BankAccountRequirementFormatLegend
from pqapiv2.models.bank_account_requirement_validator import BankAccountRequirementValidator

bank_account_required_fields = BankAccountRequiredFields(
    format=BankAccountRequirementFormat(
        example='string',
        legend=[
            BankAccountRequirementFormatLegend(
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
    requirement='BANK_ACH_ABA',
    description='string',
    validators=[
        BankAccountRequirementValidator(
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

