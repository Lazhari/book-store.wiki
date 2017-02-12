# GET /api/authors

## Sucess Response 

```
200 OK 

[{
    "name": "String",
    "bio": "String",
    "birth_year": 1902,
    "country": "string"
}]
```

## Server Error 
```
500 Server Error

{
  status: 500,
  error: 'Something went wrong'
}
```

# GET /api/authors/:id

## Success Response 

```
200 OK

{
  "name": "String",
  "bio": "String",
  "birth_year": 1902,
  "country": "string"
}
```

## Invalid ID Erorr

```
400 Bad Request
 
{
  "message": "Cast to ObjectId failed for value \"90\" at path \"_id\" for model \"author\"",
  "name": "CastError",
  "stringValue": "\"90\"",
  "kind": "ObjectId",
  "value": "90",
  "path": "_id"
}
```
## Not Found Error

```
404 Not Found 

{
  "message": "Author not found!",
  "id": "589e027259f531603fe40322"
}
```

# POST /api/authors

## Success Response
```
201 Created 
{
  message: "Author successfully add!"
  author: {
    "name": "String",
    "bio": "String",
    "birth_year": 1902,
    "country": "string"
  }
}
```
## Validation Error
```
400 Bad Request

{
  "errors": {
    "name": {
      "message": "Path `name` is required.",
      "name": "ValidatorError",
      "properties": {
        "type": "required",
        "message": "Path `{PATH}` is required.",
        "path": "name"
      },
      "kind": "required",
      "path": "name"
    },
    "birth_year": {
      "message": "Path `birth_year` is required.",
      "name": "ValidatorError",
      "properties": {
        "type": "required",
        "message": "Path `{PATH}` is required.",
        "path": "birth_year"
      },
      "kind": "required",
      "path": "birth_year"
    },
  "message": "book validation failed",
  "name": "ValidationError"
}
```

# PUT /api/authors/:id

## Success Response
```
200 OK
{
  "message": "Author updated!",
  "book": {
    "_id": "589e027259f531603fe40321",
    "name": "Eric Elliot",
    "birth_year": 2016,
    "bio": "JavaScript Senior",
    "country": "US"
  }
}
```

## Validation Error

```
400 Bad Request

{
  "errors": {
    "pages": {
      "message": "Cast to Number failed for value \"1978a\" at path \"birth_year\"",
      "name": "CastError",
      "stringValue": "\"2016a\"",
      "kind": "Number",
      "value": "2016a",
      "path": "birth_year",
      "reason": {
        "message": "Cast to number failed for value \"1978a\" at path \"birth_year\"",
        "name": "CastError",
        "stringValue": "\"1978a\"",
        "kind": "number",
        "value": "350a",
        "path": "birth_year"
      }
    }
  },
  "message": "author validation failed",
  "name": "ValidationError"
}
```

## Not Found Error
```
404 Not Found

{
  "message": "Author not found!",
  "id": "58a0b1bb1591b60d1424978c"
}
```

## Invalid ID Error
```
400 Bad Request
{
  "message": "Cast to ObjectId failed for value \"{ _id: '59' }\" at path \"_id\" for model \"author\"",
  "name": "CastError",
  "stringValue": "\"{ _id: '59' }\"",
  "kind": "ObjectId",
  "value": {
    "_id": "59"
  },
  "path": "_id"
}
```

# DELETE /api/authors/:id

## Success Response 
```
200 OK 

{
  "message": "Book successfully deleted!",
  "result": {
    "n": 1,
    "ok": 1
  }
}
```
## Not Found Error 

```
404 Not Found

{
  "message": "Book not found!",
  "id": "58a0b1bb1591b60d1424978a"
}
```
## Invalid ID Error 
```
400 Bad Request

{
  "message": "Cast to ObjectId failed for value \"4\" at path \"_id\" for model \"author\"",
  "name": "CastError",
  "stringValue": "\"4\"",
  "kind": "ObjectId",
  "value": "4",
  "path": "_id"
}
```