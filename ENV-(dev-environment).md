### This file is an environment file and should be used to develop but in production will be used PM2.

> The development has been much easier since the invention of the `.env` file. You can easily set your environment variables and values with the syntax `ENV_VARIABLE=VALUE` and boom! These variables got loaded as your environment variables, making it possible to get quick access to them.

Below has a resume of all variable of your file. Before start:
+ copy `.env.example` and rename to `.env`.

**1 - Credentials**

Put your credentials of PagSeguro sandbox. This credentials you should get at [PagSeguro SandBox](https://sandbox.pagseguro.uol.com.br)
```js
PAG_URL=https://ws.sandbox.pagseguro.uol.com.br
PAG_EMAIL=
PAG_TOKEN=
```

**2 - URL to send return of PagSeguro notifications**

Put here the URL that receives the return of all notifications sends by PagSeguro. They send all status change of signature through these notifications.

**_PAGSEGURO send notification via POST method._
```js
URL_NOTIFICATION=
```

**3 - JWT**

This secret key will be used to decode the JSON Web Token. We suggest that you think in a secret and generate an md5 hash of your secret.
```js
JWT_SECRET=
```

**4 - Port**
*(the port where your server listen)*
```js
PORT=3456
```

**5 - Slack notify**

Slack credentials to receive errors notifications on a channel. More in [Slack API](https://api.slack.com/incoming-webhooks) ❤️ 
```js
MY_SLACK_WEBHOOK_URL=
USE_SLACK=true
```

**6 - DB config**
```js
MYSQL_HOST=
MYSQL_USER=
MYSQL_PASSWORD=
MYSQL_DATABASE=
```
