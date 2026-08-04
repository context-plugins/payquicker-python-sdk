
# User Request

Polymorphic user request. The userType property identifies the user type and determines required fields and validation rules.

## Data Type

`IndividualUser | BusinessUser`

## Cases

| Type |
|  --- |
| [`IndividualUser`](../../../doc/models/individual-user.md) |
| [`BusinessUser`](../../../doc/models/business-user.md) |

## IndividualUser

### Initialization Code

#### Example

```python
value = IndividualUser(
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
            address_line_2='Suite 443'
        ),
        AddressObject(
            address_type='MAILING',
            address_line_1='9307 Kris Haven',
            city='New Darrion',
            region='SC',
            postal_code='65707',
            country='US',
            address_line_2='Suite 010'
        )
    ],
    phone_numbers=[
        PhoneNumberObject(
            number='+15852282715',
            country='US',
            number_type='PRIMARY'
        ),
        PhoneNumberObject(
            number='+15852282715',
            country='US',
            number_type='MOBILE'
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
    primary_user_token='user-19543ac9-83f9-4ef2-9964-71063789d0e1'
)
```

## BusinessUser

### Initialization Code

#### Example

```python
value = BusinessUser(
    program_token='prog-15945a09-4e81-e758-ef04-c774fc30efc8',
    program_user_id='PQAPI-04567a8983e1a44a1c8d1e02ab3f9b21',
    email='ops@acmemerch.com',
    first_name='Marcel',
    last_name='Glover',
    date_of_birth=dateutil.parser.parse('1985-04-15').date(),
    contact_role='AUTHORIZED_SIGNER',
    business_name='ACME Merchandise LLC',
    addresses=[
        AddressObject(
            address_type='BUSINESS',
            address_line_1='9307 Kris Haven',
            city='New Darrion',
            region='SC',
            postal_code='65707',
            country='US',
            address_line_2='Suite 010'
        ),
        AddressObject(
            address_type='MAILING',
            address_line_1='9307 Kris Haven',
            city='New Darrion',
            region='SC',
            postal_code='65707',
            country='US',
            address_line_2='Suite 010'
        )
    ],
    phone_numbers=[
        PhoneNumberObject(
            number='+15852282715',
            country='US',
            number_type='PRIMARY'
        )
    ],
    user_type=UserType3.BUSINESS,
    language='en-US'
)
```

