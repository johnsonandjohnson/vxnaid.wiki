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

## Preparation

Before the installation of Connect for Life backend application can happen, you need to obtain the Vxnaid package. This can be found [here](https://github.com/orgs/johnsonandjohnson/openmrs-distro-vxnaid). You can either download the ready-made package which consists of a Docker image file, _docker-compose.run.yml_ configuration file and _.env_ file with example runtime configuration or you can build them by yourself using publicly available sources.

### Building package

Building package requires Docker Engine and Docker Compose to be installed.
1.	Download the _cfl-openmrs/VMP_ GIT project from the publicly available Connect for Life repository.
2.	Check the included _cfl/README.md_ file and follow instructions from the Production section.

## Installation

The Connect for Life backend application is packaged as a Docker image. Together with an image file (tar.gz archive) a _docker-compose.run.yml_ file and _.env_ file are distributed.

### Startup process

When using an empty database, the first startup is considered as Initial Startup. During the Initial Startup the database tables are created, and the initial data is loaded – this includes an import of CIEL Concept Directory package maintained by Open Concept Lab (OCL) initiative. The Initial Startup must be explicitly configured and takes considerable amount of time – depending on machine from 15 minutes to couple of hours.

Following application restarts can be performed using regular Docker commands.

Updating application requires loading a new version of Docker image.

All commands must be executed from the root directory of the distribution package:

```
<root-directory>/
├── .env
├── docker-compose.run.yml
└── openmrscfldistrovmp_X.Y.Z.tar.gz
```

### Loading an image

The Docker image must be loaded first, to do this run following command: <br>

_docker load < openmrscfldistrovmp_X.Y.Z.tar.gz_ <br>

Where X.Y.Z is a version of the distribution package. <br>

Verification of the loaded image can be done by running following command: <br>

_docker images_ <br>

The result should be a list of all images in your local Docker, expected result should look similar to the following: <br>

|REPOSITORY             |	TAG     |	IMAGE ID        |	CREATED         |	SIZE    |
| ---------------       | --------- | ----------------- | ----------------- | --------- |
|openmrscfldistrovmp    |	1.1.6   |	3d70715b03e6    |	41 minutes ago  |	816MB   |

### Environment configuration using.env

The .env file contains configuration specific for each environment. The following table explains each property in detail. Once the system has started the file can be deleted.

|Property Name           | Example value     |	Description       |
| ----------------       | ----------------- | ------------------ | 
|INITIAL_STARTUP    |	False   |	Configures whether the next startup is the Initial Startup.   |	
|TOMCAT_PORT    |	80   |	The HTTP port of the Docker host machine which is going to be used by the application.  |	
|DB_HOST    |	myDatabase.abc123.eu-west-1.rds.amazonaws.com   |	The host name or IP address of the MySQL database server. Must be accessible from Docker host.  |	
|DB_USERNAME   |	openmrs   |	The database username for the application to use. This user must have full access to `openmrs` schema. |
|DB_PASSWORD |	S3cretP4$$w0rd  |	The database user password. Once the system has started it must be removed.  |	
|BIOMETRIC_ENABLE   |	true   |	Whether the Biometric functions should be enabled.  |	
|BIOMETRIC_SERVER_HOST   |	127.0.0.1   |	The host name or IP address of Biometric server.   |	
|BIOMETRIC_SERVER_ADMIN_PORT   |	24932   |	The admin port of Biometric server.  |
|BIOMETRIC_SERVER_CLIENT_PORT    |	25452   |	The client port of Biometric server.  |	
|BIOMETRIC_SERVER_MATCHING_THRESHOLD   |	40   |	The matching threshold. |	
|BIOMETRIC_DB_HOST  |	127.0.0.1   |	The host name or IP address of  Biometric database server.  |	
|BIOMETRIC_DB   |	iris_newpoc   |	The name of Biometric database. |	
|BIOMETRIC_DB_PORT   |	1433   |	The port of Biometric database server.   |	
|BIOMETRIC_DB_USERNAME  |	cfl_demo_iris   |	The Biometric server user used by the application to access the Biometric  |	
|BIOMETRIC_DB_PASSWORD  |	S3cretP4$$w0rd  |The password for the Biometric server user.   |	
|BIOMETRIC_DB_FETCH_SIZE  |	1000   |	The JDBC statement fetch size to be used by Biometric module when reading Biometric database.  |

### Initial Startup of the Connect for Life Application

Verify that:

*	Database is configured as required, is running and is accessible from Docker host.
*	The .env file contains proper configuration. 
    *	**Especially verify if Initial Startup property is set to true.**

Run following command to start loaded image using .env configuration.

_docker-compose -f docker-compose.run.yml up -d web_

Optionally, inspect log output by running following command. It will print new log entries as they appear. Be cautious that during the Initial Startup the application will print huge amount of log entries during import of OCL Concepts.

_docker logs -f --tail 500 cfl_web_1_

### After initial Startup

**The Initial Startup should be performed only once.** 
To ensure that, once the Initial Startup is complete you should perform following steps:

*	Set INITIAL_STARTUP property in the .env file to false.
*	Run command:
    *	_docker-compose -f docker-compose.run.yml up -d web_

From now on, you can use regular docker commands to stop, start or restart application container:

To simply restart application container run:

_docker restart cfl_web_1_

### Application update

To update running application to the new version of Vxnaid distribution you need the Docker image of the new version and new _docker-compose.run.yml._

The image contains the new version of the application, the YML file contains configuration which tells Docker to use the new version.

The _.env_ file should stay the same unless explicit information is provided with the new version.

The new image has to be loaded into Docker.

_docker load < openmrscfldistrovmp_X.Y.Z.tar.gz_

Where X.Y.Z is a new version of the distribution package.

Listing all images in Docker should show image with a new version and any previous version:

docker images

Example result:

|REPOSITORY             |	TAG     |	IMAGE ID        |	CREATED         |	SIZE    |
| ---------------       | --------- | ----------------- | ----------------- | --------- |
|openmrscfldistrovmp    |	1.1.6   |	3d70715b03e6    |	41 minutes ago  |	816MB   |
|openmrscfldistrovmp    |	1.1.5   |	2d69615b03c5    |	2 days ago      |	816MB   |

During update, the **INITIAL_STARTU**P property in the _.env_ file **must be false**.

Run following command to stop running the application and start a new version.

_docker-compose -f docker-compose.run.yml up -d web_

Optionally, inspect log output by running following command.

_docker logs -f --tail 500 cfl_web_1_

