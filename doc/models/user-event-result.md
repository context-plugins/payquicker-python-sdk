
# User Event Result

User event result response combining event object and metadata

*This model accepts additional fields of type Any.*

## Structure

`UserEventResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `event_status` | `str` | Required | Indicates the current status type of an [event](page:resources/events). See [Event Status Types](page:additional-api-information/event-status-types) for the full list of statuses. |
| `user_action` | `str` | Required | Action required from the user |
| `user_impact` | `str` | Required | Level of impact on the user |
| `user_event` | `str` | Required | Category of registration tied to a user [event](page:resources/events) — `WALLET_REGISTRATION` (electronic-wallet onboarding), `PREPAID_CARD_REGISTRATION` (prepaid-card onboarding), or `UPDATE_REGISTRATION` (a change to existing registration details). Used by the platform to group required actions surfaced to the payee during onboarding flows. See [Event Status Types](page:additional-api-information/event-status-types) for the lifecycle of each event. |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `meta` | [`MetadataItems`](../../doc/models/metadata-items.md) | Required | Metadata items including timezone, language, and version information |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.metadata_items import MetadataItems
from pqapiv2.models.navigation_link import NavigationLink
from pqapiv2.models.user_event_result import UserEventResult

user_event_result = UserEventResult(
    token='user-2bbfc967-d12e-4647-a887-d905172fb4bc',
    event_status='UNDEFINED',
    user_action='NO_ACTION',
    user_impact='NO_IMPACT',
    user_event='WALLET_REGISTRATION',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        'accept': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='POST',
            title='Accept Quote',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    meta=MetadataItems(
        timezone='UTC',
        language='en-US',
        version='2026.02.01',
        request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

