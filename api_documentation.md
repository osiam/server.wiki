# OAuth2
## Grants

An authorization grant is a credential representing the resource owner's authorization
(to access its protected resources) used by the client to obtain an access token.

[OAuth2 Spec](http://tools.ietf.org/html/rfc6749#section-1.3)

Osiam supports three grant types:
* authorization code
* resource owner password credentials
* client credentials

### Authorization code grant
With this grant the user needs to authenticate himself, the user has to authorize the client to access the protected resources
and last but not least the registerd client needs to authenticate himself.

Osiam implements some additional features for the client authorization.
The authorization server will never ask and do the authorization implicit or it ask's only once for a predefined period.
This behavior depends on the client configuration. How to configure the client that way will be described in the [client management section](#Client management)

First step is to get an auth code. This happens with the so called [Authorization Request](http://tools.ietf.org/html/rfc6749#section-4.1.1).
An example request is shown below.

```
http://HOST:8080/osiam-server/oauth/authorize?client_id=THE_CLIENT_ID&response_type=code&redirect_uri=CLIENT_PROVIDED_URI&scope=ACCESSTOKEN_SCOPES
```

At this point the user is asked to provide his credentials. After a successfull authentication he will be asked to authorize the client.
After that was done the server will send the [Authorization Response](http://tools.ietf.org/html/rfc6749#section-4.1.2) including the code.
If something goes wrong the [Error Response](http://tools.ietf.org/html/rfc6749#section-4.1.2.1) is send.

Know the client is able to issue the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.1.3)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```
curl -H "Authorization: Basic {BASE64_CLIENT_CREDENTIALS}" -X POST -d "code=$CODE&grant_type=authorization_code&redirect_uri=CLIENT_PROVIDED_URI" 	http://HOST:8080/osiam-server/oauth/token
```

The [Access Token Response](http://tools.ietf.org/html/rfc6749#section-4.1.4) includes the access token.

### Resource owner password credentials grant
This grant provides a possibility to get an access token without user interaction. But needs client and user credentials.
That means no Authorization Request is needed, only the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.3.2)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```
curl -H "Authorization: Basic {BASE64_CLIENT_CREDENTIALS}" -X POST -d "grant_type=password&username=USER_NAME&password=PASSWORD&scope=ACCESSTOKEN_SCOPES" http://HOST:8080/osiam-server/oauth/token
```

### Client credentials grant
This grant provides a possibility to get an access token without user interaction and needs only client credentials.
That means no Authorization Request is needed, only the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.4.2)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```
curl -H "Authorization: Basic {BASE64_CLIENT_CREDENTIALS}" -X POST -d "grant_type=client_credentials&scope=ACCESSTOKEN_SCOPES"
http://HOST:8080/osiam-server/oauth/token
```

## Scopes

Scopes are used to define access_rights, see [OAuth2 Spec](http://tools.ietf.org/html/draft-ietf-oauth-v2-31#section-1.4) for further details.

### Supported scopes

We use the http methods and email as scopes, this means:

* GET - allows you all get calls it stands for reading,
* POST - allows you all post calls it stands mostly for creating
* PUT - allows you all put calls it stands for replacing
* PATCH - allows you all patch calls which means updating
* DELETE - allows you all delete calls which means deleting
* email - allows you to get information from whom the access_token was granted


# Client management
TBD