
# Payment Network Supported by Account

This provides details required to execute a transaction against the account within the payment network

*This model accepts additional fields of type Object.*

## Structure

`PaymentNetworkSupportedByAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bank_id` | `String` | Optional | Bank identifier used by the payment network ie. Routing Number |
| `identifier` | `String` | Optional | The number used to identify the account within the payment network. If identifierType is ACCOUNT_NUMBER, this is the account number. |
| `identifier_type` | `String` | Optional | Type of identifier |
| `type` | `String` | Optional | Type of payment network |
| `transfer_in` | `TrueClass \| FalseClass` | Optional | Can transfer funds to the account using this information |
| `transfer_out` | `TrueClass \| FalseClass` | Optional | Can transfer funds from the account using this information |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "bankId": "bankId0",
  "identifier": "identifier2",
  "identifierType": "identifierType4",
  "type": "type0",
  "transferIn": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

