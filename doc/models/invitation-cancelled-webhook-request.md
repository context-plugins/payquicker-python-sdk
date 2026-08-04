
# Invitation Cancelled Webhook Request

*This model accepts additional fields of type Any.*

## Structure

`InvitationCancelledWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `event_type` | [`WebhookNamespaces`](../../doc/models/webhook-namespaces.md) | Required | Namespaced event identifier on a webhook delivery — encodes the resource and lifecycle action in a single dotted token (e.g., `BANKACCOUNTS.CREATED`, `PAYMENTS.UPDATED.STATUS.COMPLETE`, `USERS.UPDATED.STATUS.REGISTRATIONCOMPLETE`). Client handlers route on this value to dispatch to per-event business logic. See the [Webhooks](page:concepts/available-webhooks) catalog for the full per-program-type matrix and [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency semantics. |
| `payload` | [`InvitationBase`](../../doc/models/invitation-base.md) | Required | Invitation — the onboarding artifact a Hosted Portal program uses to bring a new payee onto the platform. Carries the invitation key and URL (sent to the prospective payee), the program assignment, the payee's identifying details (`programUserId` + `email`, optional name and address), and a registration-status that tracks the payee's progress from invitation through completed registration. Token prefix `invt-`. **Invitations are a Hosted Portal concept only** — API Gateway programs create users directly via `POST /users`. See [Invitations](page:resources/invitations) and [Onboard Users](page:howtos/onboard-users). |
| `timestamp` | `datetime` | Required | Webhook event timestamp. |
| `meta` | [`WebhookMetadata`](../../doc/models/webhook-metadata.md) | Required | Metadata wrapper returned on every webhook delivery — carries the event namespace, delivery ID, signature inputs, and timestamp. See [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency / replay-attack handling. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.address_object import AddressObject
from pqapiv2.models.invitation_base import InvitationBase
from pqapiv2.models.invitation_cancelled_webhook_request import InvitationCancelledWebhookRequest
from pqapiv2.models.phone_number_object import PhoneNumberObject
from pqapiv2.models.webhook_metadata import WebhookMetadata
from pqapiv2.models.webhook_metadata_items import WebhookMetadataItems
from pqapiv2.models.webhook_namespaces import WebhookNamespaces

invitation_cancelled_webhook_request = InvitationCancelledWebhookRequest(
    event_type=WebhookNamespaces.BANKACCOUNTS_CREATED,
    payload=InvitationBase(
        program_token='prog-15945a09-4e81-e758-ef04-c774fc30efc8',
        key='<INVITATION_KEY>',
        url='https://tenant.mypayquicker.build/Welcome?invitationId=<INVITATION_KEY>',
        status='PENDING',
        registration_status='NOT_STARTED',
        created_at=dateutil.parser.parse('2026-03-25T12:03:09.0000000Z'),
        program_user_id='00f1537c-963e-4b9a-98ce-c496255002d5',
        email='marcel74@payquicker.testinator.com',
        token='invt-7f09b8e6-59d3-4c53-8a6f-8cdb1403b97d',
        currency='USD',
        user_token='user-18773ac9-83f9-4ef2-9964-71063789cad3',
        notify_user=False,
        issue_card=False,
        first_name='Marcel',
        last_name='Glover',
        language='en-US',
        user_type='INDIVIDUAL',
        date_of_birth=dateutil.parser.parse('1985-04-15').date(),
        addresses=[
            AddressObject(
                address_type='RESIDENTIAL',
                address_line_1='2083 Crona Walks',
                city='Deangelomouth',
                region='VA',
                postal_code='51456',
                country='US',
                address_line_2='Suite 443'
            )
        ],
        phone_numbers=[
            PhoneNumberObject(
                number='+15852282715',
                country='US',
                number_type='MOBILE'
            )
        ],
        primary_user_token='user-19543ac9-83f9-4ef2-9964-71063789d0e1',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    timestamp=dateutil.parser.parse('2026-02-07T22:23:10Z'),
    meta=WebhookMetadata(
        meta=WebhookMetadataItems(
            timezone='UTC',
            language='en-US',
            version='2026.02.01',
            additional_properties={
                'requestRef': jsonpickle.decode('"20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh"')
            }
        ),
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

