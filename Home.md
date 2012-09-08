#  mifosx

This page lists out the instructions for getting started on mifosx for Developers.

## Github & Git

see [Github-&-Git](https://github.com/keithwoodlock/mifosx/wiki/Github-&-Git)

## Gradle Setup

see [Gradle setup](https://github.com/keithwoodlock/mifosx/wiki/Gradle)

## Eclipse Setup

see [Eclipse setup](https://github.com/keithwoodlock/mifosx/wiki/Eclipse)

## Database setup

see [MySQL database setup](https://github.com/keithwoodlock/mifosx/wiki/MySQL-Database-Setup)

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

### Commands
Open up a terminals or command prompt.

On terminal, move into the *mifosng-provider* directory and execute `gradle clean tomcatRunWar`

If all has gone well, the platform should be available at: [https://localhost:8443/mifosng-provider/api/v1/offices?tenantIdentifier=default](https://localhost:8443/mifosng-provider/api/v1/offices?tenantIdentifier=default)

You should be able to log into platform with Username: **mifos** and Password: **password**.

For client applications built on top of the platform see the https://github.com/keithwoodlock/mifosx-community-apps repository.

## Troubleshooting Help

### BindException Errors
If you get the _java.net.BindException: Address already in use <null>:8080_ exception whilst running the gradle command inside the *mifosng-provider* directory, you may need to kill the process which is already using 8080 (`netstat -aon | grep 8080`).