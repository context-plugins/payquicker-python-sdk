
# Navigation Link

The properties of a navigation link.

*This model accepts additional fields of type Any.*

## Structure

`NavigationLink`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `str` | Required | - |
| `method` | `str` | Optional | - |
| `title` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.navigation_link import NavigationLink

navigation_link = NavigationLink(
    href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
    method='POST',
    title='Accept Quote',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

