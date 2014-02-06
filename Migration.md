### from 0.15.6 to 0.16
* ```RoleEntity``` and ```X509CertificateEntity``` - now both have a Type field.
* PostgreSQL Database Migration:
* ALTER TABLE scim_certificate ADD COLUMN type character varying(255);
* ALTER TABLE scim_roles ADD COLUMN type character varying(255);