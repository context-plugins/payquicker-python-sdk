
# Spendback Refund Search

Wrapper used by `POST /transfers/search` to address the `transferType: REFUND` variant. See [Searching](page:concepts/searching) and [Transfers](page:resources/transfers).

*This model accepts additional fields of type Any.*

## Structure

`SpendbackRefundSearch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transfer_type` | [`TransferType18`](../../doc/models/transfer-type-18.md) | Required | Discriminator value identifying this as a payment quote. |
| `filters` | [`List[SpendbackRefundSearchFilterItem]`](../../doc/models/spendback-refund-search-filter-item.md) | Required | Filter criteria. Multiple filters are ANDed together. |
| `sort` | [`List[SpendbackRefundSearchSortItem]`](../../doc/models/spendback-refund-search-sort-item.md) | Required | Sort criteria. Applied in order. If omitted, the endpoint's default sort is used. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.spendback_refund_search import SpendbackRefundSearch
from pqapiv2.models.transfer_type_18 import TransferType18

spendback_refund_search = SpendbackRefundSearch(
    transfer_type=TransferType18.REFUND,
    filters=[],
    sort=[],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

