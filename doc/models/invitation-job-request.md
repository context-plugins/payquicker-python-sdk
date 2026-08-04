
# Invitation Job Request

A batch invitation job consisting of one or more invitations.

*This model accepts additional fields of type Any.*

## Structure

`InvitationJobRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `items` | List[[_IndividualUserInvitation](../../doc/models/individual-user-invitation.md) \| [_BusinessUserInvitation](../../doc/models/business-user-invitation.md)] | Required | A single invitation item within a batch invitation job. Supports mixed individual and business invitations via anyOf. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.address_object import AddressObject
from pqapiv2.models.business_user_invitation import BusinessUserInvitation
from pqapiv2.models.individual_user_invitation import IndividualUserInvitation
from pqapiv2.models.invitation_job_request import InvitationJobRequest
from pqapiv2.models.phone_number_object import PhoneNumberObject
from pqapiv2.models.user_type import UserType
from pqapiv2.models.user_type_1 import UserType1

invitation_job_request = InvitationJobRequest(
    items=[
        IndividualUserInvitation(
            program_token='prog-15945a09-4e81-e758-ef04-c774fc30efc8',
            program_user_id='PQAPI-be274f843384f544c5ae0463a7fd87bc',
            email='marcel74@payquicker.testinator.com',
            issue_card=False,
            user_type=UserType.INDIVIDUAL,
            notify_user=True,
            first_name='Marcel',
            last_name='Glover',
            date_of_birth=dateutil.parser.parse('1985-04-15').date(),
            gender='gender6',
            language='en-US',
            country_of_birth='US',
            country_of_nationality='US',
            addresses=[
                AddressObject(
                    address_type='RESIDENTIAL',
                    address_line_1='2083 Crona Walks',
                    city='Deangelomouth',
                    region='VA',
                    postal_code='51456',
                    country='US'
                )
            ],
            phone_numbers=[
                PhoneNumberObject(
                    number='+15852282715',
                    country='US',
                    number_type='MOBILE'
                )
            ],
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        BusinessUserInvitation(
            program_token='prog-15945a09-4e81-e758-ef04-c774fc30efc8',
            program_user_id='PQAPI-04567a8983e1a44a1c8d1e02ab3f9b21',
            email='ops@acmemerch.com',
            issue_card=False,
            user_type=UserType1.BUSINESS,
            notify_user=True,
            first_name='Marcel',
            last_name='Glover',
            date_of_birth=dateutil.parser.parse('1985-04-15').date(),
            contact_role='AUTHORIZED_SIGNER',
            business_name='ACME Merchandise LLC',
            language='en-US',
            addresses=[
                AddressObject(
                    address_type='BUSINESS',
                    address_line_1='9307 Kris Haven',
                    city='New Darrion',
                    region='SC',
                    postal_code='65707',
                    country='US'
                )
            ],
            phone_numbers=[
                PhoneNumberObject(
                    number='+15852282715',
                    country='US',
                    number_type='BUSINESS'
                )
            ],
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

