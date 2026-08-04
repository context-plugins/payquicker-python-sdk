
# Webhook Subscription Object

`WebhookSubscriptionBase` returned with HATEOAS navigation links — the form returned in API responses. See [Webhook Subscriptions](page:resources/webhook-subscriptions).

*This model accepts additional fields of type Any.*

## Structure

`WebhookSubscriptionObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required, Read-only | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `created_at` | `datetime` | Required, Read-only | Date and time when the resource was created. ISO 8601 format. |
| `last_updated` | `datetime` | Optional, Read-only | Date and time that the object was last updated |
| `url` | `str` | Required | Full path of the URI used for this object |
| `namespace` | [`WebhookNamespaces`](../../doc/models/webhook-namespaces.md) | Required | Namespaced event identifier on a webhook delivery — encodes the resource and lifecycle action in a single dotted token (e.g., `BANKACCOUNTS.CREATED`, `PAYMENTS.UPDATED.STATUS.COMPLETE`, `USERS.UPDATED.STATUS.REGISTRATIONCOMPLETE`). Client handlers route on this value to dispatch to per-event business logic. See the [Webhooks](page:concepts/available-webhooks) catalog for the full per-program-type matrix and [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency semantics. |
| `status` | `str` | Required, Read-only | Statuses a webhook subscription can have. |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.navigation_link import NavigationLink
from pqapiv2.models.webhook_namespaces import WebhookNamespaces
from pqapiv2.models.webhook_subscription_object import WebhookSubscriptionObject

webhook_subscription_object = WebhookSubscriptionObject(
    token='webh-ab40b884-dcf7-4a82-9b7c-2002de79ebec',
    created_at=dateutil.parser.parse('2024-02-20T20:26:15.0000000Z'),
    url='https://platform.mypayquicker.dev/integrations/velocitywebhooktesting?companyUserId=1229101',
    namespace=WebhookNamespaces.PAYMENTQUOTES_CREATED,
    status='SUBSCRIBED',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/webhooks/webh-ab40b884-dcf7-4a82-9b7c-2002de79ebec',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    last_updated=dateutil.parser.parse('2026-05-02T23:06:38.0000000Z'),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

