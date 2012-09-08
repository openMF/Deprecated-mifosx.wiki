## Database setup

Assuming you already have a version of MySql installed. To get started quickly you can just setup the latest demo database.

Mifos X has support for hosting multiple tenants so we use two database schemas:

1. **mifosplatform-tenants:** which is responsible for persisting the tenant information which is used when deciding what schema each incoming request in the platform should route to.
1. **mifostenant-default:** All tenant specific schemas follow the pattern *mifostenant-xxxx*, out of the box the *default* schema is used to represent a demo 

### Create schema/database named *mifosplatform-tenants*

> create database 'mifosplatform-tenants';

Then apply file; mifosng-db/multi-tenant-demo-backups/0001-mifos-platform-shared-tenants.sql

`mysql -u[user] -p[password] mifosplatform-tenants < mifosng-db/multi-tenant-demo-backups/0001-mifos-platform-shared-tenants.sql` 

### Create schema/database named *mifostenant-default*

> create database 'mifostenant-default';

Then apply file; mifosng-db/multi-tenant-demo-backups/mifostenant-default.backup.sql to this database;

`mysql -u[user] -p[password] mifostenant-default < mifosng-db/multi-tenant-demo-backups/mifostenant-default.backup.sql` 

## Starting the Mifos X Platform From The Command Line.

### If Using Different MySQL User/Password than what is configured

**Note:** When launching the platform from the command line for developement, the user/password used for the database is root/mysql. If your root user password for mysql is different, you should change the password in the file `mifosng-provider/src/test/resources/META-INF/context.xml`

Also, you want to update the *schema settings* associated with each entry in the `mifosplatform-tenants` database:

Example of updating tenant with id 1 to use mifos/mifos as username/password for database connections.

`
UPDATE mifosplatform-tenants.tenants
SET
schema_server = 'localhost',
schema_server_port = '3306',
schema_username = 'mifos',
schema_password = 'mifos'
WHERE id=1;
`