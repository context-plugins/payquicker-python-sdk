
# Address Object

A structured address with a type classifier.

*This model accepts additional fields of type Any.*

## Structure

`AddressObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_type` | `str` | Required | Classifies the address kind on a [User](page:resources/users) profile — `RESIDENTIAL` (where the payee lives, used for KYC), `MAILING` (where physical mail and plastic cards are sent), or `BUSINESS` (the registered address of a business-type user). Most user records carry a residential address and may add mailing or business addresses as needed. |
| `address_line_1` | `str` | Required | Address Line 1<br><br>**Constraints**: *Maximum Length*: `255` |
| `address_line_2` | `str` | Optional | Second line of the street address<br><br>**Constraints**: *Maximum Length*: `255` |
| `address_line_3` | `str` | Optional | Third line of the street address<br><br>**Constraints**: *Maximum Length*: `255` |
| `city` | `str` | Required | City name with a maximum length of 50 characters<br><br>**Constraints**: *Maximum Length*: `50` |
| `region` | `str` | Required | State, province, or region<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `str` | Required | Postal or ZIP code<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `50` |
| `country` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.address_object import AddressObject

address_object = AddressObject(
    address_type='RESIDENTIAL',
    address_line_1='2083 Crona Walks',
    city='Deangelomouth',
    region='VA',
    postal_code='51456',
    country='US',
    address_line_2='Suite 443',
    address_line_3='Deangelomouth VA  51456',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

