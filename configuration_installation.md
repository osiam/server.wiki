# Requirements

* Java 1.7 (tested with java version "1.7.0_25" OpenJDK Runtime Environment)
* PostgreSQL (tested with PostgreSQL 9.2.4)
* for performance reasons it recommend to have at least 2 GB RAM
* Tomcat (tested with 7.0.37)

# Configuration

To create the database scheme you have to execute src/main/ressources/sql/init.sql. 

This SQL-Script will create all necessary tables as well as a demo user called Marissa with password 'koala'.

It also creates the first client entry with redirect URI set to localhost.

The client configuration is done via the database and the client management component.

The following values can be submited:
* scope (osiam_client_scopes) -- the allowed scopes of the client
* redirect_uri -- the redirect uri of the client
* accesstoken_validity_in_seconds -- how long the access token is valid
* refreshtoken_validity_in_seconds -- how long the refresh token is valid
* implicit_approval -- if the user will be asked for approval or if the approval will be implicit

The client_id and the client_secret are generated values.

URI to create a client:


To create a new client you need to get an access_token, with an existing
client, and call:


http://localhost:8080/osiam-server/Client

with a valid client e.q.:

```
{"accessTokenValiditySeconds": "1337", "refreshTokenValiditySeconds": "1337",
"redirect_uri": "http://localhost:5000/stuff", "scope": ["POST", "PUT", "GET", "DELETE", "PATCH"]}
```
and an access_token in the header.

```sh
curl -H "Accept: application/json" -H "Content-type: application/json" -H "Authorization: Bearer {YOUR_ACCESS_TOKEN}" -X POST localhost:8080/osiam-server/Client -d '{YOUR_CLIENT_AS_JSON}'
```

URI for getting and deleting a client:

DELETE http://localhost:8080/osiam-server/Client/{client_id}

The database configuration is done via properties file named

 db-config.properties

which looks like

```
db.driver=org.postgresql.Driver
db.url=jdbc:postgresql://$your_url:$port/$your_database
db.username=$your_username
db.password=$your_password
```

it also contains a parameter for profiling:
```
osiam.profiling=true
```

this config file must lie within the classpath.

For tomcat you have to edit the

shared.loader

property under

$your_tomcat_dir/conf/catalina.properties

to point to a correct folder.

# Deployment

To deploy OSIAM Server you have to download:
```
 http://maven-repo.evolvis.org/[releases  | snapshots]/org/osiam/osiam-server/[version]/osiam-server-[version].war
```

to 

```
 $your_tomcat_dir/webapps/
```

and start tomcat.



