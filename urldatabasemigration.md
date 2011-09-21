# Triggering Database Migrations via URL

Starting with version 0.8.0 of DBMigrate, you can now migrate your database by calling a URL

To perform migrations via URL you'll need to use the "password" parameter along with the password you have specified in your /config/settings.cfm to [reload the application](http://cfwheels.org/docs/1-1/chapter/switching-environments) (you do have one, right???).  You'll also need to use the new URL parameter _migrateToVersion_ and specify the version number of the migration to change your database to.

## Syntax

https://<domain-name-here>/rewrite.cfm?controller=wheels&action=wheels&view=plugins&name=dbmigrate&password=<cfwheels-reload-password-here>&migrateToVersion=99999999999999

* Use "migrateToVersion=99999999999999" to migrate to the latest version of your database.
* Use "migrateToVersion=0" to remove all migrations from your database
* Use "migrateToVersion=12345678912345" to migrate to that specific database version
