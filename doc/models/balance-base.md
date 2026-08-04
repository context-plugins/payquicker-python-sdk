
# Balance Base

Account-level [Balance](page:resources/balances) — amount and currency of available funds. The polymorphic `balanceType` discriminator selects between `CompanyBalanceObject` (program funding) and `UserBalanceObject` (per-payee). See [Balances](page:resources/balances).

*This model accepts additional fields of type Any.*

## Structure

`BalanceBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `str` | Required | Amount of money in the account, represented as a string to preserve decimal precision ([learn more](page:concepts/monetary-precision))<br><br>**Default**: `"0"` |
| `currency` | `str` | Required | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `formatted_amount` | `str` | Required | Combination of the amount and currency type. On transfer-quote responses this string is **always sign-free** (never contains `-`, `(`, or `)`) — it can be rendered directly without further sign-stripping. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative))<br><br>**Default**: `"$0.05 USD"` |
| `token` | `str` | Required | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `balance_type` | `str` | Required | Discriminator on a balance object. `COMPANY` selects a `CompanyBalanceObject`; `USER` selects a `UserBalanceObject`. See [Balance Type](page:resources/balances) for the discriminator semantics. |
| `program_token` | `str` | Required | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `program_user_id` | `str` | Optional | Program-assigned identifier for the user. Used by Hosted Portal programs (with `email`) to address payees in transactional and search bodies. See [Scope Discriminator](page:concepts/scope-discriminator).<br><br>**Constraints**: *Minimum Length*: `5`, *Maximum Length*: `100` |
| `prepaid_card_token` | `str` | Optional | Auto-generated unique identifier representing a dest, prefixed with dest-. |
| `related_cards` | `List[str]` | Optional | Array of prepaid cards related to this balance, only populated if the balance is shared between multiple cards (e.g. physical, instant, ApplePay, GooglePay, etc.) |
| `capabilities` | `List[str]` | Required | Capabilities the platform will allow this balance to be used for — for example, `PAYMENT_SOURCE` if the balance can fund outbound payments, `PREPAID_CARD` if it is a prepaid-card balance. See [Balance Capabilities](page:resources/balances) for the value list. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.balance_base import BalanceBase

balance_base = BalanceBase(
    amount='2492.00',
    currency='USD',
    formatted_amount='$2,492.00 USD',
    token='dest-925b8e69-7380-4827-b127-fda0801b090a',
    balance_type='USER',
    program_token='prog-8a907a6a-6aef-d6cb-14a4-301bdfeea9a5',
    capabilities=[
        'PREPAID_CARD',
        'USER_LOADABLE'
    ],
    program_user_id='PQAPI-72e774e1dc536d06b3499797eccae2aa',
    prepaid_card_token='dest-2e4fa4e3-3d31-429b-9f4b-39a2899ba088',
    related_cards=[
        'dest-709c4084-75ca-41a7-99a4-5316ae470dff',
        'dest-ef104634-6c19-4f34-a1b1-9c92722d0c62',
        'dest-e2f2ae9f-dfdd-4045-bdb7-a5a4460e3a99'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

