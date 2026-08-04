
# Balance Search Request

Request body for `POST /balances/search`. Composes `BalanceSearchFilterItem` entries under `filters`, plus paging fields. Balance search is not sortable. See [Searching](page:concepts/searching) for the two-step search pattern and [Filtering & Sorting](page:concepts/filtering-sorting) for the comparison semantics.

*This model accepts additional fields of type Any.*

## Structure

`BalanceSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scope` | `str` | Required | Scope token identifying the target. Must be a valid user token (`user-*`), account token (`acct-*`), or destination token (`dest-*`). |
| `scope_type` | `str` | Required | Indicates the type of value in the `scope` field. `TOKEN` means scope contains a standard token (user-*, acct-*, dest-*). `PROGRAM_USER_ID` means scope contains a program user ID. `EMAIL` means scope contains an email address.<br><br>**Default**: `"TOKEN"` |
| `filters` | [`List[BalanceSearchFilterItem]`](../../doc/models/balance-search-filter-item.md) | Required | Filter criteria. Multiple filters are ANDed together. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.balance_search_request import BalanceSearchRequest

balance_search_request = BalanceSearchRequest(
    scope='user-9051a6a6-1c86-4666-8f93-79251ce7039d',
    scope_type='TOKEN',
    filters=[],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

