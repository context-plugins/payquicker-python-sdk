
# Ewallet Compliance Hold Webhook Request

*This model accepts additional fields of type Any.*

## Structure

`EwalletComplianceHoldWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `event_type` | [`WebhookNamespaces`](../../doc/models/webhook-namespaces.md) | Required | Namespaced event identifier on a webhook delivery — encodes the resource and lifecycle action in a single dotted token (e.g., `BANKACCOUNTS.CREATED`, `PAYMENTS.UPDATED.STATUS.COMPLETE`, `USERS.UPDATED.STATUS.REGISTRATIONCOMPLETE`). Client handlers route on this value to dispatch to per-event business logic. See the [Webhooks](page:concepts/available-webhooks) catalog for the full per-program-type matrix and [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency semantics. |
| `payload` | [`EwalletBase`](../../doc/models/ewallet-base.md) | Required | Electronic-wallet [Instrument](page:resources/instruments) — a payout destination representing a payee's account on a third-party wallet provider (e.g., PayPal, Venmo, Airtel Money). Carries the provider type, country, currency, the provider-specific identifying fields (account ID, phone number, etc.), and a verification status. The unified Instruments resource discriminates electronic wallets vs bank accounts via `instrumentType: EWALLET`. |
| `timestamp` | `datetime` | Required | Webhook event timestamp. |
| `meta` | [`WebhookMetadata`](../../doc/models/webhook-metadata.md) | Required | Metadata wrapper returned on every webhook delivery — carries the event namespace, delivery ID, signature inputs, and timestamp. See [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency / replay-attack handling. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.ewallet_base import EwalletBase
from pqapiv2.models.ewallet_compliance_hold_webhook_request import EwalletComplianceHoldWebhookRequest
from pqapiv2.models.ewallet_field import EwalletField
from pqapiv2.models.instrument_type_1 import InstrumentType1
from pqapiv2.models.webhook_metadata import WebhookMetadata
from pqapiv2.models.webhook_metadata_items import WebhookMetadataItems
from pqapiv2.models.webhook_namespaces import WebhookNamespaces

ewallet_compliance_hold_webhook_request = EwalletComplianceHoldWebhookRequest(
    event_type=WebhookNamespaces.BANKACCOUNTS_CREATED,
    payload=EwalletBase(
        token='dest-9d5b926a-6d16-4371-9533-b9c87bb64258',
        instrument_type=InstrumentType1.EWALLET,
        mtype='ALIPAY',
        country='CN',
        currency='CNY',
        created_at=dateutil.parser.parse('2026-05-02T22:57:12.0000000Z'),
        status='VERIFIED',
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

