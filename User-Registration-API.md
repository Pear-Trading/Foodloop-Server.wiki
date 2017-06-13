# User Registration API

## `POST /api/register`

Takes a `application/json` payload. The JSON can be one of the following types:

* Customer Registration
* Organisation Registration

### Request JSON

#### Customer Registration

```
{
  token : <signup token>,
  usertype : 'customer',
  email : <email (used for login)>,
  display_name : <preferred user name>,
  full_name : <customer full name>,
  postcode : <customer postcode>,
  year_of_birth : <customer year of birth>,
  password : <password (used for login)>
}
```

Where `year_of_birth` is between 10 and 150 years in the past.

#### Organisation Registration

```
{
  token : <signup token>,
  usertype : 'organisation',
  email : <email (used for login)>,
  name : <organisation name>,
  street_name : <organisation street address>,
  town : <organisation village/town/city>,
  postcode : <organisation postcode>,
  password : <password (used for login)>
}
```

### Response JSON

#### Success

Response code of `200 OK`

```
{
  success : true,
  message : 'Registered Successfully'
}
```

#### Failure

If something is missing from the request, or is invalid, you will get a response code of `400 BAD REQUEST` and the following:

```
{
  success : false,
  message : <error message>
  error : <error type>
}
```

If there was a server error, you will get a `500 SERVER ERROR` and possibly the following:

```
{
  success : false,
  message : 'An unknown error occurred when adding the transaction'
  error : 'server_error'
}
```

The error messages should describe what was wrong with the submission