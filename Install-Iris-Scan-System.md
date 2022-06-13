# Install Iris Scan System

The Iris Scan system consists of an application – NServer – which performs biometric template matching and database which stores application user details and peoples’ biographic and Iris scan template.

The NServer requires activation of NServer and IrisMatcher licenses.

## Database

### Requirements

*	The running MySQL 5.7 database server is required. 
*	The database server must be accessible from server where the NServer application is going to be installed. 
*	The database server can be shared with OpenMRS backend application database server.

### Configuration

1. Create new database schema and new user with privileges listed in command below. The schema and user are going to be used by the NServer.

```sql
GRANT INSERT, DELETE, UPDATE, SELECT, DROP, CREATE 
ON <schema>.* TO <db_user>@localhost IDENTIFIED BY '<password>'; 
``` 

2. Create the user table within the new schema

    1. Create table
    ```sql
CREATE TABLE usertbl
  (
     template LONGBLOB NOT NULL,
     dbid     TINYTEXT NOT NULL,
     id       INT(11) NOT NULL auto_increment,
     PRIMARY KEY (`id`)
  )
``` 

    2. 


<span style="color: red;">text</span>