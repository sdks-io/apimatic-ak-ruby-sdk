
# Currency Entity

Indicates the currency code used by the account. May also include currency rate.

*This model accepts additional fields of type Object.*

## Structure

`CurrencyEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency_code` | `String` | Optional | Iso 4217 currency code.<br><br>**Default**: `'USD'` |
| `currency_rate` | `Float` | Optional | Currency rate between original and converted currency. |
| `original_currency_code` | `String` | Optional | Iso 4217 currency code. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "currencyCode": "USD",
  "currencyRate": 203.06,
  "originalCurrencyCode": "originalCurrencyCode0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

