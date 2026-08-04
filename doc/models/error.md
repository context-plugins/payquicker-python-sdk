
# Error

Error details

*This model accepts additional fields of type Any.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | Error code |
| `message` | `str` | Optional | Error message |
| `details` | [`List[Detail]`](../../doc/models/detail.md) | Optional | Detailed error information |
| `timestamp` | `str` | Optional | Timestamp of when the error occurred. |
| `path` | `str` | Optional | The API path where the error occurred. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.detail import Detail
from pqapiv2.models.error import Error

error = Error(
    code='INVALID_FIELD',
    message='The request contains validation errors.',
    details=[
        Detail(
            code='code8',
            message='message0',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        Detail(
            code='code8',
            message='message0',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        Detail(
            code='code8',
            message='message0',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    timestamp='2026-02-07T22:23:09Z',
    path='/api/v2/users',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

