
# Balance Type

Discriminator on a balance object. `COMPANY` selects a `CompanyBalanceObject`; `USER` selects a `UserBalanceObject`. See [Balance Type](page:resources/balances) for the discriminator semantics.

## Enumeration

`BalanceType`

## Fields

| Name |
|  --- |
| `COMPANY` |

## Example

```python
from pqapiv2.models.balance_type import BalanceType

balance_type = BalanceType.COMPANY
```

