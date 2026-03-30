
# Business Customer Entity Customer

The business customer information, only used if 'type' is 'BUSINESS'.

*This model accepts additional fields of type Object.*

## Structure

`BusinessCustomerEntityCustomer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of business customer |
| `registered_agents` | [`Array[CustomerName]`](../../doc/models/customer-name.md) | Optional | A list of registered agents who act on behalf of the business customer |
| `registered_id` | `String` | Optional | The registered tax identification number (TIN) or other identifier of business customer |
| `industry_code` | [`IndustryCode`](../../doc/models/industry-code.md) | Optional | Industry code and type |
| `domicile` | [`Domicile`](../../doc/models/domicile.md) | Optional | The country and region of the business customer's location |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "registeredAgents": [
    {
      "first": "first6",
      "middle": "middle6",
      "last": "last0",
      "prefix": "prefix8",
      "suffix": "suffix0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "first": "first6",
      "middle": "middle6",
      "last": "last0",
      "prefix": "prefix8",
      "suffix": "suffix0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "registeredId": "registeredId6",
  "industryCode": {
    "type": "type8",
    "code": "code0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "domicile": {
    "region": "region2",
    "country": "country0",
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

