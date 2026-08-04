
# Individual User

Request for creating or updating an individual user

*This model accepts additional fields of type Any.*

## Structure

`IndividualUser`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `program_token` | `str` | Required | Auto-generated unique identifier representing a program, prefixed with prog-<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^prog-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `program_user_id` | `str` | Required | Program-assigned identifier for the user. Used by Hosted Portal programs (with `email`) to address payees in transactional and search bodies. See [Scope Discriminator](page:concepts/scope-discriminator).<br><br>**Constraints**: *Minimum Length*: `5`, *Maximum Length*: `100` |
| `email` | `str` | Required | Contact email address for the user account.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `100`, *Pattern*: `^.+@.+\..+` |
| `first_name` | `str` | Required | First name<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` |
| `last_name` | `str` | Required | Last name<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `100` |
| `date_of_birth` | `date` | Required | Date and time of birth in ISO 8601 format |
| `gender` | `str` | Optional | Gender as a user self-identifies. Optional on user creation; captured for KYC and reporting where required by jurisdiction. See [KYC Enums](page:additional-api-information/kyc-enums) for the full value list. |
| `language` | `str` | Optional | Language type in IETF's BCP 47 format. See [Supported Languages](page:additional-api-information/supported-languages) for the full list.<br><br>**Default**: `"en-US"` |
| `country_of_birth` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `country_of_nationality` | `str` | Required | ISO 3166-1 alpha-2 country code (two-letter, e.g., `US`, `GB`, `DE`). Used throughout the PayQuicker API in place of the full country name — for residential / mailing addresses on [Users](page:resources/users), for the registered country of [bank-account](page:resources/instruments) and [electronic-wallet](page:resources/instruments) instruments, and to gate which destinations / methods are available to a payee. See [Country Codes](page:additional-api-information/country-codes) for the supported list. |
| `tax_resident_status` | `str` | Optional | Tax-residency status of a user, used by the platform's tax-services pipeline (where the program enables it) and by jurisdictional reporting. See [KYC Enums](page:additional-api-information/kyc-enums) for the full value list. |
| `government_id_type` | `str` | Optional | Indicates the type of government ID submitted for user verification purposes. See [Government ID Types](page:additional-api-information/government-id-types) for the full list. |
| `government_id` | `str` | Optional | Government-issued identification number with a maximum length of 20 characters<br><br>**Constraints**: *Maximum Length*: `20` |
| `occupation_title` | `str` | Optional | Job title or occupation<br><br>**Constraints**: *Maximum Length*: `20` |
| `occupation_type` | `str` | Optional | Occupation category recorded on a [user](page:resources/users) profile. Used in KYC and reporting. See [KYC Enums](page:additional-api-information/kyc-enums) for the full value list. |
| `primary_user_token` | `str` | Optional | Auto-generated unique identifier representing a user, prefixed with `user-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^user-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `addresses` | [`List[AddressObject]`](../../doc/models/address-object.md) | Required | INDIVIDUAL requires RESIDENTIAL and MAILING. |
| `phone_numbers` | [`List[PhoneNumberObject]`](../../doc/models/phone-number-object.md) | Required | PRIMARY is required. |
| `user_type` | [`UserType2`](../../doc/models/user-type-2.md) | Required | Discriminator identifying this as an individual user. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.address_object import AddressObject
from pqapiv2.models.individual_user import IndividualUser
from pqapiv2.models.phone_number_object import PhoneNumberObject
from pqapiv2.models.user_type_2 import UserType2

individual_user = IndividualUser(
    program_token='prog-15945a09-4e81-e758-ef04-c774fc30efc8',
    program_user_id='PQAPI-be274f843384f544c5ae0463a7fd87bc',
    email='edd_glover44@payquicker.testinator.com',
    first_name='Edd',
    last_name='Glover',
    date_of_birth=dateutil.parser.parse('2000-05-03').date(),
    country_of_birth='US',
    country_of_nationality='US',
    addresses=[
        AddressObject(
            address_type='RESIDENTIAL',
            address_line_1='2083 Crona Walks',
            city='Deangelomouth',
            region='VA',
            postal_code='51456',
            country='US',
            address_line_2='Suite 443',
            address_line_3='addressLine38',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        AddressObject(
            address_type='MAILING',
            address_line_1='9307 Kris Haven',
            city='New Darrion',
            region='SC',
            postal_code='65707',
            country='US',
            address_line_2='Suite 010',
            address_line_3='addressLine38',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    phone_numbers=[
        PhoneNumberObject(
            number='+15852282715',
            country='US',
            number_type='PRIMARY',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        PhoneNumberObject(
            number='+15852282715',
            country='US',
            number_type='MOBILE',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    user_type=UserType2.INDIVIDUAL,
    gender='NOT_SPECIFIED',
    language='en-US',
    tax_resident_status='RESIDENT',
    government_id_type='SSN',
    government_id='123-45-6789',
    occupation_title='Software Engineer',
    occupation_type='TECHNOLOGY',
    primary_user_token='user-19543ac9-83f9-4ef2-9964-71063789d0e1',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

