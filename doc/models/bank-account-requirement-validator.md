
# Bank Account Requirement Validator

Validator type that for the required bank account information.

*This model accepts additional fields of type Any.*

## Structure

`BankAccountRequirementValidator`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `validator_type` | `str` | Optional | Kind of validation rule attached to a required field on a bank-account or electronic-wallet [Instrument](page:resources/instruments) — `LENGTH` (field length constraints), `REGEX` (pattern match), `RANGE` (numeric range), `REQUIRED` (field must be present), or `UNDEFINED`. Returned by `POST /instruments/requirements/search` so client UIs can validate input before submission. See [Bank Account Field Types](page:additional-api-information/bank-account-field-types) for the field set these validators apply to. |
| `expression` | `str` | Required | Validation regular expression |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_requirement_validator import BankAccountRequirementValidator

bank_account_requirement_validator = BankAccountRequirementValidator(
    expression='string',
    validator_type='LENGTH',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

