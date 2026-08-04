
# Bank Account Object

A bank-account [Instrument](page:resources/instruments) destination registered on a user or company, returned with HATEOAS navigation links. The complementary creation/update model is `UserBankAccount` for payee instruments and `CompanyBankAccount` for program instruments. See [Instruments](page:resources/instruments) and [Bank Account Types](page:additional-api-information/bank-account-types).

*This model accepts additional fields of type Any.*

## Structure

`BankAccountObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Token identifying the destination of funds — a bank-account or electronic-wallet [Instrument](page:resources/instruments), or a [Prepaid Card](page:resources/prepaid-cards). Prefix `dest-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^(acct\|dest\|user)-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `instrument_type` | [`InstrumentType`](../../doc/models/instrument-type.md) | Required | Discriminator value identifying this as a bank account instrument.<br><br>**Default**: `"BANK"` |
| `purpose` | `str` | Required | Ownership category of a bank-account [Instrument](page:resources/instruments) — `PERSONAL` (held by an individual payee) or `BUSINESS` (held by an entity). Determines applicable KYC and reporting rules. See [Bank Account Types](page:additional-api-information/bank-account-types) for the value list. |
| `country` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `currency` | `str` | Required | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list. |
| `address` | [`BankAccountAddress`](../../doc/models/bank-account-address.md) | Optional | Address information for the bank account |
| `created_at` | `datetime` | Required | Date and time when the resource was created. ISO 8601 format. |
| `description` | `str` | Optional | User-supplied description of the bank account for reference |
| `fields` | [`List[BankAccountField]`](../../doc/models/bank-account-field.md) | Required | Array of bank account fields and values |
| `status` | `str` | Required | Current verification status of a bank-account [Instrument](page:resources/instruments) — for example, the account is awaiting validation, has been approved, or is under compliance hold. See [Bank Account Types](page:additional-api-information/bank-account-types) for the value list. |
| `mtype` | `str` | Required | Financial purpose of a bank-account [Instrument](page:resources/instruments) — for example, `CHECKING`, `SAVINGS`. See [Bank Account Types](page:additional-api-information/bank-account-types) for the full list. |
| `method` | `str` | Required | Underlying rail used to settle a `transferType: TRANSFER` to a bank-account or electronic-wallet [Instrument](page:resources/instruments). Examples: `IACH` (international ACH), `WIRE`, `LOCAL`. Available methods depend on the destination's country and currency — discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types) for the full list. |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.bank_account_address import BankAccountAddress
from pqapiv2.models.bank_account_field import BankAccountField
from pqapiv2.models.bank_account_object import BankAccountObject
from pqapiv2.models.instrument_type import InstrumentType
from pqapiv2.models.navigation_link import NavigationLink

bank_account_object = BankAccountObject(
    token='dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
    instrument_type=InstrumentType.BANK,
    purpose='PERSONAL',
    country='US',
    currency='USD',
    created_at=dateutil.parser.parse('2026-05-02T22:56:03.0000000Z'),
    fields=[
        BankAccountField(
            key='BANK_BBAN',
            value='****4234',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        BankAccountField(
            key='BANK_ACH_ABA',
            value='****1863',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        BankAccountField(
            key='BENEFICIARY_NAME',
            value='Maybelle Volkman',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        BankAccountField(
            key='BANK_NAME',
            value='Central City Bank',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    status='VERIFIED',
    mtype='CHECKING',
    method='US_SAMEDAY_IACH',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/instruments/dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    address=BankAccountAddress(
        address_1=None,
        city=None,
        postal_code=None,
        country=None
    ),
    description='Primary personal checking account',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

