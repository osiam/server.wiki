## from 0.16 to 0.17
* All rows and their relations in ```scim_extension_field_value``` with empty ```value``` column will be deleted
* Add indices to all multivalueattributes (```scim_email```, ...) and ```scim_extension_field_value```<br/>
Run [migration script](https://github.com/osiam/server/blob/master/resource-server/src/main/resources/sql/migration/from_0_16_to_0_17.sql) -> **be aware of running against productive system without testing**

## from 0.15.6 to 0.16
* ```RoleEntity``` and ```X509CertificateEntity``` - now both have a Type field.<br />
PostgreSQL Database Migration:<br />
ALTER TABLE scim_certificate ADD COLUMN type character varying(255);<br />
ALTER TABLE scim_roles ADD COLUMN type character varying(255);