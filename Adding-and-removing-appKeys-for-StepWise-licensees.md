You can add a new appKey for a new licensee to the environment in the .env file.  The list of valid appKey values is in the environment variable named VALID_APP_KEYS, which you can set in the .env file in the directory where the server runs.  The code to query this list is in plugins/validAppKey.js

The legacy version of plugins/validAppKey.js that is running on swapiproduction (qq-stepwise-api.querium.com) at AWS as of July 2024 has a fixed list of keys in the source file, so you'd need to modify that file. That version does not use the environment variable.

`    const validAppKeys = ["FOO", "BAR", "BAZ"];`

Whether you change the list of appKeys via the .env file, or by modifying validAppKey.js, you'll need to restart the service for the change to take effect.

```
pm2 restart server
```

You can invalidate appKeys by removing them from the list of valid app keys and restarting the service.

