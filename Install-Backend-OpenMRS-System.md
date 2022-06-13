# Install Backend OpenMRS system

## Requirements

The Connect for Life backend application runs as a self-contained docker image with a connection to an external database.
The installation requires:
*	Running MySQL 5.7 server.
*	General purpose server with Docker Engine and Docker Compose installed.

### MySQL server configuration details
*	The server must listen on 3306 port.
*	The SQL server must be accessible from the Docker host server.
*	In case of AWS RDS, the log_bin_trust_function_creators variable must be set to 1.
*	There must be a user and schema created for an OpenMRS application:
    *	There are no requirements for username, but `openmrs` is preferred
    *	Schema name must be `openmrs`
    *	Character set must be `utf8`
    *	For collation `utf8_unicide_ci` is preferred
