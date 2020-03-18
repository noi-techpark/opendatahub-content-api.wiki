# Import via `psql`

* Create a database named `tourism` with the following command in `psql`:    
  `CREATE DATABASE tourism WITH ENCODING = 'UTF8';`

* Comment out an eventual `CREATE SCHEMA public` from the SQL dump file!

* Enable database extensions:
  * Connect to database via `\c tourism`
  * `CREATE EXTENSION cube;`
  * `CREATE EXTENSION earthdistance;`
  * `CREATE EXTENSION cube WITH SCHEMA public;`
  * `CREATE EXTENSION earthdistance WITH SCHEMA public;`

* Import SQL dump with the following command:
  Quit psql (\q) and run the following from the console:    
  `psql -U postgres -d tourism -1 -f dump-tourism-XYZ.sql`