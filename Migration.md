## from 1.2 to 1.3
The localization files are now named to "i18n" instead of "l10n".
Also now they have additional descriptions in the middle of a expression.

Here are a few examples:

<table>
    <tr>
        <th> Before: </th>
        <th> After: </th>
    </tr>
    <tr>
        <td> registration.title </td>
        <td> registration.html.title </td>
    </tr>
    <tr>
        <td> registration.headline </td>
        <td> registration.html.headline </td>
    <tr>
        <td> registration.userName </td>
        <td> registration.user.userName </td>
    </tr>
    <tr>
        <td> Email.registrationUser.email </td>
        <td> registration.validation.email </td>
    </tr>
</table>

## from 0.21 to 1.0
* You have to run the auth server sql script (ATTENTION!): https://github.com/osiam/server/blob/master/auth-server/src/main/sql/migration/from_0_20_to_0_21.sql
* The validation token endpoint changed. Put the token you want to validate directly in the authorization header instead of putting in the URI.

## from 0.19 to 0.20
* The auth-server has a new interface with bootstrap.
* [How-to integrate the 3-legged flow into your application](https://github.com/osiam/server/wiki/detailed_reference_installation#configuring-login-with-authorization-code-grant)
* Please consider the new interfaces:
<table>
 <tr>
     <th> Description </th>
     <th> HTTP-Method </th>
     <th> Old URI </th>
     <th> New URI </th>
 </tr>
 <tr>
     <td> Login page </td>
     <td> GET </td>
     <td> /login or /login.jsp </td>
     <td> /login or /login.html </td>
 </tr>
 <tr>
     <td> Login check </td>
     <td> POST </td>
     <td> /login.do </td>
     <td> /login/check </td>
 </tr>
 <tr>
     <td> Login error </td>
     <td> GET </td>
     <td> /login.jsp?authentication_error=true </td>
     <td> /login/error </td>
 </tr>
</table>

## from 0.18 to 0.19
* The registration module has been moved to his own [github repository](https://github.com/osiam/addon-self-administration)

## from 0.17 to 0.18
Only updates in the registration module!
* You need to update your osiam-registration.properties like explained here: https://github.com/osiam/server/wiki/OSIAM-Registration-Module#wiki-migration
* New template engine for the emails! You don't have to change anything, but the email content and subject changed for the four different emails. You could now add your own email template files! Have look at the new registration module manual: https://github.com/osiam/server/wiki/OSIAM-Registration-Module
 
## from 0.16 to 0.17
* All rows and their relations in ```scim_extension_field_value``` with empty ```value``` column will be deleted
* Add indices to all multivalueattributes (```scim_email```, ...) and ```scim_extension_field_value```<br/>
Run [migration script](https://github.com/osiam/server/blob/master/resource-server/src/main/resources/sql/migration/from_0_16_to_0_17.sql) -> **be aware of running against productive system without testing**

## from 0.15.6 to 0.16
* ```RoleEntity``` and ```X509CertificateEntity``` - now both have a Type field.<br />
PostgreSQL Database Migration:<br />
ALTER TABLE scim_certificate ADD COLUMN type character varying(255);<br />
ALTER TABLE scim_roles ADD COLUMN type character varying(255);