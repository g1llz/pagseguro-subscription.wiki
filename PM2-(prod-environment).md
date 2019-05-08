### PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and to facilitate common system admin tasks.

Before start:
+ copy the file `example.ecosystem.config.js` and rename to `ecosystem.config.js`.
+ change the file with your production credentials 😄 
+ finally `pm2 start ecosystem.config.js` to run!  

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

See more [PM2](https://github.com/Unitech/pm2) ❤️ 