
# User List Result

Paginated list of user objects with metadata and pagination links

*This model accepts additional fields of type Any.*

## Structure

`UserListResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payload` | [`List[UserObject]`](../../doc/models/user-object.md) | Required | List of user objects<br><br>**Constraints**: *Unique Items Required* |
| `meta` | [`ListMetadata`](../../doc/models/list-metadata.md) | Required | Pagination metadata returned on every list / search response — includes `page`, `pageSize`, `totalRecords`, and `totalPages`. See [Pagination](page:concepts/pagination) and [Searching](page:concepts/searching) for how this wraps the result envelope. |
| `links` | [`ListNavigationLinks`](../../doc/models/list-navigation-links.md) | Required | HATEOAS navigation links classifying the related list resources (e.g., `next`, `previous`, `first`, `last`). Returned on every paged list / search response. See [HATEOAS](page:concepts/hateoas) and [Pagination](page:concepts/pagination). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.address_object import AddressObject
from pqapiv2.models.list_metadata import ListMetadata
from pqapiv2.models.list_navigation_links import ListNavigationLinks
from pqapiv2.models.navigation_link import NavigationLink
from pqapiv2.models.phone_number_object import PhoneNumberObject
from pqapiv2.models.user_list_result import UserListResult
from pqapiv2.models.user_object import UserObject

user_list_result = UserListResult(
    payload=[
        UserObject(
            links={
                'self': NavigationLink(
                    href='https://api.sandbox.payquicker.io/api/v2/users/user-19543ac9-83f9-4ef2-9964-71063789d0e1',
                    method='GET',
                    title='Self',
                    additional_properties={
                        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
                    }
                )
            },
            token='user-19543ac9-83f9-4ef2-9964-71063789d0e1',
            created_at=dateutil.parser.parse('2026-05-02T22:59:08.0000000Z'),
            status='ACTIVE',
            program_token='prog-8a907a6a-6aef-d6cb-14a4-301bdfeea9a5',
            program_user_id='PQAPI-be274f843384f544c5ae0463a7fd87bc',
            email='edd_glover44@payquicker.testinator.com',
            first_name='Edd',
            last_name='Glover',
            date_of_birth=dateutil.parser.parse('2000-05-03').date(),
            user_type='INDIVIDUAL',
            language='en-US',
            addresses=[
                AddressObject(
                    address_type='RESIDENTIAL',
                    address_line_1='2083 Crona Walks',
                    city='Deangelomouth',
                    region='VA',
                    postal_code='51456',
                    country='US',
                    address_line_2='Suite 443'
                )
            ],
            phone_numbers=[
                PhoneNumberObject(
                    number='+15852282715',
                    country='US',
                    number_type='PRIMARY'
                )
            ],
            gender='NOT_SPECIFIED',
            country_of_birth='US',
            country_of_nationality='US',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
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

