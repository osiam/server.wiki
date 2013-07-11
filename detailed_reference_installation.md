# Installation and configuration

This document describes how to install and configure OSIAM.

If you are looking into rolling out a number of OSIAM installations our [Puppet project](https://github.com/osiam/osiam-puppet) is going to make things a lot easier.

For convenience reasons we will provide OSIAM in the near future also packaged as .deb or .rpm.

## Requirements

This document takes the following prerequisites as basis:
<table>
<tr><td>Category</td><td>Prerequisite</td><td>Comment</td></tr>
<tr><td>Operating System</td><td>Debian Wheezy</td><td>Minimal installation with system tools and SSH server only</td></tr>
<tr><td>Runtime Environment</td><td>Java 1.7, OpenJDK 1.7.0_03 JRE</td><td>apt-get install openjdk-7-jre</td></tr>
<tr><td>Application Server</td><td>Tomcat 7.0.28</td><td>apt-get install tomcat7</td></tr>
<tr><td>Database</td><td>PostgreSQL 9.1.9</td><td>apt-get install </td></tr>
</table>
All of the items are freshly installed. If you use a minimum Debian installation you may want to install additional packages thatare required for the described process:

	$ apt-get install unzip sudo curl

If you have an existing and older installation, you are using different version or a different OS, AppServer or DB this document may not match your situation. 

## The operating system

For this document we are working with the user "osiam". In principle you can work with your own non priviledged user to follow the steps in this document.

Verify the application server and database server are up and running after the installation of the requirements above. When looking at the process list:

	$ ps aux 

You should be able to find some processes running under the postgres user and at least one running unter the tomcat7 user:

	tomcat7  18461  0.2  1.5 373412 65468 ?        Sl   10:52   0:16 /usr/lib/jvm/java-7-openjdk-i386/bin/java [..]
	postgres 19926  0.0  0.1  47188  7480 ?        S    10:54   0:01 /usr/lib/postgresql/9.1/bin/postgres [..]
	postgres 19928  0.0  0.0  47188  1528 ?        Ss   10:54   0:01 postgres: writer process
	postgres 19929  0.0  0.0  47188  1284 ?        Ss   10:54   0:01 postgres: wal writer process
	postgres 19930  0.0  0.0  47620  2372 ?        Ss   10:54   0:00 postgres: autovacuum launcher process
	postgres 19931  0.0  0.0  17388  1344 ?        Ss   10:54   0:00 postgres: stats collector process

Download the OSIAM .war file 

	$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-server/<VERSION>/osiam-server-<VERSION>.war

and the OSIAM sources

	$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-server/<VERSION>/osiam-server-<VERSION>-sources.jar

and unpack the sources

	$ unzip osiam-server-<VERSION>-sources.jar

## Database setup

First add the user osiam and the database osiam to the PostgreSQL database.

Start the database commandline:

	$ sudo -u postgres psql

and run the following commands:

	postgres=# CREATE USER osiam WITH PASSWORD '<YOURPASSWORD>';
	postgres=# CREATE DATABASE osiam;
	postgres=# GRANT ALL PRIVILEGES ON DATABASE osiam TO osiam;
	postgres=# \q

to create the user and the database, granting the user full access to the database and finally quitting the database commandine.

Now initializing the database by calling 

	$ psql -f ./sql/init.sql

while being in the directory where you unpacked the sources.

## Configuring OSIAM

OSIAM needs to be instructed on how to connect to the database and some additional information. Create the file 

	/etc/osiam/server.properties

with content based on this example:

	db.driver=org.postgresql.Driver
	db.url=jdbc:postgresql://localhost:5432/osiam
	db.username=osiam
	db.password=<YOUR_PASSWORD>
	osiam.profiling=false

The init.sql executed earlier set some defaults in the database for the new OSIAM instance:

* Demo user with name 'marissa' and password 'koala'.
* Default client with an redirect URI set to ``http://localhost:5000/stuff``. 

## Deployment into the application server

To deploy OSIAM in the previously installed Tomcat the downloaded .war file needs to be moved into Tomcat's webapp directory:

	$ sudo mv osiam-server-<VERSION>.war /var/lib/tomcat7/webapps/osiam-server.war

Edit the file ``/etc/tomcat7/catalina.properties``. Add to the parameter ``shared.loader`` the complete path of the directory where the file ``server.properties`` was put earlier, e.g.

	shared.loader=/var/lib/tomcat7/shared/classes,/var/lib/tomcat7/shared/*.jar,/etc/osiam

Edit the file ``/etc/default/tomcat7`` and change the size of the heap space allocated for Tomcat by modifying the following line 

	JAVA_OPTS="-Djava.awt.headless=true -Xmx128m -XX:+UseConcMarkSweepGC"

to 

	JAVA_OPTS="-Djava.awt.headless=true -Xms512m -Xmx1024m -XX:+UseConcMarkSweepGC"

And now restart Tomcat:

	$ sudo /etc/init.d/tomcat7 restart

You should see the following output:

	[ ok ] Stopping Tomcat servlet engine: tomcat7. 
	[ ok ] Starting Tomcat servlet engine: tomcat7.

## Next Steps

### Testing OSIAM's availablility

Now you can check from the commandline if OSIAM started correctly using the following command:

	$ curl http://localhost:8080/osiam-server/ServiceProviderConfig

Everything is fine when you see a JSON string as response that looks like this:

	{"schemas":["urn:scim:schemas:core:1.0"],"patch":{"supported":true},"bulk":{"supported":false},"filter":{"supported":true,"maxResults":100},"changePassword":{"supported":false},"sort":{"supported":true},"etag":{"supported":false},"xmlDataFormat":{"supported":false},"authenticationSchemes":{"authenticationSchemes":[{"name":"Oauth2 Bearer","description":"OAuth2 Bearer access token is used for authorization.","specUrl":"http://tools.ietf.org/html/rfc6749","documentationUrl":"http://oauth.net/2/"}]}}r``

### SSL in Tomcat

SCIM and OAuth 2.0 are standards that require SSL to be enabled. An exhaustive explanation how to setup SSL for HTTP connections in Tomcat 7 can be found [here](http://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html). 

### Users and Clients

It is important to understand the concept of OSIAM that is basically the concept of the 'Authorization Code Grant' defined in [OAuth 2.0](http://tools.ietf.org/html/rfc6749). There are a lot of webpages out there explaining the topic in detail, the following sections are an OSIAM related summary.

OSIAM has two kinds of interfaces:
* The authx interface - also called technical interface: Used for authentication (authn) and authorization (authz)
* The resource interface - also called functional interface: Used for management of the data (identities) within OSIAM

OSIAM basically communicates with two parties:
* The client: Is an application that wants to work with the data stored in OSIAM 
* The user: Is the one who is using the client.

OSIAM needs to know both parties to provide its services. 
* The client has to be configured in OSIAM including a secret phrase, so OSIAM can verify that it is an authentic client is sending requests.
* The user needs to be stored in the OSIAM database as well, including an authentication parameter (e.g. a password) and the so called 'scopes'. The scopes define what actions an user can perform on the OSIAM resource interface.

In order for a client to access the resource interface of OSIAM the client needs to be authorized. This is done by the user. In the standard flow the user gets to see a login screen provided by OSIAM to authenticate himself (e.g. using a password). If successful the client can make use of OSIAM's resource interface based on the scopes defined on the user's record.

So in short words: OSIAM needs to know at least about a single user and one client to provide its services.