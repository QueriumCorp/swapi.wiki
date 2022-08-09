# Stops logging

The swapi server logs all of the requests and responses in `/home/ubuntu/.pm2/logs/swapi_log.json`. Some weird reason it stops logging. Try restarting swapi:
```
ssh <swapi server>
pm2 status // find swapi ID
pm2 restart <swapi ID>
```

