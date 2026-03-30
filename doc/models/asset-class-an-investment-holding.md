
# Asset Class an Investment Holding

*This model accepts additional fields of type Object.*

## Structure

`AssetClassAnInvestmentHolding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_class` | [`AssetClassAssetClass`](../../doc/models/asset-class-asset-class.md) | Optional | - |
| `percent` | `Float` | Optional | Percentage of asset class that falls under this asset |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "SMALLSTOCK",
  "percent": 58.34,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

