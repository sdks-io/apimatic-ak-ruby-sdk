
# Currency

*This model accepts additional fields of type Object.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency_code` | `String` | Optional | ISO 4217 currency code |
| `currency_rate` | `Float` | Optional | - |
| `original_currency_code` | `String` | Optional | ISO 4217 currency code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "currencyCode": "currencyCode8",
  "currencyRate": 189.2,
  "originalCurrencyCode": "originalCurrencyCode4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

