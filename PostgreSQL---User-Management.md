# PostgreSQL - User Management
* Permissions for database access within PostgreSQL are handled with the concept of a **role**
***
* **CREATE** ROLE
* **ALTER** ROLE
* **DROP** ROLE
***
[**PostgreSQL official documentation for CREATE ROLE**](https://www.postgresql.org/docs/10/sql-createrole.html)

### CREATE USER
`CREATE USER` is same as `CREATE ROLE role_name LOGIN`

Key options for CREATE ROLE
* SUPERUSER | NOSUPERUSER
* CREATEDB | NOCREATEDB
* CREATEROLE | NOCREATEROLE
* INHERIT | NOINHERIT
* LOGIN | NOLOGIN
* [ ENCRYPTED ] PASSWORD 'password'
