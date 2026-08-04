
# Invitation Job Item Exception

A validation or processing exception for an [Invitation Job](page:resources/invitation-jobs) row — captures the error code, field, and message for an invitation that could not be processed. Returned alongside successful rows so the caller can fix and resubmit just the failures.

*This model accepts additional fields of type Any.*

## Structure

`InvitationJobItemException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Optional | The field that caused the exception |
| `phase` | `str` | Optional | The phase in which the exception occurred |
| `message` | `str` | Optional | Human-readable description of the exception |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.invitation_job_item_exception import InvitationJobItemException

invitation_job_item_exception = InvitationJobItemException(
    field='EMAIL_ADDRESS',
    phase='DATA_VALIDATION',
    message='Email address is required',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

