
# Payment Job Item Exception

A validation or processing exception for a [Payment Job](page:resources/payment-jobs) row — captures the error code, field, and message for a payment that could not be processed. Returned alongside successful rows so the caller can fix and resubmit just the failures.

*This model accepts additional fields of type Any.*

## Structure

`PaymentJobItemException`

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

from pqapiv2.models.payment_job_item_exception import PaymentJobItemException

payment_job_item_exception = PaymentJobItemException(
    field='AMOUNT',
    phase='DATA_VALIDATION',
    message='Amount must be greater than zero',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

