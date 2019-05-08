### Session ID [/start-payment]  
🇧🇷  
`ID de sessão`
```js
URI: https://your-example.io/api/v1/start-payment [GET]
```
> PagSeguro session ID is required to generate the hash of transaction and the token of the card.  
🇧🇷  
`ID de sessão do PagSeguro é obrigatório para gerar o hash da transação e o token do cartão de crédito.`

**REQUEST**    
+ HEADERS
```js
Content-Type: application/json;charset=ISO-8859-1
x-access-token: 'YOUR_TOKEN'
```
**RESPONSE**  
+ **200** (application/json)
```js
{ 
    "620f99e348c24f07877c927b353e49d3"     
}
```
+ **401** (application/json)
```js
{ 
    "status": 401,
    "error": "resource unauthorized"     
}
```
+ **404** (application/json)
```js
{
    "status": 404,
    "error": "resource not found"
}
```