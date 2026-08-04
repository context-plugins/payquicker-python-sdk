
# Prepaid Card Base

Prepaid card — a payee's payment instrument that can be funded from a user wallet, used at point of sale, and added to mobile wallets (Apple Pay / Google Pay / Samsung Pay) where the program supports it. Each card carries a status, a network (Mastercard / Visa), a country and currency, and a list of capabilities that govern what the card can do (reveal PAN, set PIN, mobile-wallet provisioning, etc.). Token prefix `dest-` (cards share the destination-token namespace with bank-account and electronic-wallet Instruments). See [Prepaid Cards](page:resources/prepaid-cards) and [Sensitive Card Operations](page:resources/sensitive-card-operations) for the PCI-scoped flows that handle PAN, CVV, and PIN.

*This model accepts additional fields of type Any.*

## Structure

`PrepaidCardBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required, Read-only | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `program_user_id` | `str` | Optional, Read-only | Program-assigned identifier for the user. Used by Hosted Portal programs (with `email`) to address payees in transactional and search bodies. See [Scope Discriminator](page:concepts/scope-discriminator).<br><br>**Constraints**: *Minimum Length*: `5`, *Maximum Length*: `100` |
| `card_network` | `str` | Required, Read-only | Card network on which a [prepaid card](page:resources/prepaid-cards) is issued — for example, `MASTER_CARD` or `VISA`. The network affects acceptance, mobile-wallet eligibility, and the regulatory rules under which authorizations are processed. |
| `card_number` | `str` | Required, Read-only | Unique number on the prepaid card |
| `card_package` | `str` | Required, Read-only | Identifier of the card package that governs the physical artwork, packaging, and shipping for a [prepaid card](page:resources/prepaid-cards). Card packages are configured per-program and assigned at card order; consult your PayQuicker representative for the package identifiers available to your program. |
| `country` | `str` | Required, Read-only | Throughout the PayQuicker API, the usage of the 2-letter alpha code is used in place of the country name, e.g., for bank country or residential country. The 2-letter codes adhere to the ISO 3166-1 spec and are listed here for convenience. |
| `created_at` | `datetime` | Required, Read-only | Date and time when the resource was created. ISO 8601 format. |
| `currency` | `str` | Required, Read-only | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list. |
| `cvv` | `str` | Optional, Read-only | Three- or four-digit Card Verification Value (CVV) number displayed on the back of a credit or debit card |
| `expires` | `str` | Optional, Read-only | Date and time at which the object expires. ISO 8601 format. |
| `status` | `str` | Required, Read-only | Current status of the [prepaid card](page:resources/prepaid-cards). See [Card Status Types](page:additional-api-information/card-status-types) for the full list of statuses and allowed transitions. |
| `bank_in_details` | [`List[BankAccountField]`](../../doc/models/bank-account-field.md) | Optional, Read-only | Bank account details for loading funds onto the card |
| `capabilities` | `List[str]` | Optional, Read-only | Available card capabilities and features |
| `user_token` | `str` | Required, Read-only | Auto-generated unique identifier representing a user, prefixed with `user-`.<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^user-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from pqapiv2.models.bank_account_field import BankAccountField
from pqapiv2.models.prepaid_card_base import PrepaidCardBase

prepaid_card_base = PrepaidCardBase(
    token='dest-8a3e8d5c-f799-4b41-9f05-11bbd4b552bb',
    card_network='MASTERCARD',
    card_number='554717******7287',
    card_package='db157bea-2930-4096-9a5b-e7f662734d64',
    country='US',
    created_at=dateutil.parser.parse('2026-05-02T23:06:26.0000000Z'),
    currency='USD',
    status='PENDING_ACTIVATION',
    user_token='user-e3874103-10bd-44cf-ab5b-1b311d57cb94',
    program_user_id='PQAPI-be274f843384f544c5ae0463a7fd87bc',
    cvv='***',
    expires='05/2029',
    bank_in_details=[
        BankAccountField(
            key='BANK_ACH_ABA',
            value='021000021',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        ),
        BankAccountField(
            key='BANK_ACH_ACCOUNT_NUMBER',
            value='1234567890',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    capabilities=[
        'BANK_IN',
        'SET_PIN',
        'APPLEPAY',
        'GOOGLEPAY',
        'SAMSUNGPAY'
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

