
# User Ewallet

Create or update an electronic-wallet [Instrument](page:resources/instruments) for a payee (the `instrumentType` discriminator must be `EWALLET`). Include `userToken` to address the payee. Required fields vary by provider and country — discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types).

*This model accepts additional fields of type Any.*

## Structure

`UserEwallet`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrument_type` | [`InstrumentType1`](../../doc/models/instrument-type-1.md) | Required | Discriminator value identifying this as an electronic wallet instrument. |
| `user_token` | `str` | Required | User token identifying the target user. |
| `mtype` | `str` | Required | Provider type of an electronic-wallet [Instrument](page:resources/instruments) — identifies which third-party wallet network the destination uses (e.g., `PAYPAL`, `VENMO`, `AIRTEL_MONEY`). Available providers depend on the payee's country and the program's configuration; discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types) for the rails reference. |
| `country` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `currency` | `str` | Required | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `fields` | [`List[EwalletField]`](../../doc/models/ewallet-field.md) | Required | Required electronic wallet fields as determined by requirements |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.ewallet_field import EwalletField
from pqapiv2.models.instrument_type_1 import InstrumentType1
from pqapiv2.models.user_ewallet import UserEwallet

user_ewallet = UserEwallet(
    instrument_type=InstrumentType1.EWALLET,
    user_token='user-b753b5c5-8c95-45ed-9348-68d646043301',
    mtype='ORANGE_MONEY',
    country='LR',
    currency='USD',
    fields=[
        EwalletField(
            key='GOVERNMENT_ID',
            value='012345678',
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

