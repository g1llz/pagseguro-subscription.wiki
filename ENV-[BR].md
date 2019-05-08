### Este é o arquivo de variáveis de ambiente e deve ser usado apenas para o desenvolvimento. Em produção usaremos o PM2.

> O desenvolvimento ficou muito mais fácil após a invenção dos arquivos `.env`. Você pode facilmente setar suas variáveis de ambiente (e seus valores) usando a syntax `ENV_VARIABLE=VALUE` e pronto!

Abaixo temos um resumo de cada variável de ambiente no arquivo.  
Antes de iniciar faça:
+ copie o arquivo `.env.example` e renomeio para `.env`.

**1 - Credenciais**

Coloque suas credenciais do PagSeguro sandbox. As mesmas podem ser obtidas acessando [PagSeguro SandBox](https://sandbox.pagseguro.uol.com.br)
```js
PAG_URL=https://ws.sandbox.pagseguro.uol.com.br
PAG_EMAIL=
PAG_TOKEN=
```

**2 - URL que receberá as notificações enviados pelo PagSeguro**

Informe a URL que receberá todas as notificações enviadas pelo PagSeguro. Eles enviam todos os status de mudanças ocorridas na assinatura através dessas notificações.
  
**_O PAGSEGURO envia a requisição através do método POST._
```js
URL_NOTIFICATION=
```

**3 - JWT**

Essa chave deve ser usada para decodificar o JSON Web Token. Nós sugerimos que você pense em uma chave e depois use uma ferramenta md5 para encriptar a chave antes de coloca-la abaixo.
```js
JWT_SECRET=
```

**4 - Porta**
*(a porta onde a aplicação vai rodar)*
```js
PORT=3456
```

**5 - Notificação no Slack**

Credenciais do Slack para receber as notificações de erros em um canal específico. Saiba mais acessando [Slack API](https://api.slack.com/incoming-webhooks) ❤️ 
```js
MY_SLACK_WEBHOOK_URL=
USE_SLACK=true
```

**6 - Configurações do Banco de Dados**
```js
MYSQL_HOST=
MYSQL_USER=
MYSQL_PASSWORD=
MYSQL_DATABASE=
```
