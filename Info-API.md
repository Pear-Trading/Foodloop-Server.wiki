# Info API

_Last Updated 2017-04-23_

The Info API consists of endpoints which are useful lookup tables for various sections of the app.

## Ages Endpoint

### `GET /api/info/ages`

Returns a JSON object. ID is used during User Registration for Customers.

```
{
  ages : [
    {
      id : <age_range id>
      string : <age_range display string>
    }
    ...
  ]
}
```