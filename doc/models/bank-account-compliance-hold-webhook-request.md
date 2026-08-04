
# Bank Account Compliance Hold Webhook Request

*This model accepts additional fields of type Any.*

## Structure

`BankAccountComplianceHoldWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `event_type` | [`WebhookNamespaces`](../../doc/models/webhook-namespaces.md) | Required | Namespaced event identifier on a webhook delivery — encodes the resource and lifecycle action in a single dotted token (e.g., `BANKACCOUNTS.CREATED`, `PAYMENTS.UPDATED.STATUS.COMPLETE`, `USERS.UPDATED.STATUS.REGISTRATIONCOMPLETE`). Client handlers route on this value to dispatch to per-event business logic. See the [Webhooks](page:concepts/available-webhooks) catalog for the full per-program-type matrix and [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency semantics. |
| `payload` | [`BankAccountBase`](../../doc/models/bank-account-base.md) | Required | Bank-account [Instrument](page:resources/instruments) — a payout destination representing a payee's or company's bank account in a specific country and currency. Carries the country, currency, ownership purpose (`PERSONAL` / `BUSINESS`), the rail-specific identifying fields (routing number, account number, IBAN, etc.), and a verification status that progresses from creation through platform validation. The unified Instruments resource discriminates bank accounts vs electronic wallets via `instrumentType: BANK`. |
| `timestamp` | `datetime` | Required | Webhook event timestamp. |
| `meta` | [`WebhookMetadata`](../../doc/models/webhook-metadata.md) | Required | Metadata wrapper returned on every webhook delivery — carries the event namespace, delivery ID, signature inputs, and timestamp. See [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency / replay-attack handling. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.bank_account_address import BankAccountAddress
from pqapiv2.models.bank_account_base import BankAccountBase
from pqapiv2.models.bank_account_compliance_hold_webhook_request import BankAccountComplianceHoldWebhookRequest
from pqapiv2.models.bank_account_field import BankAccountField
from pqapiv2.models.instrument_type import InstrumentType
from pqapiv2.models.webhook_metadata import WebhookMetadata
from pqapiv2.models.webhook_metadata_items import WebhookMetadataItems
from pqapiv2.models.webhook_namespaces import WebhookNamespaces

bank_account_compliance_hold_webhook_request = BankAccountComplianceHoldWebhookRequest(
    event_type=WebhookNamespaces.BANKACCOUNTS_CREATED,
    payload=BankAccountBase(
        token='dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
        instrument_type=InstrumentType.BANK,
        purpose='PERSONAL',
        country='US',
        currency='USD',
        created_at=dateutil.parser.parse('2026-05-02T22:56:03.0000000Z'),
        fields=[
            BankAccountField(
                key='BANK_BBAN',
                value='****4234',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            BankAccountField(
                key='BANK_ACH_ABA',
                value='****1863',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            BankAccountField(
                key='BENEFICIARY_NAME',
                value='Maybelle Volkman',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            BankAccountField(
                key='BANK_NAME',
                value='Central City Bank',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            )
        ],
        status='VERIFIED',
        mtype='CHECKING',
        method='US_SAMEDAY_IACH',
        address=BankAccountAddress(
            address_1=None,
            city=None,
            postal_code=None,
            country=None
        ),
        description='Primary personal checking account',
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

