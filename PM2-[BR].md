### O PM2 é um gerenciador de processor para aplicações Node.js em produção. Ele permite que você mantenha suas aplicações online para sempre, dando reload automático caso sua aplicação saia do ar. Ele veio para facilitar as tarefas mais comuns na administração de uma aplicação.

Antes de começar:
+ copie o arquivo `example.ecosystem.config.js` e renomeie para `ecosystem.config.js`.
+ altere os arquivos com seus dados de produção 😄 
+ finalmente use `pm2 start ecosystem.config.js` para rodar!

```js
apps: [{
        name: 'pseg',
        script: './src/index.js',
        instances: 0,
        exec_mode: 'cluster',
        env: {
            URI: '/api/v1',
            PAG_URL: 'https://ws.pagseguro.uol.com.br',
            PAG_EMAIL: 'XXXXXX@XXXXXX.XXX.XX',
            PAG_TOKEN: 'XXXXXX',
            URL_NOTFICATION: 'XXXXXX',
            JWT_SECRET: 'XXXXXX',
            PORT: 3003,
            MY_SLACK_WEBHOOK_URL: 'XXXXXX',
            MYSQL_HOST: 'XXXXXX',
            MYSQL_USER: 'XXXXXX',
            MYSQL_PASSWORD: 'XXXXXX',
            MYSQL_DATABASE: 'XXXXXX'
        }
    }]
```

Saiba mais sobre [PM2](https://github.com/Unitech/pm2) ❤️ 