
# Intrument Search Result

Polymorphic instrument list result. Resolves to the appropriate typed list result based on the instrumentType of the originating search.

## Data Type

`BankAccountListResult | EwalletListResult`

## Cases

| Type |
|  --- |
| [`BankAccountListResult`](../../../doc/models/bank-account-list-result.md) |
| [`EwalletListResult`](../../../doc/models/ewallet-list-result.md) |

## BankAccountListResult

### Initialization Code

#### Example

```python
value = BankAccountListResult(
    payload=[
        BankAccountObject(
            token='dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
            instrument_type=InstrumentType.BANK,
            purpose='PERSONAL',
            country='US',
            currency='USD',
            created_at=dateutil.parser.parse('2026-05-02T22:56:03.0000000Z'),
            fields=[
                BankAccountField(
                    key='BANK_BBAN',
                    value='****4234'
                ),
                BankAccountField(
                    key='BANK_ACH_ABA',
                    value='****1863'
                ),
                BankAccountField(
                    key='BENEFICIARY_NAME',
                    value='Maybelle Volkman'
                ),
                BankAccountField(
                    key='BANK_NAME',
                    value='Central City Bank'
                )
            ],
            status='VERIFIED',
            mtype='CHECKING',
            method='US_SAMEDAY_IACH',
            links={
                'self': NavigationLink(
                    href='https://api.sandbox.payquicker.io/api/v2/instruments/dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
                    method='GET',
                    title='Self'
                )
            },
            description='Primary personal checking account'
        )
    ],
    instrument_type=InstrumentType.BANK,
    meta=ListMetadata(
        page_no=1,
        page_size=10,
        page_count=1,
        record_count=2,
        timezone='UTC',
        language='en-US',
        request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh',
        version='2026.02.01'
    ),
    links=ListNavigationLinks(
        mself=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='Self'
        ),
        first=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='First Page'
        ),
        last=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=5&pageSize=20',
            method='GET',
            title='Last Page'
        ),
        next=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=2&pageSize=20',
            method='GET',
            title='Next Page'
        )
    )
)
```

## EwalletListResult

### Initialization Code

#### Example

```python
value = EwalletListResult(
    payload=[
        EwalletObject(
            token='dest-9d5b926a-6d16-4371-9533-b9c87bb64258',
            instrument_type=InstrumentType1.EWALLET,
            mtype='ALIPAY',
            country='CN',
            currency='CNY',
            created_at=dateutil.parser.parse('2026-05-02T22:57:12.0000000Z'),
            status='VERIFIED',
            links={
                'self': NavigationLink(
                    href='https://api.sandbox.payquicker.io/api/v2/instruments/dest-9d5b926a-6d16-4371-9533-b9c87bb64258',
                    method='GET',
                    title='Self'
                )
            },
            fields=[
                EwalletField(
                    key='GOVERNMENT_ID',
                    value='****5678'
                )
            ]
        )
    ],
    instrument_type=InstrumentType1.EWALLET,
    meta=ListMetadata(
        page_no=1,
        page_size=10,
        page_count=1,
        record_count=2,
        timezone='UTC',
        language='en-US',
        request_ref='20260207T231757Z-r1d65bb46d495mgjhC1BL1qvx400000004rg00000000c2uh',
        version='2026.02.01'
    ),
    links=ListNavigationLinks(
        mself=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='Self'
        ),
        first=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='First Page'
        ),
        last=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=5&pageSize=20',
            method='GET',
            title='Last Page'
        ),
        next=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=2&pageSize=20',
            method='GET',
            title='Next Page'
        )
    )
)
```

