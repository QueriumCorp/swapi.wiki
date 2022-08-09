# Stops logging

The swapi server logs all of the requests and responses in `/home/ubuntu/.pm2/logs/swapi_log.json`. Some weird reason it stops logging. Try restarting swapi:
```
ssh <swapi server>
pm2 status // find swapi ID
pm2 restart <swapi ID>
```

The timestamps recorded in the logged transactions are UNIX epoch times, e.g.
```
"time":1660054371413
```
You can convert these until human-readable dates using a website like this one:
```
https://www.epochconverter.com/
```
