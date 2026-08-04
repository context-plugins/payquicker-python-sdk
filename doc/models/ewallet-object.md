
# Ewallet Object

An electronic-wallet [Instrument](page:resources/instruments) destination, returned with HATEOAS navigation links. The complementary creation/update model is `UserEwallet` for payee instruments and `CompanyEwallet` for program instruments. See [Instruments](page:resources/instruments).

*This model accepts additional fields of type Any.*

## Structure

`EwalletObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required, Read-only | Token identifying the destination of funds — a bank-account or electronic-wallet [Instrument](page:resources/instruments), or a [Prepaid Card](page:resources/prepaid-cards). Prefix `dest-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^(acct\|dest\|user)-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `instrument_type` | [`InstrumentType1`](../../doc/models/instrument-type-1.md) | Required | Discriminator value identifying this as an electronic wallet instrument.<br><br>**Default**: `"EWALLET"` |
| `mtype` | `str` | Required | Provider type of an electronic-wallet [Instrument](page:resources/instruments) — identifies which third-party wallet network the destination uses (e.g., `PAYPAL`, `VENMO`, `AIRTEL_MONEY`). Available providers depend on the payee's country and the program's configuration; discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types) for the rails reference. |
| `country` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `currency` | `str` | Required | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list. |
| `created_at` | `datetime` | Required, Read-only | Date and time when the resource was created. ISO 8601 format. |
| `fields` | [`List[EwalletField]`](../../doc/models/ewallet-field.md) | Optional | Array of electronic wallet fields and values |
| `status` | `str` | Required | Current verification status of an electronic-wallet [Instrument](page:resources/instruments). The status progresses from creation through provider verification — values mirror the bank-account status set (e.g., the wallet is awaiting validation, has been approved, or is under compliance hold). |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.ewallet_field import EwalletField
from pqapiv2.models.ewallet_object import EwalletObject
from pqapiv2.models.instrument_type_1 import InstrumentType1
from pqapiv2.models.navigation_link import NavigationLink

ewallet_object = EwalletObject(
    token='dest-9d5b926a-6d16-4371-9533-b9c87bb64258',
    instrument_type=InstrumentType1.EWALLET,
    mtype='ALIPAY',
    country='CN',
    currency='CNY',
    created_at=dateutil.parser.parse('2026-05-02T22:57:12.0000000Z'),
    status='VERIFIED',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/instruments/dest-9d5b926a-6d16-4371-9533-b9c87bb64258',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    fields=[
        EwalletField(
            key='GOVERNMENT_ID',
            value='****5678',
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

