
# Error Base

Error response containing error details and tracking information

*This model accepts additional fields of type Any.*

## Structure

`ErrorBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | HTTP status code of the error response. |
| `error` | [`Error`](../../doc/models/error.md) | Required | Error details |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.detail import Detail
from pqapiv2.models.error import Error
from pqapiv2.models.error_base import ErrorBase

error_base = ErrorBase(
    status_code=400,
    error=Error(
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
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

