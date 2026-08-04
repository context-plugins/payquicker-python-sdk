
# Search Request Base

Common base for all `POST /<resource>/search` request bodies — carries `page`, `pageSize`, and shared scope-discrimination fields. Concrete search-request schemas extend this via `allOf`. See [Searching](page:concepts/searching), [Pagination](page:concepts/pagination), and [Scope Discriminator](page:concepts/scope-discriminator).

*This model accepts additional fields of type Any.*

## Structure

`SearchRequestBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int` | Required | Page number (1-based). Defaults to 1.<br><br>**Constraints**: `>= 1` |
| `page_size` | `int` | Required | Number of results per page. Defaults to the endpoint's limit.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.search_request_base import SearchRequestBase

search_request_base = SearchRequestBase(
    page=1,
    page_size=50,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

