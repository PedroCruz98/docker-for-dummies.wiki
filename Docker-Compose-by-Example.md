Docker Compose is a tool for defining and running multi-container applications.

You still need Dockerfiles to create your own images, but their relationships and other configurations can be done in a single yaml file.  
This file can be a bit complex at first, so **we’ll go layer by layer** building the connections we built on our Java Application and Database.

## Base Structure

The base file name defaults to `docker-compose.yaml`, but can be changed to any other, as long as it is referred on the commands.

```yaml
# docker-compose.yaml

services:
  # ...

volumes:
  # ...

networks:
  #...
```

There are three major components:

1. **Services:**  
The component we'll explore further, is where we put our containers’ configurations.

2. **Volumes:**  
Physical areas of disk space shared between the host and a container, or even between containers.  
In other words, a volume is a shared directory in the host, visible from some or all containers.

3. **Networks:**  
Define the communication rules between containers and the host.  
Common network zones will make containers’ services discoverable by each other,  
while private zones will segregate them in virtual sandboxes.

> [!IMPORTANT] 
> In the current document we will:
> * **Ignore Network** configuration.  
> *There’s one created by default that fulfills our current needs.*  
>
> * **Configure one Volume** only for our database.  
> *If something goes wrong, or we fully restart our container, all data needs to be saved.*

### 1. Defining Our Services

Expanding our YAML file, we need to define our 2 services, the `java-app` and our `oracle-db`:

```yaml
# docker-compose.yaml

services:
  oracle-db:
    # ...

  java-app:
    # ...

volumes:
  oracle-data: 
```

### 2. Configuring the Database

In this example we'll ignore the existing database image.  

Instead, we'll make it so the `docker-compose.yaml` knows how to properly build the image we want similar to the one we had on the `Dockerfile`.  
To do that, we have to transfer that configuration to our service as represented below:

```yaml
# docker-compose.yaml

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: database
    environment:
      ORACLE_PASSWORD: mypassword
      APP_USER: mouser
      APP_USER_PASSWORD: mypassword
    ports:
      - "1521:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata
      - ./init.sql:/container-entrypoint-initdb.d/init.sql

  java-app:
    # ...

volumes:
  oracle-data: 
```

We defined a couple of parameters:

* `image` - Defines container’s base image.
* `container_name` - Sets the container’s name.
* `environment` - Defines the environment variables of the contained system.  
**syntax**: *<variable_name>*:*<variable_value>*  

* `ports` - Maps the host’s and container’s ports.  
**syntax**: *<host_port>*:*<container_port>*  

* `volumes` - Maps the host’s and container’s volumes.  
**syntax**: *<host_volume>*:*<container_volume>*  

> [!NOTE]
> ./init.sql:/container-entrypoint-initdb.d/init.sql - mounts our database creation script into the container

### 3. Configuring the Server Application

For the server application, we removed the environment variables from the `Dockerfile` and created a new image: `compose-server:latest`.

```dockerfile
# Dockerfile

FROM amazoncorretto:17-alpine
WORKDIR /app

COPY /build/libs/events-0.0.1-SNAPSHOT.jar application.jar
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/application.jar", "--spring.profiles.active=oracle"]
```

Having done that, we just need to **reference that image** and **configure it**, as shown below.

```yaml
# docker-compose.yaml

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: oracle-db
    environment:
      ORACLE_PASSWORD: mypassword
      APP_USER: myuser
      APP_USER_PASSWORD: mypassword
    ports:
      - "1521:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata

  java-app:
    image: compose-server:latest
    container_name: java-app
    environment:
      APP_USER: myuser
      APP_USER_PASSWORD: my password
      DATABASE_PORT: 1521
    ports:
      - "8080:8080"
    depends_on:
      - oracle-db

volumes:
  oracle-data: 
```

The only thing different that we add is the `depend_on` configuration, that starts this container after the defined container.

> [!WARNING]
> Depends on guarantees the starting sequence, but doesn't wait for the first component to be ready
> before starting the latter.

### 4. Single Env File for Easier Changes [Optional]

When we read the `docker-compose.yaml` we come across several repeated values.  
Those same values are fixed, by now, but could be changed in the future if we were to add some other **services** to our
configuration.

This implies that we would need to change all those individual references every time we update them.  
To avoid any error in those future changes, we can set up a file with those variables and reference them in our compose file.

First thing to do is to create our environment file.

```env
# .env

ORACLE_PASSWORD=mypassword
APP_USER=myuser
APP_USER_PASSWORD=mypassword
DB_PORT=1521
JAVA_APP_PORT=8080
DB_SERVICE=FREEPDB1
```

Having this file, we can now alter our YAML file to its final version.

```yaml
# docker-composee.yaml

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: database
    environment:
      ORACLE_PASSWORD: ${ORACLE_PASSWORD}
      APP_USER: ${APP_USER}
      APP_USER_PASSWORD: ${APP_USER_PASSWORD}
    ports:
      - "${DB_PORT}:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata
      - ./init.sql:/container-entrypoint-initdb.d/init.sql

  java-app:
    image: compose-server:latest
    container_name: server
    environment:
      APP_USER: ${APP_USER}
      APP_USER_PASSWORD: ${APP_USER_PASSWORD}
      DATABASE_PORT: ${DB_PORT}
    ports:
      - "${JAVA_APP_PORT}:8080"
    depends_on:
      - oracle-db

volumes:
  oracle-data:
```

> [!WARNING]
> The `.env` strategy **only works for** `docker-compose.yaml`, not on `Dockerfile`.


## Commands

In order to have the commands working properly for the example shown in this article, we need to follow the below file structure:

```
project-folder/
├─ docker-compose.yaml
└─ .env
```

We can then run our commands inside our  project-folder .

The following lists contains the necessary basic docker compose commands (see more):

- `docker compose up` - Run the containers
- `docker compose up -d`  - Run the containers in the background
- `docker compose down` - Stop the containers
- `docker compose restart` - Restart the containers
- `docker compose ps` - Lists all containers
- `docker compose logs` - Shows logs of all the containers
- `docker compose logs -f` - Shows logs of all the containers in real time