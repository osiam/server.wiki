**If you use the OSIAM Server Version 0.17.1 or before please jump to the** [old configuration](https://github.com/osiam/server/wiki/OSIAM-Registration-Module-until-version-0.17.1)

**This configuration works only with the server version 0.18. 
With version 0.19 of the server, the registration module has been extracted as** [addon-self-administration](https://github.com/osiam/addon-self-administration/wiki)

**otherwise** follow the next chapters:

This module contains the OSIAM self administration functionality.

The functionality consists of three parts which will be:
 * user registration
 * change password
 * change email

# Deployment and configuration

## Preconditions
This module needs a pre-installed mail server on the current System. The configuration is up to the operator, apart from the important parts for this module. These are the SMTP-port and the hostname. More information on the configuration in the following chapters.

## The operating system
We recommend to choose the latest OSIAM release version.
 * Release Repository: http://maven-repo.evolvis.org/releases/org/osiam/
 * GitHub Release Tags: https://github.com/osiam/server/releases

Download the OSIAM .war file for the registration-module

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>.war`

and the OSIAM sources

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>-sources.jar`

and unpack the sources

`$ unzip osiam-registration-module-<VERSION>-sources.jar`

## Database setup

For the registration you need to add some extension fields into the database otherwise it will not work.

The extension is configured with it's own namespace and will not conflict user defined extensions.

Start the database commandline:

`$ sudo -u postgres psql`

Now insert it as user osiam by calling

`$ psql -f ./sql/registration_extension.sql -U osiam`

while being in the directory where you unpacked the sources.


## Configuring OSIAM

For the registration module OSIAM needs some configuration values. Create the file

`/etc/osiam/osiam-registration.properties`

with content based on this [example](https://github.com/osiam/server/blob/master/registration-module/example/osiam-registration.properties)

### Configuration values

#### Explanation

**osiam.mail.from**

The sender address from where the emails will be send to the user.

**osiam.mail.*.linkprefix**
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the link will point to.
This must be on client side and should not point directly to the osiam registration module due to security issues.
The URL must end with either a '?' or a '&' character. This depends on whether you already have some parameters or not.
If you don't have any url parameters add the '?' character otherwise the '&' character.

Here some examples:
 * http://localhost:1234/client/action?
 * http://localhost:1234/client/action?someParameter=value&

**osiam.html.*.url**
(*register, *changeemail, *lostpassword)

The controller action URL on the client side where the call arrives, submitted by the HTML from.
This must be a URL on client side and should not point directly to the osiam registration module due to security issues.

**osiam.scim.extension.urn**

The urn which should used e.g. urn:scim:schemas:osiam:1.0:Registration

**osiam.scim.extension.field.***

The name of the extension field for the specific field.
* *activationtoken
* *onetimepassword
* *emailconfirmtoken
* *tempemail: This extension field used for temporally save the new email until this email is confirmed

**osiam.mail.server.***
* *.smtp.port=25
* *.host.name=http://www.example.org
* *.username
* *.password
* *.smtp.starttls.enable=true
* *.smtp.auth=true
* *.transport.protocol=smtp

#### Migration

According to the update and refactoring of the registration module the properties file to configure this module, a few values changed:

<table>
 <tr>
     <th> Old Value </th>
     <th> New Value </th>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.from (the only from email value) </td>
 </tr>
 <tr>
     <td> osiam.web.registermail.from </td>
     <td> osiam.mail.from </td>
 </tr>
 <tr>
     <td> osiam.web.registermail.subject </td>
     <td> - (subject set with template) </td>
 </tr>
 <tr>
     <td> osiam.web.registermail.linkprefix </td>
     <td> osiam.mail.register.linkprefix </td>
 </tr>
 <tr>
     <td> osiam.web.registermail.content.path </td>
     <td> - (mailcontent and file set with template mechanism) </td>
 </tr>
 <tr>
     <td> osiam.html.register.url </td>
     <td> osiam.web.register.url </td>
 </tr>
 <tr>
     <td> osiam.web.passwordlostmail.from </td>
     <td> osiam.mail.from </td>
 </tr>
 <tr>
     <td> osiam.web.passwordlostmail.subject </td>
     <td> - (subject set with template) </td>
 </tr>
 <tr>
     <td> osiam.web.passwordlostmail.linkprefix </td>
     <td> osiam.mail.passwordlost.linkprefix </td>
 </tr>
 <tr>
     <td> osiam.web.passwordlostmail.content.path </td>
     <td> - (mailcontent and file set with template mechanism) </td>
 </tr>
 <tr>
     <td> osiam.web.password.url </td>
     <td> osiam.html.passwordlost.url </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange.from </td>
     <td> osiam.mail.from </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange.subject </td>
     <td> - (subject set with template) </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange.linkprefix </td>
     <td> osiam.mail.emailchange.linkprefix </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange.content.path </td>
     <td> - (mailcontent and file set with template mechanism) </td>
 </tr>
 <tr>
     <td> osiam.web.email.url </td>
     <td> osiam.html.emailchange.url </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange-info.subject </td>
     <td> - (subject set with template) </td>
 </tr>
 <tr>
     <td> osiam.web.emailchange-info.content.path </td>
     <td> - (mailcontent and file set with template mechanism) </td>
 </tr>
 <tr>
     <td> osiam.internal.scim.extension.urn </td>
     <td> osiam.scim.extension.urn </td>
 </tr>
 <tr>
     <td> osiam.activation.token.field </td>
     <td> osiam.scim.extension.field.activationtoken </td>
 </tr>
 <tr>
     <td> osiam.one.time.password.field </td>
     <td> osiam.scim.extension.field.onetimepassword </td>
 </tr>
 <tr>
     <td> osiam.confirm.email.token.field </td>
     <td> osiam.scim.extension.field.emailconfirmtoken </td>
 </tr>
 <tr>
     <td> osiam.temp.email.field </td>
     <td> osiam.scim.extension.field.tempemail </td>
 </tr>
 <tr>
     <td> osiam.mailServer.smtp.port </td>
     <td> osiam.mail.server.smtp.port </td>
 </tr>
 <tr>
     <td> osiam.mailServer.host.name </td>
     <td> osiam.mail.server.host.name </td>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.server.username </td>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.server.password </td>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.server.smtp.starttls.enable </td>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.server.smtp.auth </td>
 </tr>
 <tr>
     <td> => </td>
     <td> osiam.mail.server.transport.protocol </td>
 </tr>
</table>

The last 3 values were not changed:
* osiam.html.dependencies.bootstrap=http://getbootstrap.com/dist/css/bootstrap.css
* osiam.html.dependencies.angular=http://code.angularjs.org/1.2.0-rc.3/angular.min.js
* osiam.html.dependencies.jquery=http://ajax.googleapis.com/ajax/libs/jquery/2.0.3/jquery.min.js


## Deployment into the application server
To deploy the registration module into Tomcat server the downloaded .war files need to be renamed and moved into Tomcat's webapp directory:

`$ sudo mv osiam-auth-server-<VERSION>.war /var/lib/tomcat7/webapps/osiam-auth-server.war`

For further information on Tomcat's configuration and how to add the /etc/osiam folder to the classpath, [read this section:](https://github.com/osiam/server/wiki/detailed_reference_installation#deployment-into-the-application-server)

## Email templating
As a new feature we decided to integrate the [thymeleaf](http://www.thymeleaf.org) template engine for
creating email templates. Thymeleaf has a great integration with the actual version 4.0 of the Spring Framework which we use.

### Template resolving

For the three mechanisms mentioned below, we created default templates in english and german as HTML files. The default template language is english. You can have a look to the templates in the [resources folder](https://github.com/osiam/server/tree/5eab9fc54e2327b58f4a15673a79d66419bea511/registration-module/src/main/resources/registration-module/template/mail).

The template file retrieving will be explained by the example of the registration email. First we check the classpath for template files resolved by the following order:
 * **registration-*.html**: Your registration email template with a specified language. You have to set the language code in the locale of the SCIM User Object and choose a standard language code (e.g. 'en') which is listed here: [Supported Locales](http://www.oracle.com/technetwork/java/javase/javase7locales-334809.html) e.g. registration-en.html
 * **registration.html**: Your registration email template which will be taken, if the locale of the user is not set or the file with the language code not found. Could be your default language template, so you have to care only about one language file.
 * **registration-default-de.html**: The default template provided by OSIAM in german, which shouldn't override by your own file, because we don't know which template file will be used, when the classpath will be merged. Please use the file names above!
 * **registration-default.html**: The default template provided by OSIAM in english, this file should also not override due to classpath merge issues.

If you like to change also the other three email templates, you have to create files with the same concept mentioned above, but with the specific file name:

 * **changeemail.html** and **changeemail-*.html**
 * **changeemailinfo.html** and **changeemailinfo-*.html**
 * **lostpassword.html** and **lostpassword-*.html**

You have to copy all your template files with the folder: ```registration-module/template/mail``` which you have to add to /etc/osiam or your the osiam-registration.properties file. You have to configure your container like mentioned above, we recommend to take the /etc/osiam folder.

### Template engine
Thymeleaf provides a wide range of functionality, which is explained in the [documentation](http://www.thymeleaf.org/doc/html/Using-Thymeleaf.html). So we just explain a few things, so you can handle your own templates.

Thymeleaf is a engine that render your java objects which referenced in your templates into readable text and also provide a wide range of logical functionality. You write standard HTML, but with some extensions of the thymeleaf engine. With thymeleaf you add th:* attributes to HTML elements and have access to the java object attributes by the ${object.attribute}-expression. This will just be rendered, if this expression is in an th:*-tag ([short introduction](http://www.thymeleaf.org/standarddialect5minutes.html) to the tags).
To show you an example, we will have a look at the [userinfos template file](https://github.com/osiam/server/blob/5eab9fc54e2327b58f4a15673a79d66419bea511/registration-module/src/main/resources/registration-module/template/mail/userinfos-en.html) There we have access to the attributes of an object or in this example to the SCIM user object:

`<span id="greeting" th:remove="tag" th:text="${user.name} ? (${user.name.formatted}?: 'Sir or Madam') : 'Sir or Madam'"></span>`

You have access to all attributes of the user which have a getter and also with an infinity depth of object graph (e.g. user.name.formatted). In the above example, the complex name object attribute of the SCIM user will be null checked and also the formatted attribute of the name with [elvis operator](http://www.thymeleaf.org/doc/html/Using-Thymeleaf.html#default-expressions-elvis-operator)

Actually we provide access in the template to the SCIM user, so all attributes of the user could be used to extract in your own template. You also could access the specific [link](https://github.com/osiam/server/wiki/OSIAM-Registration-Module#wiki-explanation) for the email e.g. osiam.mail.register.linkprefix which you can set in the osiam-registration.properties. Just add this thymeleaf magic in your template file:

`<a th:href="@{${registerlink}}" th:text="@{${registerlink}}"></a>`

For the other mechanisms and their emails, you have access to the following links:
* [activatelink](https://github.com/osiam/server/blob/develop/registration-module/src/main/resources/registration-module/template/mail/changeemail-default.html): Change email
* [lostpasswordlink](https://github.com/osiam/server/blob/master/registration-module/src/main/resources/registration-module/template/mail/lostpassword-default.html): Password lost

# Integration
For the integration in your app you need to define a client side mechanism for calling the registration module's HTTP API and to receive the user requests. The user agent will not directly speak with the registration module.

You need also to enhance the request with the authorization header and a valid access token before sending to the registration modules HTTP endpoint.

The base URI for the module is: **http://HOST:PORT/osiam-registration-module**

# The three self administration mechanisms

# User registration
The registration will be done via a double opt in mechanism.

In the first step the user will register at osiam via the client application.
Then an email will be send to the address provided in the first step. The content of that email will
include a registration link with an activation token.
The second step for the user will be to confirm his email address by going to that url.
The client application will then send the activation request to osiam and the user will be activated if the
activation token validation will be correct and the user is able to login.

There are three HTTP endpoints:

<table>
    <tr>
        <th> URI </th>
        <th> HTTP-Method </th>
        <th> Access </th>
        <th> Email Template File Names </th>
        <th> Description </th>
    </tr>
    <tr>
        <td> /register </td>
        <td> GET </td>
        <td> no access token needed </td>
        <td> - </td>
        <td> Will provide a HTML form with the required fields for registration including validation.
         The request will be submitted to the URL configured in the 'osiam.html.register.url' parameter. </td>
    </tr>
    <tr>
        <td> /register/create </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization </td>
        <td> registration-*.html, registration.html, registration-default-*.html, registration-default.html </td>
        <td> Will create the user with activation token and will send you the HTTP status code as response.
         The user will be disabled until email confirmation and he is not able to login yet.
         Also a email will be send to the user with the link pointing to the 'osiam.mail.register.linkprefix' config parameter</td>
    </tr>
    <tr>
        <td> /register/activate </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization.
         Parameters: 'userId' and 'activationToken' from the email's confirmation link. </td>
        <td> - </td>
        <td> The activation token will be validated and the user will be enabled for login if the validation was successful.
         You get the HTTP status code as response. </td>
    </tr>
</table>

# Change password mechanism
The change password mechanism has also multiple steps.

First of all the user has to indicate on client side that he lost his password. Then the client will send a request to the registration module. Osiam will now generate a one time password and will send the user an email with a link in the content, including the one time password. This url will also be hosted on client side and will point to the 'osiam.mail.passwordlost.linkprefix' config property.
The user need to go to the url from the email's content and has to enter his new password.
Then the request must be submitted to the registration module where the one time password verification will be triggered and if this was successful the new password will be saved and the user is able to login with the new password.

There are three HTTP endpoint:

<table>
    <tr>
        <th> URI </th>
        <th> HTTP-Method </th>
        <th> Access </th>
        <th> Email Template File Names </th>
        <th> Description </th>
    </tr>
    <tr>
        <td> /password/lostForm </td>
        <td> GET </td>
        <td> no access token needed </td>
        <td> - </td>
        <td> Will provide a HTML form with the required fields for change password including validation.
         The request will be submitted to the URL configured in the 'osiam.html.password.url' parameter. </td>
    </tr>
    <tr>
        <td> /password/lost </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization
         Parameters: 'userId' for whom the password should be changed. </td>
        <td> lostpassword-*.html, lostpassword.html, lostpassword-default-*.html, lostpassword-default.html </td>
        <td> This will generate a one time password an sending the user an email with a confirmation link
         pointing to the 'osiam.mail.passwordlost.linkprefix' config parameter including his one time password.
         The response will be the HTTP status code. </td>
    </tr>
    <tr>
        <td> /password/change </td>
        <td> POST </td>
        <td> access token in the Authorization header as HTTP Bearer authorization
         Parameters: 'userId', 'oneTimePassword' and 'newPassword' </td>
        <td> - </td>
        <td> This will validate the one time password and save the new password if the validation will be successful.
          The response will be the HTTP status code and the previously updated user if successful. </td>
    </tr>
</table>

# Change email mechanism
The change e-mail mechanism has also multiple steps.

First of all the user has to indicate on client side that he want to change his e-mail address.
Then the client will send a request including the new e-mail to the registration module.
Osiam will now generate a confirmation token and will send the user an email with a link in the content,
including the confirmation token. This url will also be hosted on client side and will point
to the 'osiam.mail.emailchange.linkprefix' config property.

The user need confirm his e-mail address by going to the url from the email's content.
Then the request must be submitted to the registration module where the confirmation token verification will be triggered and if this was successful the new e-mail address will be stored. Finally an information e-mail will be send to the user's old e-mail address.

There are three HTTP endpoints:

<table>
 <tr>
     <th> URI </th>
     <th> HTTP-Method </th>
     <th> Access </th>
     <th> Email Template File Names </th>
     <th> Description </th>
 </tr>
 <tr>
     <td> /email </td>
     <td> GET </td>
     <td> no access token needed </td>
     <td> - </td>
     <td> Will provide a HTML form with the required fields for change e-mail including validation.
      The request will be submitted to the URL configured in the 'osiam.web.email.url' parameter. </td>
 </tr>
 <tr>
     <td> /email/change </td>
     <td> POST </td>
     <td> access token in the Authorization header as HTTP Bearer authorization
      Parameters: 'newEmailValue' the new user's e-mail address. </td>
     <td> changeemail-*.html, changeemail.html, changeemail-default-*.html, changeemail-default.html </td>
     <td> This will generate a confirmation token an sending the user an email with a confirmation link
      pointing to the 'osiam.web.emailchange.linkprefix' config parameter including the confirmation token.
      The response will be the HTTP status code. </td>
 </tr>
 <tr>
     <td> /email/confirm </td>
     <td> POST </td>
     <td> access token in the Authorization header as HTTP Bearer authorization
      Parameters: 'userId', 'confirmToken' </td>
     <td> changeemailinfo-*.html, changeemailinfo.html, changeemailinfo-default-*.html, changeemailinfo-default.html </td>
     <td> This will validate the confirmToken and save the new e-mail if the validation will be successful.
       The response will be the HTTP status code and the previously updated user if successful. </td>
 </tr>
</table>