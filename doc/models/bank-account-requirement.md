
# Bank Account Requirement

Classifies the bank-account information required for a given (country, currency) combination.

*This model accepts additional fields of type Any.*

## Structure

`BankAccountRequirement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `str` | Optional | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `fee` | [`FeeConfiguration`](../../doc/models/fee-configuration.md) | Optional | Fee configuration including category and distribution details. All monetary fields within this object (`totalAmount`, `transactionAmount`, `valueAmount`, and the `amount` on each distribution entry) are **always non-negative** on responses. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative)) |
| `source_country` | `str` | Optional | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `source_currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `methods` | `List[str]` | Optional | Supported transfer method types for this requirement |
| `requirements` | [`List[BankAccountRequiredFields]`](../../doc/models/bank-account-required-fields.md) | Optional | Array of required fields for the bank account |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_required_fields import BankAccountRequiredFields
from pqapiv2.models.bank_account_requirement import BankAccountRequirement
from pqapiv2.models.bank_account_requirement_format import BankAccountRequirementFormat
from pqapiv2.models.bank_account_requirement_format_legend import BankAccountRequirementFormatLegend
from pqapiv2.models.bank_account_requirement_validator import BankAccountRequirementValidator
from pqapiv2.models.fee_configuration import FeeConfiguration

bank_account_requirement = BankAccountRequirement(
    country='US',
    currency='USD',
    fee=FeeConfiguration(),
    source_country='US',
    source_currency='USD',
    methods=[
        'ACH_TRANSFER'
    ],
    requirements=[
        BankAccountRequiredFields(
            format=BankAccountRequirementFormat(
                example='021000021',
                legend=[
                    BankAccountRequirementFormatLegend(
                        key='routing-number',
                        description='9-digit ABA routing number'
                    )
                ]
            ),
            requirement='BANK_ACH_ABA',
            description='ABA routing number',
            validators=[
                BankAccountRequirementValidator(
                    expression='9',
                    validator_type='LENGTH'
                )
            ]
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

