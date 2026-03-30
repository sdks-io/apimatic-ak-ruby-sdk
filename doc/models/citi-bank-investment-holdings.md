
# Citi Bank Investment Holdings

*This model accepts additional fields of type Object.*

## Structure

`CitiBankInvestmentHoldings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_classes` | [`Array[AssetClassCitiBankInvestmentHoldings]`](../../doc/models/asset-class-citi-bank-investment-holdings.md) | Optional | - |
| `change_in_price` | `Float` | Optional | - |
| `currency` | [`CurrencyCitiBankInvestmentHoldings`](../../doc/models/currency-citi-bank-investment-holdings.md) | Optional | - |
| `current_unit_price` | `Float` | Optional | - |
| `current_unit_price_date` | `DateTime` | Optional | - |
| `holding_name` | `String` | Optional | - |
| `holding_type` | `String` | Optional | - |
| `market_value` | `Float` | Optional | - |
| `security_id` | `String` | Optional | - |
| `symbol` | `String` | Optional | - |
| `units` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClasses": [
    {
      "assetClass": "assetClass2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "changeInPrice": 43.26,
  "currency": {
    "currencyCode": "currencyCode0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "currentUnitPrice": 154.86,
  "currentUnitPriceDate": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

