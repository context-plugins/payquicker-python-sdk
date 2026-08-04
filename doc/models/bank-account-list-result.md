
# Bank Account List Result

Paginated list of bank account objects with metadata and pagination links

*This model accepts additional fields of type Any.*

## Structure

`BankAccountListResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payload` | [`List[BankAccountObject]`](../../doc/models/bank-account-object.md) | Required | **Constraints**: *Minimum Items*: `0`, *Unique Items Required* |
| `instrument_type` | [`InstrumentType`](../../doc/models/instrument-type.md) | Required | Discriminator value identifying this as a bank account instrument.<br><br>**Default**: `"BANK"` |
| `meta` | [`ListMetadata`](../../doc/models/list-metadata.md) | Required | Pagination metadata returned on every list / search response — includes `page`, `pageSize`, `totalRecords`, and `totalPages`. See [Pagination](page:concepts/pagination) and [Searching](page:concepts/searching) for how this wraps the result envelope. |
| `links` | [`ListNavigationLinks`](../../doc/models/list-navigation-links.md) | Required | HATEOAS navigation links classifying the related list resources (e.g., `next`, `previous`, `first`, `last`). Returned on every paged list / search response. See [HATEOAS](page:concepts/hateoas) and [Pagination](page:concepts/pagination). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.bank_account_address import BankAccountAddress
from pqapiv2.models.bank_account_field import BankAccountField
from pqapiv2.models.bank_account_list_result import BankAccountListResult
from pqapiv2.models.bank_account_object import BankAccountObject
from pqapiv2.models.instrument_type import InstrumentType
from pqapiv2.models.list_metadata import ListMetadata
from pqapiv2.models.list_navigation_links import ListNavigationLinks
from pqapiv2.models.navigation_link import NavigationLink

bank_account_list_result = BankAccountListResult(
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
                    value='****4234',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                ),
                BankAccountField(
                    key='BANK_ACH_ABA',
                    value='****1863',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                ),
                BankAccountField(
                    key='BENEFICIARY_NAME',
                    value='Maybelle Volkman',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                ),
                BankAccountField(
                    key='BANK_NAME',
                    value='Central City Bank',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                )
            ],
            status='VERIFIED',
            mtype='CHECKING',
            method='US_SAMEDAY_IACH',
            links={
                'self': NavigationLink(
                    href='https://api.sandbox.payquicker.io/api/v2/instruments/dest-d1242f80-d94d-40ad-8cbb-568af10c45fb',
                    method='GET',
                    title='Self',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                )
            },
            address=BankAccountAddress(
                address_1=None,
                city=None,
                postal_code=None,
                country=None
            ),
            description='Primary personal checking account',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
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
        version='2026.02.01',
        search_id='00002478-0000-0000-0000-000000000000',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    links=ListNavigationLinks(
        mself=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        first=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=1&pageSize=20',
            method='GET',
            title='First Page',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        last=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=5&pageSize=20',
            method='GET',
            title='Last Page',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        next=NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/payments?page=2&pageSize=20',
            method='GET',
            title='Next Page',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        prev=NavigationLink(
            href=None
        ),
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

