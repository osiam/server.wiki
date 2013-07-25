OSIAM provides an api, compatible to the facebook connect api. With this feature, it is possible to use the facebook connect plugins in several web applications and link them against OSIAM insted of facebook.

The facebook connect mode was tested with Liferay 6.1 and its Facebook authentication plugin.
However, this does not mean that the federation does not work with other facebook connector as well, but we didn't test it. 

If you have any experience with other facebook connector and OSIAM please feel free to inform us.
# Requirements

You need a running instance of OSIAM and a running Liferay 6.1 System.

Your client needs also the scope "email" in OSIAM.

# Liferay Configuration

To let liferay think that OSIAM is facebook you need to go to:

 control panel -> Portal Settings -> Authentication -> facebook

Application ID is your OSIAM client_id,

Application Secret is your OSIAM client secret,

Graph Url is http://<your:host:to:osiam>/osiam-server/

OAuth Authentication URL is http://<your:host:to:osiam>/osiam-server/oauth/authorize?response_type=code

OAuth Token URL is http://<your:host:to:osiam>/osiam-server/fb/oauth/access_token?grant_type=authorization_code

Redirect URL is your redirect url (e.q. http://localhost:8181/c/login/facebook_connect_oauth)

# Login
To login in OSIAM you need to press "facebook" in the login page, you will then be redirected to 

http://localhost:8080/osiam-server/oauth/authorize?response_type=code

to enter your username and password. if you have entered your credentials you than be redirected to the liferay server (e.q. http://localhost:8181/c/login/facebook_connect_oauth) liferay will than get your information by calling:

http://localhost:8080/osiam-server/me

and create a liferay account with those information.