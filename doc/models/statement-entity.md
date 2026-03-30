
# Statement Entity

An account statement

*This model accepts additional fields of type Object.*

## Structure

`StatementEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Corresponds to accountId in Account entity |
| `statement_id` | `String` | Optional | Long-term persistent identity of the statement |
| `statement_date` | `Date` | Optional | Date of the statement in ISO 8601. |
| `description` | `String` | Optional | Description of statement. Should include description of type of statement: monthly, quarterly, yearly. |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs |
| `status` | [`StatusStatementEntity`](../../doc/models/status-statement-entity.md) | Optional | Availability status of statement |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "accountId": "accountId8",
  "statementId": "statementId2",
  "statementDate": "2016-03-13",
  "description": "description8",
  "links": [
    {
      "href": "href6",
      "action": "PATCH",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "href": "href6",
      "action": "PATCH",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

