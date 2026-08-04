
# Prepaid Card Data Text Result

Prepaid card data text result with metadata

*This model accepts additional fields of type Any.*

## Structure

`PrepaidCardDataTextResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pan` | `str` | Required | Unique number on the prepaid card |
| `cvv` | `str` | Required | Three- or four-digit Card Verification Value (CVV) number displayed on the back of a credit or debit card |
| `exp` | `str` | Required | Date that the card will expire |
| `name` | `str` | Required | Name of the card's owner |
| `source_token` | `str` | Required | Token identifying the source of funds — typically a user-wallet token (`user-`), a company funding-account token (`acct-`), or a prepaid-card destination token (`dest-`).<br><br>**Default**: `"acct-3908ab5a-6ce1-474d-8b80-a63a7b147860"`<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^(acct\|user\|dest)-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `format` | [`Format`](../../doc/models/format.md) | Required | Data format indicator |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `meta` | [`MetadataItems`](../../doc/models/metadata-items.md) | Required | Metadata items including timezone, language, and version information |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.format import Format
from pqapiv2.models.metadata_items import MetadataItems
from pqapiv2.models.navigation_link import NavigationLink
from pqapiv2.models.prepaid_card_data_text_result import PrepaidCardDataTextResult

prepaid_card_data_text_result = PrepaidCardDataTextResult(
    pan='483318******4628',
    cvv='string',
    exp='string',
    name='string',
    source_token='acct-3908ab5a-6ce1-474d-8b80-a63a7b147860',
    format=Format.TEXT,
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

