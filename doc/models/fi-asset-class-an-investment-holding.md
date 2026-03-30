
# Fi Asset Class an Investment Holding

*This model accepts additional fields of type Object.*

## Structure

`FiAssetClassAnInvestmentHolding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_class` | `String` | Optional | FI-specific asset class |
| `percent` | `Float` | Optional | Percentage of asset class that falls under this asset |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "assetClass0",
  "percent": 137.32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

