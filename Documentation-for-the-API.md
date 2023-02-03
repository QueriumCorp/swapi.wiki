The best info about the API is the swagger documentation on the product server:

[https://qq-stepwise-api.querium.com/swagger/static/index.html](https://qq-stepwise-api.querium.com/swagger/static/index.html)

The 'start' API call returns a [JSON Web Token](https://jwt.io/) (JWT) to identify a student session. That returned parameter is named "sessionToken". That same JWT needs to be passed back in as a "sessionToken" parameter for all subsequent API calls for that session.

You can use the "Debugger" page on jwt.io do decode the contents of a JWT.  The form of the JWT payload for a sessionToken looks like this:

`{
  "id": "QUES-2001",
  "studentId": "Rob Mitola",
  "aiName": "default",
  "startedAt": 1675371593294,
  "iat": 1675371593
}`

