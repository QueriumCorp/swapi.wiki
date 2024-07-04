You can add a new appKey for a new licensee to the environment in the .env file.  The list of valid appKey values is in the environment variable named VALID_APP_KEYS.  The code to query this list is in plugins/validAppKey.js

The legacy version of plugins/validAppKey.js that is running on swapiproduction (qq-stepwise-api.querium.com) at AWS as of July 2024 has a fixed list of keys in the source file, so you'd need to modify that file.  That version does not use the environment variable.

`    const validAppKeys = ["FOO", "BAR", "BAZ"];`

If you change the list of appKeys you'll need to restart the service.

```
pm2 restart server
```