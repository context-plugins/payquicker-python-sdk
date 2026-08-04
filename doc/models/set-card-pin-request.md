
# Set Card Pin Request

Request object for updating prepaid card PIN

*This model accepts additional fields of type Any.*

## Structure

`SetCardPinRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operation_token` | `str` | Required | Single-use token issued by the platform and redeemed directly by the cardholder's browser to set or reveal the prepaid-card PIN. Part of the two-step Sensitive Card Operations flow that keeps your servers out of PCI scope. See [Sensitive Card Operations](page:resources/sensitive-card-operations). |
| `pin` | `str` | Required | Card PIN, used for ATM withdrawals and PIN-debit transactions. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.set_card_pin_request import SetCardPinRequest

set_card_pin_request = SetCardPinRequest(
    operation_token='string',
    pin='string',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

