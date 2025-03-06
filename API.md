# The documentation for the api

### Some information
- 🔒 Before the api route means it requires the Authorization header with a valid access token of the user
- {{baseUrl}} in the URLs means the host (example: http://localhost:3000)
- The word before the API route means the type of the request

---

# User
## PUT {{baseUrl}}/api/user
This request is used to create new users.
For example a user registers

The password is sent in plain text but its stored hashed and salted🧂

### Header
```http
Content-Type: application/json
```

### Body
```http
{
    "username": "MyUsername",
    "email": "example@example.com",
    "birthdate": "1999-01-01",
    "first_name": "Jhon",
    "last_name": "Doe",
    "password": "Pass123@"
}

```
Field validation
```js
// RegExp
email: /^[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/                              //valid email format
password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$/    //has to contain at least a capital and a lowercase letter a number and a special character [@$!%*#?&] with the minimum length of 8 characters
username: /^[a-zA-Z0-9_]{3,32}/                                                       // Between 3 and 32 characters can contain underscores _
name: /^[a-zA-Z]{3,35}/                                                               // Between 3 and 32 characters. Its applied to the first and last name


```
### Returns
```json
{
  "context": "User/Create",
  "method": "PUT",
  "params": {
    "username": "MyUsername",
    "email": "example@example.com",
    "birthdate": "1999-01-01",
    "first_name": "Jhon",
    "last_name": "Doe"
  },
  "data": {
    "id": "<userId>",
    "username": "MyUsername",
    "email": "example@example.com",
    "profile_picture": null,
    "birthdate": "1999-01-01T00:00:00.000Z",
    "first_name": "Jhon",
    "last_name": "Doe",
    "description": null,
    "created_at": "<Current date ISO format>",
    "password": "🧂hash🧂",
    "email_verified": false
  }
}
```

## POST {{baseUrl}}/api/user/login

### Header
```http
Content-Type: application/json
```

### Body
```http
{
    "email":"example@example.com",
    "password":"Pass123@"
}
```

Field validation
```js
// RegExp
email: /^[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/                              //valid email format
password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$/    //has to contain at least a capital and a lowercase letter a number and a special character [@$!%*#?&] with the minimum length of 8 characters

```
### Returns
```json
{
  "context": "UserLogin",
  "method": "POST",
  "params": {
    "email": "example@example.com",
    "password": "Pass123@"
  },
  "data": {
    "totalItems": 1,
    "items": [
      {
        "token": "Bearer <JWT token>"
      }
    ]
  }
}
```

## 🔒 GET {{baseUrl}}/api/user/
Get data about the authorized user

### Returns
```json
{
  "context": "User/Get",
  "method": "GET",
  "data": {
    "id": "<userId>",
    "username": "MyUsername",
    "email": "example@example.com",
    "profile_picture": "<URL of profile picture>",
    "birthdate": "1990-01-01T00:00:00.000Z",
    "first_name": "Jhon",
    "last_name": "Doe",
    "description": "<Description of user>",
    "created_at": "<Creation date ISO format>",
    "password": "🧂hsh🧂",
    "email_verified": false
  }
}
```

## GET  {{baseUrl}}/api/user/verifyEmail
Supposed to be sent to the user on the provided email to verify that it is owned by them
### Querry parameters
```
id     <userId>
email  example@example.com
```
### Returns
```json

{
  "context": "user/verifyEmail",
  "method": "GET",
  "params": {
    "id": "<userid>",
    "email": "example@example.com"
  },
  "data": {
    "totalItems": 1,
    "items": [
      {
        "email_verified": true
      }
    ]
  }
}
```
