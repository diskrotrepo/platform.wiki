# OAuth Authentication

Diskrot provides two methods for authentication: anonymous and username/password. You'd use anonymous if you do not care about providing users with ability to store data, but for just about everything else you'll want to following the username/password flow.

# Username Password Flow

**Generate a CSRF State**

While optional, it's certainly a good practice, and easy to implement to protect your application. Prior to making a request to diskrot, generate a CSRF state token as follows:

**Example Implementation**

```dart
final r = Random.secure();
final bytes = List<int>.generate(length, (_) => r.nextInt(256));
return base64Url.encode(bytes).replaceAll('=', '');
```

Store this token in the browser's local storage for look up following authentication.

## Performing an Authorization Request

You will call https://login.diskrot.com/oauth2/authorize with following query parameters

* client_id: The UUID provided to you when you onboarded your application through developer.diskrot.com
* redirect_uri: Where you want post login to redirect a user following successful authentication
* response_type: This will always be "code"
* state: The value of the CSRF for validation following successful authentication

## Requesting Token following Callback

Provided the user's credentials are valid, login.diskrot.com will redirect the user to the redirect_uri provided in the authorize request. That redirection will contain the following query parameters.

* code: A value to passed to the token endpoint in exchange for a valid Bearer token
* state: The CSRF token you generated within your web app
* error: Any error code
* error_description: Any error description

**Callback Validation**

The return request is considered valid if the following states are true:

1. The parameter `error` IS null
2. The `state` value matches the value you generated prior to making the authorization call
3. The parameter `code` IS NOT null

**Token Exchange**

In order to get a valid Bearer token you must pass the one-time use code returned by the callback to the following endpoint: https://api.diskrot.com/v1/authentication/token

**method:** 
POST

**header:**

```
Content-Type: application/x-www-form-urlencoded
```

**body:**
```
'grant_type': 'authorization_code',
'code': <code>,
'redirect_uri': <redirectUri>,
'client_id': <applicationId>,
```

Provided the code, redirectUri, origin, and application match, you will receive the following response:

```json
{
   "idToken": "<idToken>",
   "refreshToken": "<refreshToken>",
   "expiresIn": "<time in seconds the id Token is valid>",
   "email": "<email address of user>",
   "localId": "<user id>"
}
```

**Token Refresh**

**id tokens** are good for 60 minutes, at which point they will expire and your application will need to request a new id token using a **refresh token** which is good for 30 days. In order to refresh your id token you will call the following endpoint: https://api.diskrot.com/v1/authentication/refresh

**Method**: 
POST

Header:
```
{
 'Accept': 'application/json'
}
```

Body:

```json
{ 
  "refreshToken": "<refreshToken>"
}
```

In exchange you will receive the following:


```json
{
   "idToken": "<idToken>",
   "refreshToken": "<refreshToken>",
   "expiresIn": "<time in seconds the id Token is valid>",
   "email": "<email address of user>",
   "localId": "<user id>"
}
```

# Anonymous Login

The anonymous flow is more simple, but provides less functionality. There is no redirect uri provided, you merely request tokens. There is still a requirement for the application to have been onboarded to the developer.diskrot.com portal.

**Token Exchange**

In order to get a valid Bearer token you will call the following endpoint: https://api.diskrot.com/v1/authentication/token

**method:** 
POST

**header:**

```
Content-Type: application/x-www-form-urlencoded
```

**body:**
```
'grant_type': 'anonymous',
'client_id': <applicationId>,
```

Provided the application id exists and the request is from the expected origin, you will receive the following response:

```json
{
   "idToken": "<idToken>",
   "refreshToken": "<refreshToken>",
   "expiresIn": "<time in seconds the id Token is valid>",
   "email": "<email address of user>",
   "localId": "<user id>"
}
```

**Token Refresh**

If the token has expired, simply request another anonymous token.
