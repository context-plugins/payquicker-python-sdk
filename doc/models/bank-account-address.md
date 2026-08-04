
# Bank Account Address

Address information for the bank account

*This model accepts additional fields of type Any.*

## Structure

`BankAccountAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_1` | `str` | Required | Address Line 1<br><br>**Constraints**: *Maximum Length*: `255` |
| `address_2` | `str` | Optional | Second line of the street address<br><br>**Constraints**: *Maximum Length*: `255` |
| `address_3` | `str` | Optional | Third line of the street address<br><br>**Constraints**: *Maximum Length*: `255` |
| `city` | `str` | Required | City name with a maximum length of 50 characters<br><br>**Constraints**: *Maximum Length*: `50` |
| `region` | `str` | Optional | State, province, or region<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `str` | Required | Postal or ZIP code<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `50` |
| `country` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_address import BankAccountAddress

bank_account_address = BankAccountAddress(
    address_1='string',
    city='string',
    postal_code='nzl',
    country='US',
    address_2='string',
    address_3='string',
    region='string',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

