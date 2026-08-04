
# Instrument Request

Polymorphic instrument create/update request using oneOf. The instrumentType property determines which typed request schema is applied. Each request must target a single instrument type (BANK or EWALLET) and include exactly one of userToken or accountToken to identify the target user or account.

## Data Type

`UserBankAccount | CompanyBankAccount | UserEwallet | CompanyEwallet`

## Cases

| Type |
|  --- |
| [`Any`](../../../doc/models/containers/bank-account.md) |
| [`Any`](../../../doc/models/containers/ewallet.md) |

## Any

### Initialization Code

#### Example

```python
value = UserBankAccount(
    instrument_type=InstrumentType.BANK,
    user_token='userToken6',
    purpose='purpose2',
    country='country0',
    currency='currency6',
    description='description6',
    fields=[
        None
    ],
    mtype='type4',
    method='method0'
)
```

## Any

### Initialization Code

#### Example

```python
value = UserEwallet(
    instrument_type=InstrumentType1.EWALLET,
    user_token='userToken2',
    mtype='type8',
    country='country6',
    currency='currency2',
    fields=[
        None,
        EwalletField(
            key=None,
            value=None
        )
    ]
)
```

