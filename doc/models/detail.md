
# Detail

*This model accepts additional fields of type Any.*

## Structure

`Detail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `str` | Optional | Detailed error code |
| `message` | `str` | Optional | Detailed error message |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.detail import Detail

detail = Detail(
    code='FIELD_REQUIRED',
    message='The \'email\' field is required.',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

