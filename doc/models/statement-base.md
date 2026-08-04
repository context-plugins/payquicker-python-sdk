
# Statement Base

Statement — a generated activity report for a user's wallet, prepaid-card balance, or company funding account, covering a bounded date range. Carries the statement file contents (base64-encoded), filename, MIME type, the period (`from` / `to` timestamps), and the owning user / prepaid-card / account tokens. Statements are read-only and are produced by the platform on a configured schedule per program. See [Statements](page:resources/statements).

*This model accepts additional fields of type Any.*

## Structure

`StatementBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content_base_64` | `str` | Required, Read-only | Program agreement content |
| `filename` | `str` | Required, Read-only | The name given to a computer file in order to distinguish it from other files |
| `mime_type` | `str` | Required, Read-only | A label used to identify a type of data. Acts like a file extension on the internet. |
| `token` | `str` | Required, Read-only | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `user_token` | `str` | Required, Read-only | Auto-generated unique identifier representing a user, prefixed with `user-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^user-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `program_user_id` | `str` | Required, Read-only | Program-assigned identifier for the user. Used by Hosted Portal programs (with `email`) to address payees in transactional and search bodies. See [Scope Discriminator](page:concepts/scope-discriminator).<br><br>**Constraints**: *Minimum Length*: `5`, *Maximum Length*: `100` |
| `prepaid_card_token` | `str` | Optional, Read-only | Auto-generated unique identifier representing a dest, prefixed with dest-. |
| `mfrom` | `date` | Required, Read-only | Beginning date and time of a prepaid card statement |
| `to` | `date` | Required, Read-only | Ending date and time of a prepaid card statement |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.statement_base import StatementBase

statement_base = StatementBase(
    content_base_64='<BASE_64_CONTENT>',
    filename='Statement-1abcc8c6-1-11-2026.pdf',
    mime_type='application/pdf',
    token='docu-ee143008-f1a0-4e4f-820a-5b48d34c4fc3',
    user_token='user-f659f323-0dc5-4d48-9e55-059c136d6a8d',
    program_user_id='873e5076-7161-96cf-6b60-5374b08c31f0',
    mfrom=dateutil.parser.parse('2025-12-12').date(),
    to=dateutil.parser.parse('2026-01-11').date(),
    prepaid_card_token='dest-2e4fa4e3-3d31-429b-9f4b-39a2899ba088',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

