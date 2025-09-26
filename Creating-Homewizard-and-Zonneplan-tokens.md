For creating tokens for the P1 meter and Homewizard batteries, consult the Homewizard documentation:<br/>
https://api-documentation.homewizard.com/docs/v2/authorization

For creating tokens for Zonneplan, follow the following steps. It is the easiest to use a tool like **[Postman](https://www.postman.com/)** for this.

1) Login

```http
   POST https://app-api.zonneplan.nl/auth/request   
   Content-Type: application/json;charset=utf-8
   
   {
      "email": "YOUR ZONNEPLAN EMAIL",
   }
```

The response will look like this:

```json
{
  "data": {
    "uuid": "123abcde-a123-1a2b-123f-12345ab12345",
    "email": "YOUR ZONNEPLAN EMAIL",
    "is_activated": false,
    "expires_at": "timestamp"
  }
}
```

**Now go to your e-mail and Approve the login request via the e-mail Zonneplan has sent you. After this you can continue with the next step.**

Copy the `uuid` from the response, you will need it in the next step.

2) Get temporary password

Use the `uuid` from the previous step to request a temporary password:

```http
   GET https://app-api.zonneplan.nl/auth/request/123abcde-a123-1a2b-123f-12345ab12345 
```

The response will look like this:

```json
{
  "data": {
    "uuid": "123abcde-a123-1a2b-123f-12345ab12345",
    "email": "YOUR ZONNEPLAN EMAIL",
    "password": "YOUR_TEMPORARY_PASSWORD",
    "is_activated": true,
    "expires_at": "timestamp"
  }
}
```

You will need the `password` from the response in the next step.

3) Request a new access and refresh token

```http
    POST https://app-api.zonneplan.nl/oauth/token    
    Content-Type: application/json

    {
        "grant_type": "one_time_password",
        "email": "YOUR ZONNEPLAN EMAIL",
        "password": "YOUR_TEMPORARY_PASSWORD"
    }
```

The response will look like this:

```json
{
  "token_type": "Bearer",
  "expires_in": 28800,
  "access_token": "YOUR_ACCESS_TOKEN",
  "refresh_token": "YOUR_REFRESH_TOKEN"
}
```

Use the `access_token` and `refresh_token` in your configuration file. The application will handle token refresh automatically from now on.