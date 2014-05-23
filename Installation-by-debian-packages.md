
TODO: update with repository location as soon, as we have published the debian packages.

For a simple installation we provide *.deb packages.

# Basic Architecture
We have devided OSIAM in the following packages:
* **osiam-common:** OSIAM common package. This package contains the tomcat instance
                    configuring for all osiam services.
* **osiam-auth-server:** OSIAM authorisation server. The server component for login 
                    and ticket granting.
* **osiam-resource-server:** OSIAM resource server. The server component for management
                    of the identity data over a SCIM2 API.
* **osiam-addon-self-administration:** OSIAM self administration web frontends. The
                    OSIAM frontends for registration and password self service.
* **osiam:** Metapackage depending on all OSIAM sub-packages. Does nothing except
                    installing all other osiam packages.

You can choose to install all package on the same machine, or distribute them over different machines, depending on your security architecture. In the most cases, the auth-server and the addon-self-administration will be on a public available server, while the resource-server is installed on a machine, not directly connected with the internet.

# Installation:

### With OSIAM apt repository

    TODO ...
    sudo apt-get install osiam

### With downloaded packages
    sudo dpkg -i osiam-*.deb
    sudo apt-get install -f

### Database configuration
While installation you can choose to get the database setup managed by the installation. In this case you just have to provide a database password. The installation then creates a postgresql database called `osiam`, on the same machine and imports the basic database schema.
If you prefer to do the database configuration by hand, simply choose this option and edit the /etc/*.properties files after installation. 

### Import basic data
If you want to have basic data for testing, execute the following sqls:

    sudo -u postgres psql osiam < /usr/share/osiam/sql/osiam-resource-server/example_data.sql
    sudo -u postgres psql osiam < /usr/share/osiam/sql/osiam-auth-server/example_data.sql 