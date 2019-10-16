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

## SQLs
```
/*********************/
-- Create Schema (and clean up default privilege for Prod DB) 
drop schema <schema_name> cascade;
create schema <schema_name>;
REVOKE ALL ON SCHEMA <schema_name> from public;
REVOKE ALL PRIVILEGES ON ALL TABLES IN schema <schema_name> from public;
REVOKE ALL ON ALL TABLES IN SCHEMA <schema_name> FROM public;

-- Create role
create role role1;
GRANT connect, temporary on database testdb to role1;
GRANT USAGE ON SCHEMA <schema_name> to role1;
GRANT SELECT ON <schema_name>.<table_name> to role1;

-- Create user and attach to the role
create role user1 IN role role1 LOGIN PASSWORD 'pass1';
/*********************/
```

## Connecting to AWS
### 1. Create AWS Policy
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "rds-db:connect"
            ],
            "Resource": [
                "arn:aws:rds-db:region:account-id:dbuser:DbiResourceId/db-user-name"
            ]
        }
    ]
}
```
### 2. Create AWS Role and attach to the policy
