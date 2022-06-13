# Install Iris Scan System

The Iris Scan system consists of an application – NServer – which performs biometric template matching and database which stores application user details and peoples’ biographic and Iris scan template.

The NServer requires activation of NServer and IrisMatcher licenses.

## Database

### Requirements

*	The running MySQL 5.7 database server is required. 
*	The database server must be accessible from server where the NServer application is going to be installed. 
*	The database server can be shared with OpenMRS backend application database server.

### Configuration

* Create new database schema and new user with privileges listed in command below. The schema and user are going to be used by the NServer.

  * <span style="color: blue;"> GRANT INSERT, DELETE, UPDATE, SELECT, DROP, CREATE ON </span> <span style="color: red;">schema</span> <span style="color: blue;"> TO </span> <span style="color: red;"> db_user @ localhost </span> <span style="color: blue;"> IDENTIFIED BY </span> <span style="color: red;"> 'password' </span>

```python 
1.	GRANT INSERT, DELETE, UPDATE, SELECT, DROP, CREATE 	ON <schema>.* TO <db_user>@localhost IDENTIFIED BY '<password>'; 
``` 

de


<span style="color: red;">text</span>