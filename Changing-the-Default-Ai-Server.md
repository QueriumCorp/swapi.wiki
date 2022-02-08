Follow this instruction if swapi is running on a code based that is prior to git commit 0c2fcefa7033c8c615dda46fc7043a296b203d88 (load balancing).

# Configuring Ai servers
1. Login to swapi server on AWS
```
ssh swapiHostName
```
2. Change to 
```
cd /home/ubuntu/repos/swapi
```
3. Change the `SWSERVER` variable in `.env` to a URL of an Ai server. .
The following is an example of .env file:
```
SWSERVER='https://stepwise.querium.com/webMathematica/api/'
```
4. Find the id of swapi in the process manager. swapi is listed as "server". Most cases, it should be `0`
```
pm2 status
```
5. Restart the service
```
pm2 restart 0
```

NOTE:
https://stepwise.querium.com/webMathematica/api/ points to https://stepwiseai02.querium.com/webMathematica/api/
