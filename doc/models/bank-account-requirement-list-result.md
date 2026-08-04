
# Bank Account Requirement List Result

Paginated list of bank account requirement objects with configuration details, fees, and field validators

*This model accepts additional fields of type Any.*

## Structure

`BankAccountRequirementListResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payload` | [`List[BankAccountRequirement]`](../../doc/models/bank-account-requirement.md) | Required | - |
| `instrument_type` | [`InstrumentType`](../../doc/models/instrument-type.md) | Required | Discriminator value identifying this as a bank account instrument.<br><br>**Default**: `"BANK"` |
| `meta` | [`ListMetadata`](../../doc/models/list-metadata.md) | Required | Pagination metadata returned on every list / search response — includes `page`, `pageSize`, `totalRecords`, and `totalPages`. See [Pagination](page:concepts/pagination) and [Searching](page:concepts/searching) for how this wraps the result envelope. |
| `links` | [`ListNavigationLinks`](../../doc/models/list-navigation-links.md) | Required | HATEOAS navigation links classifying the related list resources (e.g., `next`, `previous`, `first`, `last`). Returned on every paged list / search response. See [HATEOAS](page:concepts/hateoas) and [Pagination](page:concepts/pagination). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.bank_account_required_fields import BankAccountRequiredFields
from pqapiv2.models.bank_account_requirement import BankAccountRequirement
from pqapiv2.models.bank_account_requirement_format import BankAccountRequirementFormat
from pqapiv2.models.bank_account_requirement_format_legend import BankAccountRequirementFormatLegend
from pqapiv2.models.bank_account_requirement_list_result import BankAccountRequirementListResult
from pqapiv2.models.bank_account_requirement_validator import BankAccountRequirementValidator
from pqapiv2.models.fee_configuration import FeeConfiguration
from pqapiv2.models.fee_distribution import FeeDistribution
from pqapiv2.models.instrument_type import InstrumentType
from pqapiv2.models.list_metadata import ListMetadata
from pqapiv2.models.list_navigation_links import ListNavigationLinks
from pqapiv2.models.navigation_link import NavigationLink

bank_account_requirement_list_result = BankAccountRequirementListResult(
    payload=[
        BankAccountRequirement(
            country='US',
            currency='USD',
            fee=FeeConfiguration(
                category='COMPANY',
                distribution=[
                    FeeDistribution(
                        amount='1.02',
                        currency='USD',
                        description='string',
                        formatted_amount='$0.05 USD',
                        percentage='50.00',
                        responsibility='COMPANY',
                        responsibility_source='CREDIT',
                        source_token='acct-3908ab5a-6ce1-474d-8b80-a63a7b147860',
                        additional_properties={
                            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                        }
                    )
                ],
                source='TRANSACTION',
                total_amount='50.00',
                transaction_amount='50.00',
                mtype='BANK_TRANSFER_REVERSAL_STOP_NOC',
                value_amount='string',
                value_type='PERCENTAGE',
                additional_properties={
                    'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                }
            ),
            source_country='sourceCountry6',
            source_currency='USD',
            requirements=[
                BankAccountRequiredFields(
                    format=BankAccountRequirementFormat(
                        example='string',
                        legend=[
                            BankAccountRequirementFormatLegend(
                                key='string',
                                description='string'
                            )
                        ]
                    ),
                    requirement='BANK_ACH_ABA',
                    description='string',
                    validators=[
                        BankAccountRequirementValidator(
                            expression='string',
                            validator_type='LENGTH'
                        )
                    ]
                )
            ],
            additional_properties={
                'sourcecountry': jsonpickle.decode('"US"')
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

