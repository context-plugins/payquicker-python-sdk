
# Webhook Metadata Items

Metadata items including timezone, language, and version information

*This model accepts additional fields of type Any.*

## Structure

`WebhookMetadataItems`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `timezone` | `str` | Required | Timezone of the datetime objects in the response |
| `language` | `str` | Required | Language used for localized content in this response, determined by the Accept-Language request header. Falls back to en-US if the requested language is unavailable. |
| `version` | `str` | Required | API version of the response object, in YYYY.MM.DD format |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.webhook_metadata_items import WebhookMetadataItems

webhook_metadata_items = WebhookMetadataItems(
    timezone='UTC',
    language='en-US',
    version='2026.02.01',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

