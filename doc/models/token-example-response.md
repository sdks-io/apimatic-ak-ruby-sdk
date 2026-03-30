
# Token Example Response

*This model accepts additional fields of type Object.*

## Structure

`TokenExampleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token_type` | `String` | Required | - |
| `expires_in` | `Integer` | Required | - |
| `refresh_token` | `String` | Required | - |
| `id_token` | `String` | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "token_type": "bearer",
  "expires_in": 86399,
  "refresh_token": "ChlnNm5hdWV4ZWN0aWdpdmJvdn...ZXZwbXNpaXh5ZWN6dWE3a21kbjZt",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjJ...lAQGaJAsWlA3YdBBaL2ftE-v2g4fctKOug",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

