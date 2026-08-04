
# Fx Rate

Exchange rate. On transfer-quote responses the `sourceAmount` and `destinationAmount` fields are **always non-negative** (and their formatted counterparts are always sign-free); `rate` itself follows mathematical convention and is unsigned by construction. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative))

*This model accepts additional fields of type Any.*

## Structure

`FxRate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `destination_amount` | `str` | Optional | Allocated money to be sent in the transaction, represented as a string to preserve decimal precision. On transfer-quote responses this value is **always non-negative**, regardless of transfer direction — direction is conveyed by `transferType`, not by sign. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative)) |
| `destination_currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `destination_formatted_amount` | `str` | Optional | Combination of the amount and currency type. On transfer-quote responses this string is **always sign-free** (never contains `-`, `(`, or `)`) — it can be rendered directly without further sign-stripping. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative))<br><br>**Default**: `"$0.05 USD"` |
| `rate` | `str` | Optional | Exchange rate, represented as a string to preserve decimal precision ([learn more](page:concepts/monetary-precision)). |
| `source_amount` | `str` | Optional | Allocated money to be sent in the transaction, represented as a string to preserve decimal precision. On transfer-quote responses this value is **always non-negative**, regardless of transfer direction. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative)) |
| `source_currency` | `str` | Optional | ISO 4217 three-letter currency code (e.g. `USD`, `EUR`, `GBP`). See [Currency Codes](page:additional-api-information/currency-codes) for the supported list.<br><br>**Default**: `"USD"` |
| `source_formatted_amount` | `str` | Optional | Combination of the amount and currency type. On transfer-quote responses this string is **always sign-free** (never contains `-`, `(`, or `)`) — it can be rendered directly without further sign-stripping. ([learn more](page:concepts/monetary-precision#quote-responses-are-always-non-negative))<br><br>**Default**: `"$0.05 USD"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from pqapiv2.models.fx_rate import FxRate

fx_rate = FxRate(
    destination_amount='50.00',
    destination_currency='USD',
    destination_formatted_amount='$0.05 USD',
    rate='0.85',
    source_amount='1.02',
    source_currency='USD',
    source_formatted_amount='$0.05 USD',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

