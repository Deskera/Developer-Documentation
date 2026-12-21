---
id: oauthv2
title: Deskera OAuth 2.0 V2
sidebar_label: OAuth V2
---

The safe retrieval of secure resources while protecting user credentials can be achieved by OAuth 2.0.

The OAuth 2.0 specification defines a delegation protocol that is useful for conveying authorization decisions across a network of web-enabled applications and APIs. OAuth is used in a wide variety of applications, including providing mechanisms for user authentication. This has led many developers and API providers to incorrectly conclude that OAuth is itself an authentication protocol and to mistakenly use it as such.

Once you have registered as a Deskera developer and received your `client_id` and `client_secret`, they can be used to implement the standard Oauth 2.0 three legged flow to allow user to authorize the application to access Deskera APIs.

### The OAuth connection flow
A user connects to your platform using the following OAuth connection flow:

1. Starting on a page at your site, the user clicks a link that takes them to Deskera App Authentication page, passing along your app's `client_id`.
2. On Deskera's app auth page, the user provides the necessary information for connecting to your platform.s
3. On success, the Deskera app auth page will redirect the user to a `redirect_uri` of your choice along with an authorization code (this code can be used to get access_token and refresh_token for accessing the user's Deskera data).

#### Step 1: The OAuth Link

The Deskera endpoint should receive these parameters:
- `response_type`, with the value **code**
- `scope`, with the value **write**
- `client_id`, with app's client ID generated during registration
- `state` (*optional*), state value


##### Sample OAuth Link

```
https://oauth-staging.deskera.xyz/?client_id=cl_pub_1234&scope=write&state=65921&response_type=code
```

#### Step 2: Users connect their Deskera account

Once on the Deskera App auth page, the user would be prompted to select the organisation he/she would like to connect and asked to authorize the app. Please note user should be already registered with Deskera Books and have atleast one organisation before this step.

#### Step 3: Redirection request with Auth Code

After the user connects their existing account to your platform, we'll redirect the user to the `redirect_uri` (provided at the time of partner registration) with the below parameters
- The `state` value, if any
- The `code`, authorization code that is to be used get the tokens as described in next steps. This auth code is short lived and for one time use only.

##### Sample callback request

```
https://testapp.deskera.com/callback?code=9wSQbM&state=65921
```


Provide the code received in the Step 3 to the API below to get the tokens from Deskera. The `access_token` can be used to make API calls to Deskera Books and the `refresh_token` can be used to fetch a new `access_token` in case it expires.

The `Authorization` header consists of Basic + baseEncode64(clientId:clientSecret). Send it only to the token endpoint.

Send `grant_type`, `code` and `refresh_token` in the form-encoded request body, never in the URL query string. URLs end up in proxy and server logs, and the token endpoint will reject these parameters in the query string.

##### Sample request to get tokens
```bash
curl --location --request POST 'https://api-staging.deskera.xyz/v2/oauth/token' \
--header 'Authorization: Basic Y2xfcHViXzEyMzQ6Y2xfcHJpdl83NzIz' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=authorization_code' \
--data-urlencode 'scope=write' \
--data-urlencode 'code=9wSQbM'
```


##### Sample response for get tokens API
```json
{
	"access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYW1Vc2VySWQiOjEwMDAxLCJ3ZWJzaXRlIjoiRXhhbXBsZSBPcmciLCJpc09yZ1NldCI6dHJ1ZSwidXNlcl9uYW1lIjoiMTAwMDA6MTAwMDEiLCJpc3MiOiJEZXNrZXJhIiwiZ2l2ZW5fbmFtZSI6IkV4YW1wbGUiLCJ1c2VySWQiOjEwMDAxLCJjbGllbnRfaWQiOiJjbF9wdWJfMTIzNCIsImV4cCI6MTcwMDAwMDAwMH0.EXAMPLE_SIGNATURE_NOT_A_REAL_TOKEN",
	"token_type": "bearer",
	"refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYW1Vc2VySWQiOjEwMDAxLCJ3ZWJzaXRlIjoiRXhhbXBsZSBPcmciLCJpc09yZ1NldCI6dHJ1ZSwidXNlcl9uYW1lIjoiMTAwMDA6MTAwMDEiLCJpc3MiOiJEZXNrZXJhIiwiZ2l2ZW5fbmFtZSI6IkV4YW1wbGUiLCJ1c2VySWQiOjEwMDAxLCJjbGllbnRfaWQiOiJjbF9wdWJfMTIzNCIsImV4cCI6MTcwMDAwMDAwMH0.EXAMPLE_SIGNATURE_NOT_A_REAL_TOKEN",
	"expires_in": 0
}
```

The `access_token` is not a permanent token and might become invalid time to time. At any point of time the validity of the token can be checked by calling the below API.

##### Sample request to check if token is valid

```bash
curl --location --request GET 'https://api-staging.deskera.xyz/v1/iam/token/app/validate' \
--header 'x-access-token: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYW1Vc2VySWQiOjEwMDAxLCJ3ZWJzaXRlIjoiRXhhbXBsZSBPcmciLCJpc09yZ1NldCI6dHJ1ZSwidXNlcl9uYW1lIjoiMTAwMDA6MTAwMDEiLCJpc3MiOiJEZXNrZXJhIiwiZ2l2ZW5fbmFtZSI6IkV4YW1wbGUiLCJ1c2VySWQiOjEwMDAxLCJjbGllbnRfaWQiOiJjbF9wdWJfMTIzNCIsImV4cCI6MTcwMDAwMDAwMH0.EXAMPLE_SIGNATURE_NOT_A_REAL_TOKEN'
```

A `200` response for the above API would mean that the token is still valid.
In case the token is invalid, the deskera token can be refreshed by using the below API

##### Sample request to refresh token

```bash
curl --location --request POST 'https://api-staging.deskera.xyz/v2/oauth/token' \
--header 'Authorization: Basic Y2xfcHViXzEyMzQ6Y2xfcHJpdl83NzIz' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=refresh_token' \
--data-urlencode 'refresh_token=<your refresh_token>'
```

##### Sample respone for refresh token

```json
{
	"access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYW1Vc2VySWQiOjEwMDAxLCJ3ZWJzaXRlIjoiRXhhbXBsZSBPcmciLCJpc09yZ1NldCI6dHJ1ZSwidXNlcl9uYW1lIjoiMTAwMDA6MTAwMDEiLCJpc3MiOiJEZXNrZXJhIiwiZ2l2ZW5fbmFtZSI6IkV4YW1wbGUiLCJ1c2VySWQiOjEwMDAxLCJjbGllbnRfaWQiOiJjbF9wdWJfMTIzNCIsImV4cCI6MTcwMDAwMDAwMH0.EXAMPLE_SIGNATURE_NOT_A_REAL_TOKEN",
	"token_type": "bearer",
	"refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYW1Vc2VySWQiOjEwMDAxLCJ3ZWJzaXRlIjoiRXhhbXBsZSBPcmciLCJpc09yZ1NldCI6dHJ1ZSwidXNlcl9uYW1lIjoiMTAwMDA6MTAwMDEiLCJpc3MiOiJEZXNrZXJhIiwiZ2l2ZW5fbmFtZSI6IkV4YW1wbGUiLCJ1c2VySWQiOjEwMDAxLCJjbGllbnRfaWQiOiJjbF9wdWJfMTIzNCIsImV4cCI6MTcwMDAwMDAwMH0.EXAMPLE_SIGNATURE_NOT_A_REAL_TOKEN",
	"expires_in": 0
}
```


:::note
Your `access-token` contains many privileges, keep it secure!
:::

Your platform can now use these token to access various Deskera APIs.



