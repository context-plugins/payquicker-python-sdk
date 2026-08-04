
# Prepaid Card Data Image Base

Prepaid-card data returned as a Base64-encoded card image (PAN / expiry / CVV rendered onto the card art). See [Sensitive Card Operations](page:resources/sensitive-card-operations) for the redemption flow that keeps your servers outside PCI scope.

*This model accepts additional fields of type Any.*

## Structure

`PrepaidCardDataImageBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `image` | `str` | Required | Base64-encoded image of the prepaid card (front or back, depending on the request) |
| `side` | `str` | Required | Specifies which side of the prepaid card image to retrieve (front or back) |
| `source_token` | `str` | Required | Token identifying the source of funds — typically a user-wallet token (`user-`), a company funding-account token (`acct-`), or a prepaid-card destination token (`dest-`).<br><br>**Default**: `"acct-3908ab5a-6ce1-474d-8b80-a63a7b147860"`<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^(acct\|user\|dest)-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `format` | [`Format1`](../../doc/models/format-1.md) | Required | Data format indicator |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.format_1 import Format1
from pqapiv2.models.prepaid_card_data_image_base import PrepaidCardDataImageBase

prepaid_card_data_image_base = PrepaidCardDataImageBase(
    image='<BASE_64_IMAGE>',
    side='FRONT',
    source_token='dest-80ab2a58-3dbd-4052-96e3-04a00ab29886',
    format=Format1.IMAGE,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

