
# Balance Type 1

Discriminator on a balance object. `COMPANY` selects a `CompanyBalanceObject`; `USER` selects a `UserBalanceObject`. See [Balance Type](page:resources/balances) for the discriminator semantics.

## Enumeration

`BalanceType1`

## Fields

| Name |
|  --- |
| `USER` |

## Example

```python
from pqapiv2.models.balance_type_1 import BalanceType1

balance_type_1 = BalanceType1.USER
```

