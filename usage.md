
# Usage

The usage of OSIAM is oriented towards scim and uses OAuth2 for authorization see [https://github.com/osiam/server/wiki/osiam_overview#interface--endpoint-overview-and-status] for an endpoint overview.

## How to get an Access-Token

All examples are based on curl, so that you can try it out even without a working client, however you can rebuild those steps with your client.


To get an authoriation code you need to go via your browser to:

<http://localhost:8080/osiam-server/oauth/authorize?client_id=example-client&response_type=code&redirect_uri=$YOUR_REDIRCT_URI>

The redirect_uri is optional.

When you got logged in you can authorize a client, after the authorization the server will try to redirect you to $YOUR_REDIRECT_URI, if the redirect_uri is not send osiam will use the one from the database, with a code as parameter --or an error response. If you don't have an endpoint there just copy the code of the url.

The next step would be to exchange the code with an access_token therefor you need to send the client credentials, the grant_type=authorization_code and the code to http://localhost:8080/osiam-server/oauth/token.

To get an access_token call:

```sh
curl --user example-client:secret -X POST -d "code=$CODE&grant_type=authorization_code&redirect_uri=$YOUR_REDIRCT_URI" \
 http://localhost:8080/osiam-server/oauth/token
```

The client authentication should be done via [Basic Access Authentication](http://tools.ietf.org/html/rfc2617).


## Resource Server

All scim calls are secured by oauth2, so you'll have to send an access_token in order to get access, e.g.:

```sh
curl -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" http://localhost:8080/osiam-server/User/{id}
```

### Service provider configuration

The following URI provides the actual supported service provider configuration

URI:
http://localhost:8080/osiam-server/ServiceProviderConfig

### Search
Searches are possible for users and groups.

User URI:

http://localhost:8080/osiam-server/User

Group URI:

http://localhost:8080/osiam-server/Group

#### Filtering including logical operators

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
http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20co%20"someValue"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20sw%20"someValue"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=displayName%20pr

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20gt%20"2013-05-23T13:12:45.672#;4302:00"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20ge%20<an existing time>

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20lt%20"2013-05-23T13:12:45.672#;4302:00"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=meta.created%20le%20<an existing time>
```

Additionally "AND" and "OR" as logical operators are supported, including grouping with parentheses.

```http
http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"%20and%20meta.created%20lt%20"2013-05-23T13:12:45.672#;4302:00"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=userName%20eq%20"TheUserName"%20or%20userName%20eq%20"TheUserName1"

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&filter=(userName%20eq%20"TheUserName"%20or%20userName%20eq%20"TheUserName1")%20and%20meta.created%20gt%20"2013-05-23T13:12:45.672#;4302:00"
```

#### Limiting the output to predefined attributes

It is possible to search and limit the output to a the given list of attributes. To define more than one separate them with comma.

The parameter is:

attributes = defining the attributes to be included in the response

```http
http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&attributes=userName,displayName,meta.created
```

#### Sorting

It is also possible to sort the results ascending and descending by the given attribute.

The parameters are:

sortOrder = ascending and descending. Default is ascending

sortBy = the attribute so sort by. For example "userName". The default is "id"

```http
http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&sortBy=meta.created&sortOrder=ascending

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&sortBy=meta.created&sortOrder=descending
```

#### Paging

The paging is done via two parameters which will limit the output shown per page and the starting point.

The parameters are:

count = will limit the items per page to the given value. Default is 100

startIndex = will define the start index of the search. Default is 0

To paginate through the results increase the startIndex to the next desired position.

```http
http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&count=5&startIndex=0

http://localhost:8080/osiam-server/User?access_token=YOUR_ACCESSTOKEN&count=5&startIndex=5
```

### User

#### Get a single User

If you want to get a single user, you need to extend User with the external ID of the user:

```http
 http://localhost:8080/osiam-server/User/{id}
```

#### Create a new User

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X POST localhost:8080/osiam-server/User -d '{"schemas":["urn:scim:schemas:core:1.0"],"externalId":"marissa","userName":"Arthur Dent","password":""}'
```

#### Replace an old User
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X PUT localhost:8080/osiam-server/User/{id} -d '{"schemas":["urn:scim:schemas:core:1.0"], "externalId":"marissa","userName":"Arthur Dent","password":""}'
```

#### Update an User
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X PATCH localhost:8080/osiam-server/User/{id} -d '{"schemas":["urn:scim:schemas:core:1.0"], "externalId":"marissa","userName":"Arthur Dent","password":""}'
```

#### Delete an User
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X DELETE localhost:8080/osiam-server/User/{id}
```

### Group

#### Get a single Group

If you want to get a single group, you need to extend Group with the external ID of the group:

```http
 http://localhost:8080/osiam-server/Group/{id}
```

#### Create a new Group

```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X POST localhost:8080/osiam-server/Group -d '{"schemas":["urn:scim:schemas:core:1.0"],"displayName":"marissasGroup"}'
```

#### Replace an old Group
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X PUT localhost:8080/osiam-server/Group/{id} -d '{"schemas":["urn:scim:schemas:core:1.0"], "displayName":"Group1"}'
```

#### Update an Group
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X PATCH localhost:8080/osiam-server/Group/{id} -d '{"schemas":["urn:scim:schemas:core:1.0"], "displayName":"marissasGroup"}'
```

#### Delete an Group
```sh
curl -i -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X DELETE localhost:8080/osiam-server/Group/{id}
