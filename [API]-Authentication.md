### Authentication [/auth]  
```js
URI: https://your-example.io/api/v1/auth
```
### Get your access token [ POST ]

> The access token is required for almost all requests in API.

**REQUEST**    
+ HEADERS
```js
Content-Type: application/json;charset=ISO-8859-1
```
+ BODY
```js            
{ 
    "email": "your@email.com",
    "password": "password"     
}
```
**RESPONSE**  
+ **200** (application/json)
```js
{ 
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."     
}
```
+ **400** (application/json)
```js
{ 
    "status": 400,
    "error": "email and password is required"     
}
```
+ **401** (application/json)
```js
{
    "status": 401,
    "message": "email or password is incorrect"
}
```
+ **500** (application/json)
```js
{
    "status": 500,
    "message": "MySQL Error"
}
```