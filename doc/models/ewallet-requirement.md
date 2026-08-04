
# Ewallet Requirement

Classifies the electronic-wallet information required for a given (country, currency, wallet-type) combination.

*This model accepts additional fields of type Any.*

## Structure

`EwalletRequirement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `electronic_wallet_type` | `str` | Optional | Provider type of an electronic-wallet [Instrument](page:resources/instruments) — identifies which third-party wallet network the destination uses (e.g., `PAYPAL`, `VENMO`, `AIRTEL_MONEY`). Available providers depend on the payee's country and the program's configuration; discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types) for the rails reference. |
| `country` | `str` | Optional | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `fee` | [`FeeConfiguration`](../../doc/models/fee-configuration.md) | Optional | Fee configuration including category and distribution details. All monetary fields within this object (`totalAmount`, `transactionAmount`, `valueAmount`, and the `amount` on each distribution entry) are **always non-negative** on responses. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative)) |
| `source_country` | `str` | Optional | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `source_currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `requirements` | [`List[EwalletRequiredFields]`](../../doc/models/ewallet-required-fields.md) | Optional | Array of required fields for the electronic wallet |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_required_fields import EwalletRequiredFields
from pqapiv2.models.ewallet_requirement import EwalletRequirement
from pqapiv2.models.ewallet_requirement_format import EwalletRequirementFormat
from pqapiv2.models.ewallet_requirement_format_legend import EwalletRequirementFormatLegend
from pqapiv2.models.ewallet_requirement_validator import EwalletRequirementValidator
from pqapiv2.models.fee_configuration import FeeConfiguration

ewallet_requirement = EwalletRequirement(
    electronic_wallet_type='PAYPAL',
    country='US',
    currency='USD',
    fee=FeeConfiguration(),
    source_country='US',
    source_currency='USD',
    requirements=[
        EwalletRequiredFields(
            format=EwalletRequirementFormat(
                example='alberta.purdy@payquicker.testinator.com',
                legend=[
                    EwalletRequirementFormatLegend(
                        key='email',
                        description='Email address registered with PayPal'
                    )
                ]
            ),
            requirement='EWALLET_EMAIL',
            description='Email address registered with PayPal',
            validators=[
                EwalletRequirementValidator(
                    expression='^[^@\\s]+@[^@\\s]+$',
                    validator_type='REGEX'
                )
            ]
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

