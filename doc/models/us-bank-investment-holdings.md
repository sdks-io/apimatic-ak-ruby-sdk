
# Us Bank Investment Holdings

*This model accepts additional fields of type Object.*

## Structure

`UsBankInvestmentHoldings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_classes` | [`Array[AssetClass]`](../../doc/models/asset-class.md) | Optional | - |
| `average_cost` | `TrueClass \| FalseClass` | Optional | - |
| `change_in_price` | `Float` | Optional | - |
| `currency` | [`Currency`](../../doc/models/currency.md) | Optional | - |
| `current_unit_price` | `Float` | Optional | - |
| `current_unit_price_date` | `DateTime` | Optional | - |
| `debt_security` | [`DebtSecurity`](../../doc/models/debt-security.md) | Optional | - |
| `description` | `String` | Optional | - |
| `fi_asset_classes` | [`Array[FiAssetClass]`](../../doc/models/fi-asset-class.md) | Optional | - |
| `fi_attributes` | [`Array[FiAttribute]`](../../doc/models/fi-attribute.md) | Optional | - |
| `holding_id` | `String` | Optional | - |
| `holding_name` | `String` | Optional | - |
| `holding_type` | `String` | Optional | - |
| `market_value` | `Float` | Optional | - |
| `mutual_fund_security` | [`MutualFundSecurity`](../../doc/models/mutual-fund-security.md) | Optional | - |
| `option_security` | [`OptionSecurity`](../../doc/models/option-security.md) | Optional | - |
| `original_purchase_date` | `DateTime` | Optional | - |
| `other_security` | `Object` | Optional | - |
| `purchased_price` | `Float` | Optional | - |
| `security_id` | `String` | Optional | - |
| `security_id_type` | `String` | Optional | - |
| `stock_security` | `Object` | Optional | - |
| `sweep_security` | `Object` | Optional | - |
| `symbol` | `String` | Optional | - |
| `tax_lots` | [`Array[TaxLot]`](../../doc/models/tax-lot.md) | Optional | - |
| `units` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClasses": [
    {
      "assetClass": "assetClass2",
      "percent": 174.1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "assetClass": "assetClass2",
      "percent": 174.1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "averageCost": false,
  "changeInPrice": 152.88,
  "currency": {
    "currencyCode": "currencyCode0",
    "currencyRate": 27.48,
    "originalCurrencyCode": "originalCurrencyCode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "currentUnitPrice": 210.76,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

