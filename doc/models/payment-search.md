
# Payment Search

Wrapper used by `POST /transfers/search` to address the `transferType: PAYMENT` variant. See [Searching](page:concepts/searching) and [Transfers](page:resources/transfers).

*This model accepts additional fields of type Any.*

## Structure

`PaymentSearch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transfer_type` | [`TransferType`](../../doc/models/transfer-type.md) | Required | Discriminator value identifying this as a payment quote. |
| `filters` | [`List[PaymentSearchFilterItem]`](../../doc/models/payment-search-filter-item.md) | Required | Filter criteria. Multiple filters are ANDed together. |
| `sort` | [`List[PaymentSearchSortItem]`](../../doc/models/payment-search-sort-item.md) | Required | Sort criteria. Applied in order. If omitted, the endpoint's default sort is used. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.payment_search import PaymentSearch
from pqapiv2.models.transfer_type import TransferType

payment_search = PaymentSearch(
    transfer_type=TransferType.PAYMENT,
    filters=[],
    sort=[],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

