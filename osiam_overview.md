# Overview of OSIAM
This page contains some high level view on the OSIAM project.

## Functional overview
OSIAM stands for Open Source Identity & Access Management. It is a secure identity store that handles also processes like authentication and authorization. OSIAM is based on open standards 

### SCIMv2
SCIM (System for Cross-domain Identity Management, [Homepage](http://www.simplecloud.info) is a standard with it's second incarnation being in draft phase at the IETF.
SCIMv2 defines a REST based interface for managing users and groups with a focus on web based scenarios, though it is also a good choice for internal use cases to ensure interoperability and simplicity of the solution.

### OAuth 2.0
OAuth 2.0 utilized to secure the OSIAM API. There are different 

### Facebook Connect
Facebook Connect is based on OAuth 2.0 but it has some specialities. OSIAM can act as a Service Provider for the Facebook Connect login and logout process. That means you can easily run a Facebook Connect Service Consumer against OSIAM.
We have verified the compatiblity of our Facebook Connect endpoint using [LifeRays Facebook Connect Service Consumer](http://www.liferay.com/de/documentation/liferay-portal/6.1/user-guide/-/ai/facebook-connect-sso) implementation.

### OSIAM specific interfaces
While developing OSIAM we have the need to define interfaces that are not currently covered by an open standard. Like the Client interface we have developed for OSIAM before the discussion on a client interface was started in the SCIMv2 context. We try to keep the number of OSIAM specific interfaces low and will move to a standard based interface as soon as there is one in place. 

## Community overview
### Homepage
### Public CI
> internal sonar
### Issue Tracker 
Let us know if you want to put OSIAM into production using a different platform by creating a ticket in out [issue tracker](https://github.com/osiam/server/issues) or if you have issues with a certain platform.
### Repositories

## Technical overview
### Java
OSIAM is based on Java technology utilizing parts of the Spring framework. It is in general independed of the platform it runs on as long as the proper Java environment is in place. 
OSIAM is developed using Open JDK 7.

### Operating System
OSIAM has been up and running under various operating system (Fedora, CentOS, Windows) utilizing their available Java7 stack. For production you should only use certified platforms:
* Debian Wheezy

### Databases
OSIAM uses database abstraction technologies (Hibernate) that enables us to support a wide variety of databases. For production you should only use certified platforms:
* PostgreSQL 8.2

## Repository overview