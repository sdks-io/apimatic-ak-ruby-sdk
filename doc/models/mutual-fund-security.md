
# Mutual Fund Security

*This model accepts additional fields of type Object.*

## Structure

`MutualFundSecurity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reinvest_capital_gains` | `TrueClass \| FalseClass` | Optional | - |
| `reinvest_dividends` | `TrueClass \| FalseClass` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "reinvestCapitalGains": false,
  "reinvestDividends": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

