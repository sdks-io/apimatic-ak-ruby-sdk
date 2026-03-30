
# Line Item

*This model accepts additional fields of type Object.*

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Optional | The amount of money attributable to this line item |
| `check_number` | `Float` | Optional | Check number |
| `description` | `String` | Optional | The description of the line item |
| `image_ids` | `Array[String]` | Optional | Array of image identifiers (unique to transaction) used to retrieve images of check or transaction receipt |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Transaction) used to retrieve images of checks or transaction receipts, or invoke other APIs |
| `memo` | `String` | Optional | Secondary item description |
| `reference` | `String` | Optional | A reference number |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 197.28,
  "checkNumber": 134.12,
  "description": "description6",
  "imageIds": [
    "imageIds5",
    "imageIds6",
    "imageIds7"
  ],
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

