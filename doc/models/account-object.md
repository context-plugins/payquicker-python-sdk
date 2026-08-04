
# Account Object

`AccountBase` extended with HATEOAS navigation links — the form returned in API responses. Use the embedded `_links` to navigate to balances, statements, and related actions. See [Accounts](page:resources/accounts) and [HATEOAS](page:concepts/hateoas).

*This model accepts additional fields of type Any.*

## Structure

`AccountObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Auto-generated unique identifier representing an account, prefixed with acct-<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^acct-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `bank` | `str` | Required | Bank sponsoring the program or associated with a financial instrument. |
| `currency` | `str` | Required | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `program_token` | `str` | Required | Auto-generated unique identifier representing a program, prefixed with prog-<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^prog-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `portal_id` | `str` | Required, Read-only | Account identifier used in the web portal |
| `capabilities` | `List[str]` | Required | Capabilities of this account |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.account_object import AccountObject
from pqapiv2.models.navigation_link import NavigationLink

account_object = AccountObject(
    token='acct-5a9aeefd-b103-4a41-bc6d-fea6a6a709a8',
    bank='SUTTON',
    currency='USD',
    program_token='prog-8a907a6a-6aef-d6cb-14a4-301bdfeea9a5',
    portal_id='5a9aeefdb1034a41bc6dfea6a6a709a8',
    capabilities=[
        'PAYMENT_SOURCE',
        'SPENDBACK_TARGET'
    ],
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/accounts/acct-5a9aeefd-b103-4a41-bc6d-fea6a6a709a8',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        'program': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/programs/prog-8a907a6a-6aef-d6cb-14a4-301bdfeea9a5',
            method='GET',
            title='Program',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    },
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

