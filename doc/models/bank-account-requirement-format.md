
# Bank Account Requirement Format

Classifies the format (e.g., regex pattern, max length) of a required bank-account field.

*This model accepts additional fields of type Any.*

## Structure

`BankAccountRequirementFormat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `example` | `str` | Optional | Example of a requirement generated from the validator(s) |
| `legend` | [`List[BankAccountRequirementFormatLegend]`](../../doc/models/bank-account-requirement-format-legend.md) | Optional | Array of legend items explaining field format placeholders |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_requirement_format import BankAccountRequirementFormat
from pqapiv2.models.bank_account_requirement_format_legend import BankAccountRequirementFormatLegend

bank_account_requirement_format = BankAccountRequirementFormat(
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
)
```

