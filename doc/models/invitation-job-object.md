
# Invitation Job Object

An [Invitation Job](page:resources/invitation-jobs) — a CSV-driven batch of invitations processed asynchronously — returned with HATEOAS navigation links. Track progress via the `JOBS.UPDATED` webhook namespaces. See [Invitation Jobs](page:resources/invitation-jobs).

*This model accepts additional fields of type Any.*

## Structure

`InvitationJobObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `portal_id` | `str` | Required | Reference ID in the PayQuicker Hosted Portal, if applicable.<br><br>**Constraints**: *Minimum Length*: `5`, *Maximum Length*: `100` |
| `filename` | `str` | Required | The name given to a computer file in order to distinguish it from other files |
| `created_at` | `datetime` | Required | Date and time when the resource was created. ISO 8601 format. |
| `total_count` | `int` | Required, Read-only | Total number of records in the job file |
| `valid_count` | `int` | Required, Read-only | Number of valid/processable records |
| `invalid_count` | `int` | Required | Number of invalid/unprocessable records |
| `mtype` | `str` | Required, Read-only | Kind of batch job — `PAYMENTS` for [Payment Jobs](page:resources/payment-jobs) (CSV-driven batches that produce payment quotes) or `INVITATIONS` for [Invitation Jobs](page:resources/invitation-jobs) (CSV-driven batches that produce invitations). Determines the shape of the produced items. |
| `status` | `str` | Required | Lifecycle status of a [Payment Job](page:resources/payment-jobs) or [Invitation Job](page:resources/invitation-jobs) — values include `CREATED`, `IN_PROGRESS`, `COMPLETED`, `FAILED`, and `CANCELLED`. Subscribe to the job's `*JOBS.UPDATED` / `*JOBS.COMPLETED` / `*JOBS.FAILED` webhook namespaces for status change notifications. |
| `links` | [`Dict[str, NavigationLink]`](../../doc/models/navigation-link.md) | Required | A map of navigation links related to the current resource, classified by their relationship to the current resource following RFC 8288 / HAL best practices. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.invitation_job_object import InvitationJobObject
from pqapiv2.models.navigation_link import NavigationLink

invitation_job_object = InvitationJobObject(
    token='jobs-ee3aed27-8b7a-48da-ab1d-e86b382d846c',
    portal_id='ARCL1B6I34CMVKLC0',
    filename='API_7fc1a31f-74fe-424d-845f-b60392dfc79c.txt',
    created_at=dateutil.parser.parse('2026-02-07T22:23:09Z'),
    total_count=1,
    valid_count=1,
    invalid_count=0,
    mtype='INVITATIONS',
    status='COMPLETED',
    links={
        'self': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/jobs/invitations/jobs-ee3aed27-8b7a-48da-ab1d-e86b382d846c',
            method='GET',
            title='Self',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        'items': NavigationLink(
            href='https://api.sandbox.payquicker.io/api/v2/jobs/invitations/jobs-ee3aed27-8b7a-48da-ab1d-e86b382d846c/items',
            method='GET',
            title='Job Items',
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

