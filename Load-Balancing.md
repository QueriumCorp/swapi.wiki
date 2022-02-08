We can distribute swapi requests among available Ai servers to improve throughput. This feature is available at git commit 0c2fcefa7033c8c615dda46fc7043a296b203d88 (git branch: multiAiServers).

# Configuring Ai servers
1. Login to swapi server on AWS
```
ssh swapiHostName
```
2. Change to 
```
cd /home/ubuntu/repos/swapi
```
3. Edit the `AISERVERS` variable in `.env`. `AISERVERS` is a JSON that is JSON.stringify()ed. The `AISERVERS` variable contains a list of available Ai servers. Each server has the following fields
> * name: A name that will be encoded in the session token (JWT). It's not a good idea to use the server url because the session token can be [decoded](https://jwt.io/).
> * url: URL of an Ai server
> * [power]: [optional] field specifies the capability of the Ai server. Probability of getting selected increases with the higher value. Value 2 is twice as likely to be select as Value 1. If no power field is given, value of 1 is assigned by default.
The following is an example of .env file:
```
SWSERVER='https://stepwise.querium.com/webMathematica/api/'
AISERVERS='[{"name":"ai04","url":"https://stepwiseai04.querium.com/webMathematica/api/","power":1},{"name":"ai02","url":"https://stepwiseai02.querium.com/webMathematica/api/","power":1}]'
```
4. Find the id of swapi in the process manager. swapi is listed as "server". Most cases, it should be `0`
```
pm2 status
```
5. Restart the service
```
pm2 restart 0
```

NOTE
In any of the following scenarios, swapi uses an Ai server specified by `SWSERVER`:
* `AISERVERS` is missing in the .env
* `AISERVERS` is an invalid JSON string
* aiName ("name") in the session token cannot be found in `AISERVERS`