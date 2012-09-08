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

## Launching platform server locally from the command line

see [Launching platform server locally from the command line](https://github.com/keithwoodlock/mifosx/wiki/Launching-platform-server-locally-from-the-command-line)

## Troubleshooting Help

### BindException Errors
If you get the _java.net.BindException: Address already in use <null>:8080_ exception whilst running the gradle command inside the *mifosng-provider* directory, you may need to kill the process which is already using 8080 (`netstat -aon | grep 8080`).