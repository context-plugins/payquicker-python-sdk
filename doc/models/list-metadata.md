
# List Metadata

Pagination metadata returned on every list / search response — includes `page`, `pageSize`, `totalRecords`, and `totalPages`. See [Pagination](page:concepts/pagination) and [Searching](page:concepts/searching) for how this wraps the result envelope.

*This model accepts additional fields of type Any.*

## Structure

`ListMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page_no` | `int` | Required | **Default**: `1` |
| `page_size` | `int` | Required | **Default**: `10` |
| `page_count` | `int` | Required | **Default**: `1` |
| `record_count` | `int` | Required | - |
| `timezone` | `str` | Required | Timezone of the datetime objects in the response |
| `language` | `str` | Required | Language used for localized content in this response, determined by the Accept-Language request header. Falls back to en-US if the requested language is unavailable. |
| `request_ref` | `str` | Required | - |
| `version` | `str` | Required | API version of the response object, in YYYY.MM.DD format |
| `search_id` | `uuid\|str` | Optional | Unique identifier for the search session. Present only in search endpoint responses. Use this value with the corresponding `GET /search/{searchId}` endpoint to navigate pages. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.list_metadata import ListMetadata

list_metadata = ListMetadata(
    page_no=1,
    page_size=10,
    page_count=1,
    record_count=2,
    timezone='UTC',
    language='en-US',
    request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh',
    version='2026.02.01',
    search_id='000017aa-0000-0000-0000-000000000000',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

