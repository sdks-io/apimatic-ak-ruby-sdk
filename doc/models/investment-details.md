
# Investment Details

*This model accepts additional fields of type Object.*

## Structure

`InvestmentDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `investment_account` | [USBank-Investment](../../doc/models/us-bank-investment.md) \| [CitiBank-Investment](../../doc/models/citi-bank-investment.md) \| nil | Optional | This is a container for any-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "investmentAccount": {
    "accountId": "accountId2",
    "accountType": "accountType2",
    "accountNumberDisplay": "accountNumberDisplay8",
    "currency": {
      "currencyCode": "currencyCode0",
      "currencyRate": 27.48,
      "originalCurrencyCode": "originalCurrencyCode4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "description": "description2",
    "error": {
      "code": 24,
      "message": "message4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

