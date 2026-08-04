
# Instrument Result

Polymorphic instrument result. Resolves to either a bank account or electronic wallet result based on instrumentType.

## Data Type

`BankAccountResult | EwalletResult`

## Cases

| Type |
|  --- |
| [`BankAccountResult`](../../../doc/models/bank-account-result.md) |
| [`EwalletResult`](../../../doc/models/ewallet-result.md) |

## BankAccountResult

### Initialization Code

#### Example

```python
value = BankAccountResult(
    token='token2',
    instrument_type=InstrumentType.BANK,
    purpose='BUSINESS',
    country='US',
    currency='currency4',
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    fields=[
        BankAccountField(
            key='BANK_ACH_ABA',
            value='string'
        )
    ],
    status='status6',
    mtype='CHECKING',
    method='IACH',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='GET',
            title='Self'
        ),
        'accept': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='POST',
            title='Accept Quote'
        )
    },
    meta=MetadataItems(
        timezone='UTC',
        language='en-US',
        version='2026.02.01',
        request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh'
    ),
    address=BankAccountAddress(
        address_1='string',
        city='string',
        postal_code='nzl',
        country='US',
        address_2='string',
        address_3='string',
        region='string'
    ),
    description='string'
)
```

## EwalletResult

### Initialization Code

#### Example

```python
value = EwalletResult(
    token=None,
    instrument_type=InstrumentType1.EWALLET,
    mtype='AIRTEL_MONEY',
    country='US',
    currency='currency8',
    created_at=dateutil.parser.parse(None),
    status='status0',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='GET',
            title='Self'
        ),
        'accept': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments/pmnt-2bbfc967-d12e-4647-a887-d905172fb4bc',
            method='POST',
            title='Accept Quote'
        )
    },
    meta=MetadataItems(
        timezone='UTC',
        language='en-US',
        version='2026.02.01',
        request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh'
    ),
    fields=[
        EwalletField(
            key='UNDEFINED',
            value='string'
        )
    ]
)
```

