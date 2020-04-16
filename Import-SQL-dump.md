## Import via `psql`

* Create a database named `tourism` with the following command in `psql`:    
  `CREATE DATABASE tourism WITH ENCODING = 'UTF8';`

* Enable database extensions:
  * Connect to database via `\c tourism`
  * `CREATE EXTENSION cube;`
  * `CREATE EXTENSION earthdistance;`
  * `CREATE EXTENSION pg_trgm;`

* Plain SQL Dump: Import SQL dump with the following command:
  Quit psql (`\q`) and run the following from the console:    
  `psql -U postgres -d tourism -f dump-tourism-XYZ.sql`

* Custom SQL Dump: Import custopm SQL dump with the following command:
  Quit psql (`\q`) and run the following from the console:    
  `pg_restore -U postgres -F c -d tourism -f dump-tourism-XYZ.sql`

  *Ignore all errors!*

## Import via `pg_restore`

If you have a custom format export you can use pg_restore to import the db.    
The following command works if you have an existing database `tourism`:

`pg_restore -U postgres -h localhost -d tourism -c .\dump-tourism-XYZ.sql`

*Ignore all errors!*