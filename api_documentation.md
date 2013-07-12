# OAuth2
## Grants

An authorization grant is a credential representing the resource owner's authorization
(to access its protected resources) used by the client to obtain an access token.

[OAuth2 Grants](http://tools.ietf.org/html/rfc6749#section-1.3)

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

```http
http://HOST:8080/osiam-server/oauth/authorize?client_id=THE_CLIENT_ID&response_type=code&redirect_uri=CLIENT_PROVIDED_URI&scope=ACCESSTOKEN_SCOPES
```

At this point the user is asked to provide his credentials. After a successfull authentication he will be asked to authorize the client.
After that was done the server will send the [Authorization Response](http://tools.ietf.org/html/rfc6749#section-4.1.2) including the code.
If something goes wrong the [Error Response](http://tools.ietf.org/html/rfc6749#section-4.1.2.1) is send.

Know the client is able to issue the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.1.3)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```sh
curl -H "Authorization: Basic {BASE64_CLIENT_CREDENTIALS}" -X POST -d "code=$CODE&grant_type=authorization_code&redirect_uri=CLIENT_PROVIDED_URI" 	http://HOST:8080/osiam-server/oauth/token
```

The [Access Token Response](http://tools.ietf.org/html/rfc6749#section-4.1.4) includes the access token.

### Resource owner password credentials grant
This grant provides a possibility to get an access token without user interaction. But needs client and user credentials.
That means no Authorization Request is needed, only the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.3.2)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```sh
curl -H "Authorization: Basic {BASE64_CLIENT_CREDENTIALS}" -X POST -d "grant_type=password&username=USER_NAME&password=PASSWORD&scope=ACCESSTOKEN_SCOPES" http://HOST:8080/osiam-server/oauth/token
```

### Client credentials grant
This grant provides a possibility to get an access token without user interaction and needs only client credentials.
That means no Authorization Request is needed, only the [Access Token Request](http://tools.ietf.org/html/rfc6749#section-4.4.2)
[HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) is used to issue the client credentials.

```sh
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

# SCIM

All scim calls are secured by oauth2, so you'll have to send an access_token in order to get access, e.g.:

```sh
curl -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" http://HOST:8080/osiam-server/User/$ID
```

## Specific implementation

* the default maxResults of a filter is 100
* xmlDataFormat is not supported

## Known Limitations

* etag is not yet supported


## Not yet implemented

* it is not possible yet to use bulk 
* the root search got disabled

## Service provider configuration

The following URI provides the actual supported service provider configuration

```http
http://HOST:8080/osiam-server/ServiceProviderConfigs
```

## Search
Searches are possible for users and groups.

## User URI:
This is the URI where the search across users is done.
```
http://HOST:8080/osiam-server/User
```

## Group URI:
This is the URI where the search across groups is done.
```
http://HOST:8080/osiam-server/Group
```

### Filtering including logical operators

The following filter options are supported at the moment:

eq = equals

co = contains

sw = starts with

pr = present

gt = greater than

ge = greater equals

lt = less than

le = less equals

```http
http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20co%20"someValue"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20sw%20"someValue"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=displayName%20pr

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20gt%20"2013-05-23T13:12:45.672#;4302:00"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20ge%20<an existing time>

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20lt%20"2013-05-23T13:12:45.672#;4302:00"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20le%20<an existing time>
```

Additionally "AND" and "OR" as logical operators are supported, including grouping with parentheses.

```http
http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"%20and%20meta.created%20lt%20"2013-05-23T13:12:45.672#;4302:00"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"%20or%20userName%20eq%20"TheUserName1"

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=(userName%20eq%20"TheUserName"%20or%20userName%20eq%20"TheUserName1")%20and%20meta.created%20gt%20"2013-05-23T13:12:45.672#;4302:00"
```

### Limiting the output to predefined attributes

It is possible to search and limit the output to a the given list of attributes. To define more than one separate them with comma.

The parameter is:

attributes = defining the attributes to be included in the response

```http
http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&attributes=userName,displayName,meta.created
```

### Sorting

It is also possible to sort the results ascending and descending by the given attribute.

The parameters are:

sortOrder = ascending and descending. Default is ascending

sortBy = the attribute so sort by. For example "userName". The default is "id"

```http
http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&sortBy=meta.created&sortOrder=ascending

http://HOST:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&sortBy=meta.created&sortOrder=descending
```

### Paging

The paging is done via two parameters which will limit the output shown per page and the starting point.

The parameters are:

count = will limit the items per page to the given value. Default is 100

startIndex = will define the start index of the search. Default is 0

To paginate through the results increase the startIndex to the next desired position.

```http
http://HOST:8080/osiam-server/User?access_token=$YOUR_ACCESSTOKEN&count=5&startIndex=0

http://HOST:8080/osiam-server/User?access_token=$YOUR_ACCESSTOKEN&count=5&startIndex=5
```

## User management

This section will descripe the handling of user in the osiam context.

### Get a single User

To get a single user you need to send a GET request to the url 

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be a osiam user in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X GET localhost:8080/osiam-server/User/$ID
```
See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.2.1) for further details.

### Create a new User

To create a new user you need to send the user input as json via post to the url

```http
http://localhost:8080/osiam-server/User
```

the response will be the created user in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X POST localhost:8080/osiam-server/User -d '{"schemas":["urn:scim:schemas:core:1.0"],"externalId":"marissa","userName":"Arthur Dent","password":""}'
```

See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.1) for further details.

### Replace an old User
To replace an existing user you need to send the user input as json via put to the url

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be the replaced user in json format.

e.g.:
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X PUT localhost:8080/osiam-server/User/$ID -d '{"schemas":["urn:scim:schemas:core:1.0"], "externalId":"marissa","userName":"Arthur Dent","password":""}'
```

See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.3.1) for further details.

### Update an User
To update an existing user you need to send the fields you which to update oder delete as json via patch to the url

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be the updated user in json format.

e.g.:
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X PATCH localhost:8080/osiam-server/User/$ID -d '{"schemas":["urn:scim:schemas:core:1.0"], "externalId":"marissa","userName":"Arthur Dent","password":""}'
```
See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.3.2) for further details.

### Delete an User
To delete an existing user you need to call the url via delete

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be the http status.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X DELETE localhost:8080/osiam-server/User/$ID
```

## Group management

This section will descripe the handling of user in the osiam context.

### Get a single Group

To get a single group you need to send a GET request to the url 

```http
http://localhost:8080/osiam-server/Group/$ID
```

the response will be a osiam group in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X GET localhost:8080/osiam-server/Group/$ID
```

See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.2.1) for further details.

### Create a new Group
To create a new group you need to send the group input as json via post to the url

```http
http://localhost:8080/osiam-server/User
```

the response will be the created group in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X POST localhost:8080/osiam-server/Group -d '{"schemas":["urn:scim:schemas:core:1.0"],"displayName":"marissasGroup"}'
```

See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.1) for further details.

### Replace an old Group
To replace a group you need to send the group input as json via put to the url

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be the replaced group in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X PUT localhost:8080/osiam-server/Group/$ID -d '{"schemas":["urn:scim:schemas:core:1.0"], "displayName":"Group1"}'
```
See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.3.1) for further details.

### Update an Group
To updatea group you need to send the fields you which to update oder delete as json via patch to the url

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be the updated group in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X PATCH localhost:8080/osiam-server/Group/$ID -d '{"schemas":["urn:scim:schemas:core:1.0"], "displayName":"marissasGroup"}'
```
See [scim 2 rest spec](http://tools.ietf.org/html/draft-ietf-scim-api-01#section-3.3.2) for further details.

### Delete an Group
To delete a group you need to call the url via delete

```http
http://localhost:8080/osiam-server/User/$ID
```

the response will be status.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X DELETE localhost:8080/osiam-server/Group/$ID
```

# OSIAM

## Client Management
The client management is a osiam defined endpoint to manage the clients needed for the oauth flow.

URI:
```http
http://localhost:8080/osiam-server/Client
```

The client role in oauth is described as follows:

An application making protected resource requests on behalf of the resource owner and with its authorization.  The term "client" does
not imply any particular implementation characteristics (e.g., whether the application executes on a server, a desktop, or other
devices).

[OAuth2 Roles](http://tools.ietf.org/html/rfc6749#section-1.1)

### Client configuration
A client in Osiam consists of the following configurable values:

* accessTokenValiditySeconds = is the validity in seconds of an access token
* refreshTokenValiditySeconds = is tha validity in seconds of an refresh token
* redirectUri = is the uri for user agnet redirection as described in [OAuth2 RFC](http://tools.ietf.org/html/rfc6749#section-3.1.2)
* clientSecret = the clients secret is part of the client credentials and will be generated
* scope = the access token scopes which are allowed for the client
* grants = the allowed grants for the client. Default is authorization_grant and refresh_token
* implicit = the value indicates whether the client authorization to access protected resources is done with or without asking the user
* validityInSeconds = is the validity in seconds for the client authorization to access protected resources if implicit is not wanted
* expiry = the day of expiry of the client authorization to access protected resources. Is generated in dependence on validityInSeconds

### Get a single client
To get a single client you need to send a GET request to the url 

```http
http://localhost:8080/osiam-server/Client/$ID
```
the response will be a osiam client in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X GET localhost:8080/osiam-server/Client/$ID
```

### Create a client
To create a new client you need to send the client input as json via post to the url

```http
http://localhost:8080/osiam-server/Client
```

the response will be the created client in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X POST localhost:8080/osiam-server/Client -d '{"id": "client_id", "accessTokenValiditySeconds": "1337", "refreshTokenValiditySeconds": "1337", "redirectUri": "http://HOST:5000/stuff", "scope": ["POST", "PUT", "GET", "DELETE", "PATCH"], "validityInSeconds": "1337", "implicit": "false", "grants": ["authorization_code", "client_credentials", "password", "refresh-token"]}'
```

### Replace an client
To replace a client you need to send the client input as json via put to the url

```http
http://localhost:8080/osiam-server/Client/$ID
```

the response will be the replaced client in json format.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X PUT localhost:8080/osiam-server/Client/$ID 
-d '{"id": "client_id", "accessTokenValiditySeconds": "1337", "refreshTokenValiditySeconds": "1337", "redirectUri": "http://HOST:5000/stuff", "scope": ["POST", "PUT", "GET", "DELETE", "PATCH"], "validityInSeconds": "1337", "implicit": "false", "grants": ["authorization_code", "client_credentials", "password", "refresh-token"]}'
```

### Delete an client
To delete a client you need to call the url via delete

```http
http://localhost:8080/osiam-server/Client/$ID
```

the response will be status.

e.g.:

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" -X DELETE localhost:8080/osiam-server/Client/$ID
```

#Other

## Facebooks me

To get information about who granted the access_token you can call:

```http
http://localhost:8080/osiam-server/me
```

e.g.:
```sh
curl -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer $YOUR_ACCESS_TOKEN" localhost:8080/osiam-server/me
```

In order to be functional the name and a primary email address of the user must exists.

The response is like the result of facebooks /me:

```json

{
    "id":"cef9452e-00a9-4cec-a086-d171374ffbef",
    "name":"Mar Issa",
    "first_name":"Issa",
    "last_name":"Mar",
    "link":"not supported.",
    "userName":"marissa",
    "gender":"female",
    "email":"mari@ssa.ma",
    "timezone":2,
    "locale":null,
    "verified":true,
    "updated_time":"2011-10-10T00:00:00.000+02:00"
}

```
