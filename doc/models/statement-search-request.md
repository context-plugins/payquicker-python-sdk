
# Statement Search Request

Request body for `POST /statements/search`. Composes `StatementSearchFilterItem` entries under `filters`, plus paging fields. Statement search is not sortable. See [Searching](page:concepts/searching) for the two-step search pattern and [Filtering & Sorting](page:concepts/filtering-sorting) for the comparison semantics.

*This model accepts additional fields of type Any.*

## Structure

`StatementSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scope` | `str` | Required | Scope token identifying the target. Must be a valid user token (`user-*`) or destination token (`dest-*`). |
| `scope_type` | `str` | Required | Indicates the type of value in the `scope` field. For this endpoint, only `TOKEN` is supported. |
| `filters` | [`List[StatementSearchFilterItem]`](../../doc/models/statement-search-filter-item.md) | Required | Filter criteria. Multiple filters are ANDed together. |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.statement_search_request import StatementSearchRequest

statement_search_request = StatementSearchRequest(
    scope='user-f659f323-0dc5-4d48-9e55-059c136d6a8d',
    scope_type='TOKEN',
    filters=[],
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

