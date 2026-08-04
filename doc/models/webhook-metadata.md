
# Webhook Metadata

Metadata wrapper returned on every webhook delivery — carries the event namespace, delivery ID, signature inputs, and timestamp. See [Event Notifications](page:concepts/working-with-event-notifications) for retry / idempotency / replay-attack handling.

*This model accepts additional fields of type Any.*

## Structure

`WebhookMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `meta` | [`WebhookMetadataItems`](../../doc/models/webhook-metadata-items.md) | Optional | Metadata items including timezone, language, and version information |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.webhook_metadata import WebhookMetadata
from pqapiv2.models.webhook_metadata_items import WebhookMetadataItems

webhook_metadata = WebhookMetadata(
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
)
```

