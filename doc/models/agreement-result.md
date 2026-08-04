
# Agreement Result

Agreement result response combining agreement object and metadata

*This model accepts additional fields of type Any.*

## Structure

`AgreementResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `content_base_64` | `str` | Required | Program agreement content |
| `url` | `str` | Required | Full path of the URI to the content for the program agreement |
| `mtype` | `str` | Required | Kind of legal [Agreement](page:resources/agreements) — for example, `CARD_HOLDER_AGREEMENT` (terms a payee must accept before holding a prepaid card), program terms, privacy policy, etc. The full set of agreement types in effect for a program is configured by PayQuicker at onboarding. |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `meta` | [`MetadataItems`](../../doc/models/metadata-items.md) | Required | Metadata items including timezone, language, and version information |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.agreement_result import AgreementResult
from pqapiv2.models.metadata_items import MetadataItems
from pqapiv2.models.navigation_link import NavigationLink

agreement_result = AgreementResult(
    token='user-2bbfc967-d12e-4647-a887-d905172fb4bc',
    content_base_64='string',
    url='string',
    mtype='CARD_HOLDER_AGREEMENT',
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

