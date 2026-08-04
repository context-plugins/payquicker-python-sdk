
# Receipt Details

Detailed information about a receipt including bank account and branch details

*This model accepts additional fields of type Any.*

## Structure

`ReceiptDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bank_account_id` | `str` | Optional | Bank account ID for the bank account |
| `bank_account_id_type` | `str` | Optional | Classifies bank account [field types](page:additional-api-information/bank-account-field-types) |
| `bank_name` | `str` | Optional | Name of the bank the account is registered to |
| `bank_id` | `str` | Optional | The bank id |
| `bank_id_type` | `str` | Optional | Classifies bank account [field types](page:additional-api-information/bank-account-field-types) |
| `branch_address` | `str` | Optional | The bank branch address |
| `branch_city` | `str` | Optional | The bank branch city |
| `branch_id` | `str` | Optional | The bank branch id |
| `branch_name` | `str` | Optional | The bank branch name |
| `branch_postal_code` | `str` | Optional | The bank branch postal code |
| `branch_phone_number` | `str` | Optional | The bank branch phone number |
| `branch_region` | `str` | Optional | The bank branch region |
| `beneficary_tax_id` | `str` | Optional | The beneficiary's tax id |
| `beneficary_tax_id_type` | `str` | Optional | Classifies bank account [field types](page:additional-api-information/bank-account-field-types) |
| `beneficary_name` | `str` | Optional | The name of the person chosen to inherit your account |
| `memo` | `str` | Optional | Optional internal memo, not visible to the user. |
| `note` | `str` | Optional | Optional comments visible to the user. |
| `correlation_token` | `str` | Optional | Token representing the resource. Format is `<prefix>-<uuid>` where the prefix indicates the resource type. See [Tokens](page:concepts/working-with-tokens).<br><br>**Constraints**: *Minimum Length*: `41`, *Maximum Length*: `41`, *Pattern*: `^[a-z]{4}-[0-9A-Fa-f]{8}(?:-[0-9A-Fa-f]{4}){3}-[0-9A-Fa-f]{12}$` |
| `card_expiry_date` | `str` | Optional | Date that the card will expire |
| `card_holder_name` | `str` | Optional | Name of the card's owner |
| `card_number` | `str` | Optional | Unique number on the prepaid card |
| `electronic_wallet_account_number` | `str` | Optional | Account number for the electronic wallet |
| `electronic_wallet_account_number_type` | `str` | Optional | Classifies the field types submitted when creating or updating an electronic-wallet [Instrument](page:resources/instruments) — for example, the wallet's account ID, the registered phone number, or the recipient name. Required fields vary by provider, country, and currency; discover them via `POST /instruments/requirements/search`. |
| `electronic_wallet_government_id` | `str` | Optional | Government ID for the electronic wallet |
| `electronic_wallet_government_id_type` | `str` | Optional | Classifies the field types submitted when creating or updating an electronic-wallet [Instrument](page:resources/instruments) — for example, the wallet's account ID, the registered phone number, or the recipient name. Required fields vary by provider, country, and currency; discover them via `POST /instruments/requirements/search`. |
| `electronic_wallet_type` | `str` | Optional | Provider type of an electronic-wallet [Instrument](page:resources/instruments) — identifies which third-party wallet network the destination uses (e.g., `PAYPAL`, `VENMO`, `AIRTEL_MONEY`). Available providers depend on the payee's country and the program's configuration; discover them via `POST /instruments/requirements/search`. See [Transfer Method Types](page:additional-api-information/transfer-method-types) for the rails reference. |
| `phone_number` | [`PhoneNumberObject`](../../doc/models/phone-number-object.md) | Optional | A phone number with type classifier. |
| `electronic_funds_transfer_type` | `str` | Optional | Underlying electronic-funds-transfer (EFT) operation kind for a bank-rail movement — for example, `MANUAL` (operator-initiated) vs automated rail variants. See [Bank Transfer Types](page:additional-api-information/bank-transfer-types) for the full list. |
| `electronic_funds_transfer_failure_type` | `str` | Optional | The type of failure for a bank transfer. See [EFT Failure Types](page:additional-api-information/eft-failure-types) for the full list of failure codes. |
| `electronic_transfer_status_type` | `str` | Optional | The status of a bank transfer. See [EFT Status Types](page:additional-api-information/eft-status-types) for the full list of statuses. |
| `processor_reference` | `str` | Optional | Unique identifer of the transction at the processing financial institution. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.phone_number_object import PhoneNumberObject
from pqapiv2.models.receipt_details import ReceiptDetails

receipt_details = ReceiptDetails(
    bank_account_id='021000021',
    bank_account_id_type='BANK_ACH_ABA',
    bank_name='JPMorgan Chase Bank',
    bank_id='021000021',
    bank_id_type='BANK_ACH_ABA',
    branch_address='1111 Polaris Parkway',
    branch_city='Columbus',
    branch_id='021000021',
    branch_name='Columbus Main Branch',
    branch_postal_code='43240',
    branch_phone_number='+16142481000',
    branch_region='OH',
    beneficary_tax_id='123-45-6789',
    beneficary_tax_id_type='GOV_TAX_ID',
    beneficary_name='Alberta Purdy',
    memo='Q1 incentive bonus',
    note='Funds delivered same day',
    correlation_token='pmnt-7d631de0-3467-4ece-b408-29dc748ed615',
    card_expiry_date='2029-03',
    card_holder_name='ALBERTA PURDY',
    card_number='483318******4628',
    electronic_wallet_account_number='alberta.purdy@payquicker.testinator.com',
    electronic_wallet_account_number_type='EWALLET_EMAIL',
    electronic_wallet_government_id='123-45-6789',
    electronic_wallet_government_id_type='EWALLET_GOV_TAX_ID',
    electronic_wallet_type='PAYPAL',
    phone_number=PhoneNumberObject(
        number='+16142481000',
        country='US',
        number_type='MOBILE'
    ),
    electronic_funds_transfer_type='ACH',
    electronic_funds_transfer_failure_type='UNDEFINED',
    electronic_transfer_status_type='COMPLETED',
    processor_reference='c3c600111b62426797e8596bd1dcaa5f',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

