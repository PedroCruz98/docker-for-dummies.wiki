# Docker

### The Basics

**Setup & First Commands**

Before running your first commands, you need to install it on your computer and set it up.  
That process is not detailed in this article, but you can look into [docker's official documentation](https://docs.docker.com/engine/install/).

**Running Your First Container**

Docker is a tool that builds and runs containers.  
The most basic workflow for a given container is:

1. Creating a Dockerfile;
2. Creating an Image based on that Dockerfile;
3. Running said Image.

**1. Creating a Dockerfile**

Docker builds images by reading the instructions from a Dockerfile.

A Dockerfile is a text file containing instructions for building your source code.  
The Dockerfile instruction syntax is defined by the specification reference in the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/).

The most commonly used keywords are presented in the following table.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Instruction**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | **Description** |
| - | - |
| `FROM <image>` | Defines a base for your image. |
| `RUN <command>` | Executes any commands in a new layer on top of the current image and commits the result. **`RUN`** also has a shell form for running commands. |
| `WORKDIR <directory>` | Sets the working directory for any **`RUN`**, **`CMD`**, **`ENTRYPOINT`**, **`COPY`**, and **`ADD`** instructions that follow it in the Dockerfile. |
| `COPY <src> <dest>` | Copies new files or directories from **`<src>`** and adds them to the filesystem of the container at the path **`<dest>`**. |
| `CMD <command>` | Lets you define the default program that is run once you start the container based on this image. Each Dockerfile only has one **`CMD`**, and only the last **`CMD`** instance is respected when multiple exist. |

As an example, a Java application Dockerfile is presented.

```dockerfile
# Use a Java image as the base
FROM openjdk:17-jdk-alpine

# Set the working dir inside the container
WORKDIR /app

# Copy the built JAR file into the container
# Adjust 'target/*.jar' if your build tool places it elsewhere
COPY target/my-app.jar sampleapp.jar

# Expose the port your application runs on
EXPOSE 8080

# Command to run the application when the container starts
ENTRYPOINT ["java", "-jar", "/app/sampleapp.jar"]
```

**2. Create an Image based on that Dockerfile**

The command to create an image is as follows:

```bash
docker build [OPTIONS] PATH | URL
```

- `OPTIONS` : Flags and options that modify the build behavior ([see more](https://www.cherryservers.com/blog/docker-build-command)).
- `PATH | URL` : This represents the build context or where you want to set up your docker container, which can be a local directory or a remote [Git](https://www.cherryservers.com/blog/how-to-install-git-ubuntu) repository.

Following our previous Java example, we could run the created image by using this command:

```bash
docker build -t sampleapp:latest .
```

> [!NOTE]
> The -t  option creates a tag related to our image, allowing us to refer to it by the tag.

**3. Running the Image**

After building the image we can, finally, start our container!

The run command is as follows:

```bash
docker container run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

Out of all the option, we have a list of some common ones:

- `-d`/`--detach`
**Purpose**: Run container in background and print container ID.
- `-p`/`--publish`
**Purpose**: Publish a container's port(s) to the host.
**Syntax**: <host_port>:<container_port>
- `--name`
**Purpose**: Assign a name to the container (if you don’t want the default naming behavior).
- `-v` / `--volume`
**Purpose**: Bind mount a volume (e.g. database initialization scripts for a database image)
**Syntax**: <computer_path_to_file_or_folder>:<container_path_to_file_or_folder>
- `--rm`
**Purpose**: Automatically remove the container when it exits (e.g. for test containers).

> [!TIP]
> Other options are listed on their [official documentation](https://docs.docker.com/reference/cli/docker/container/run/).

To run the image we created we can use the following command:

```bash
docker container run -t sampleapp:latest
```

Having the container up and running, we can check for its status and interact with it. Here are some basic commands to interact with the containers:

- `docker ps -a`
**Purpose**: View a list of all containers, including those that are stopped.
- `docker ps -a --filter ancestor=<image_name>`
**Purpose**: View a list of all containers that were created with the given image.
- `docker exec -it <container_name> bash`
**Purpose**: Entering a docker container.

> [!TIP]
> Other docker commands are presented in their [official documentation](https://docs.docker.com/reference/cli/docker/container/).