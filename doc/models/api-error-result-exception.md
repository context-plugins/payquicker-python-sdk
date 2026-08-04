
# Api Error Result Exception

*This model accepts additional fields of type Any.*

## Structure

`ApiErrorResultException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | HTTP status code of the error response. |
| `error` | [`Error`](../../doc/models/error.md) | Required | Error details |
| `meta` | [`MetadataItems`](../../doc/models/metadata-items.md) | Required | Metadata items including timezone, language, and version information |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
try:
    # make the API call
except ApiErrorResultException as e:
    print(e)
except ApiException as e:
    print(e)
```

