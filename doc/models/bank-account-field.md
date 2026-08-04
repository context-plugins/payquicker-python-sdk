
# Bank Account Field

One or more required fields, as discovered by `POST /instruments/requirements/search` for the (country, currency) combination of the bank account.

*This model accepts additional fields of type Any.*

## Structure

`BankAccountField`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Required | Classifies bank account [field types](page:additional-api-information/bank-account-field-types) |
| `value` | `str` | Required | Value for the bank account field |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_field import BankAccountField

bank_account_field = BankAccountField(
    key='BANK_ACH_ABA',
    value='string',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

