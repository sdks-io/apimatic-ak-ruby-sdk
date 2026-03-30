
# Citi Bank Investment Details

*This model accepts additional fields of type Object.*

## Structure

`CitiBankInvestmentDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `holdings` | [`CitiBankInvestmentHoldings`](../../doc/models/citi-bank-investment-holdings.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "holdings": {
    "assetClasses": [
      {
        "assetClass": "assetClass2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "assetClass": "assetClass2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "changeInPrice": 194.28,
    "currency": {
      "currencyCode": "currencyCode0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "currentUnitPrice": 252.16,
    "currentUnitPriceDate": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

