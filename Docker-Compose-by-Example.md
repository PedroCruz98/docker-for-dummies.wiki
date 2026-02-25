Docker Compose is a tool for defining and running multi-container applications.

You still need Dockerfiles to create your own images, but their relationships and other configurations can be done in a single yaml file.  
This file can be a bit complex at first, so **we’ll go layer by layer** building the connections we built on our Java Application and Database.

## Base Structure

The base file name defaults to `docker-compose.yaml`, but can be changed to any other, as long as it is referred on the commands.

```yaml
# docker-compose.yaml

version: '3.9'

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

version: '3.9'

services:
  oracle-db:
    # ...

  java-app:
    # ...

volumes:
  oracle-data: 
```

### 2. Configuring the Database

In our example we don't need to create a new image for our database, since the one we were basing it from on the Dockerfile is able to be used directly.  
That means that we can erase our Database Dockerfile and set it up as such:

```yaml
# docker-compose.yaml

version: '3.9'

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: oracle-db
    environment:
      ORACLE_PASSWORD: ocraclePass
      APP_USER: appUser
      APP_USER_PASSWORD: userPass
    ports:
      - "1521:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata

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

### 3. Configuring the Java Application

After these changes we are ready to setup our Java App. For this component we keep the Dockerfile with its (almost) entire configuration and just need to refer to that same image. That way we have the following:

```yaml
version: '3.9'

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: oracle-db
    environment:
      ORACLE_PASSWORD: oraclePass
      APP_USER: appUser
      APP_USER_PASSWORD: userPass
    ports:
      - "1521:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata

  java-app:
    image: sampleapp:latest
    container_name: java-app
    environment:
      DB_HOST: oracle-db
      DB_PORT: 1521
      DB_SERVICE: FREEPDB1
      DB_USER: appUser
      DB_PASSWORD: userPass
    ports:
      - "8080:8080"
    depends_on:
      - oracle-db

volumes:
  oracle-data: 
```

As you can see, we do add `depend_on` configuration that starts this container after the defined container.

> [!WARNING]
> Depends on guarantees the starting sequence, but doesn't wait for the first component to be ready
> before starting the latter.

Since we are already defining our environment variables in the yaml file, our next step is to simply Java App’s Dockerfile and remove redundant information.

```dockerfile
FROM openjdk:17-jdk-alpine

WORKDIR /app
COPY app.jar app.jar
EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

### 4. Single Env File for Easier Changes [Optional]

The last step demonstrated in this article is setting our yaml values into variables that can be grouped in a single file. For that we only need to add a  .env  file on the same directory as our yaml file and fill it as such:

```bash
# Oracle DB
ORACLE_PASSWORD=mypassword
APP_USER=myuser
APP_USER_PASSWORD=mypassword
DB_PORT=1521

# Java App
JAVA_APP_PORT=8080
DB_SERVICE=FREEPDB1
```

Having this file, we can now alter our YAML file to its final version.

```yaml
version: '3.9'

services:
  oracle-db:
    image: gvenzl/oracle-free:23
    container_name: oracle-db
    environment:
      ORACLE_PASSWORD: ${ORACLE_PASSWORD}
      APP_USER: ${APP_USER}
      APP_USER_PASSWORD: ${APP_USER_PASSWORD}
    ports:
      - "${DB_PORT}:1521"
    volumes:
      - oracle-data:/opt/oracle/oradata

  java-app:
    image: sampleapp:latest
    container_name: java-app
    environment:
      DB_HOST: oracle-db
      DB_PORT: ${DB_PORT}
      DB_SERVICE: ${DB_SERVICE}
      DB_USER: ${APP_USER}
      DB_PASSWORD: ${ORACLE_PASSWORD}
    ports:
      - "${JAVA_APP_PORT}:8080"
    depends_on:
      - oracle-db

volumes:
  oracle-data:

```

> [!WARNING]
> We can’t use  .env  file to pass variables to our Dockerfile.

> [!NOTE]
> There are other ways to simplify or entirely remove the Dockerfile necessity. That should be done in future investigations.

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