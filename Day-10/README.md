#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 10 – Introduction to Docker and Container Management

## 1. Overview

Docker is a platform that helps developers package and execute applications inside containers. It provides a consistent environment for running software across different systems.

During this session, I explored the fundamentals of containerization, Docker architecture, images and containers. I also practised Docker commands to download images, create containers, access applications through mapped ports and manage container operations.

## 2. Concepts Covered

- Basics of containerization.
- Docker platform and its uses.
- Docker Engine and its components.
- Docker client-server architecture.
- Docker images and containers.
- Difference between containers and virtual machines.
- Running containers using `docker run`.
- Port forwarding and container lifecycle management.

## 3. Understanding Containerization

Containerization is a method of running applications in separate, isolated environments called containers.

A container includes the application and the required files, libraries and configuration needed for execution. It shares the host operating system's kernel instead of requiring a complete operating system for every application.

**Benefits of containerization:**

1. **Isolation:** Applications operate in separate environments.
2. **Portability:** Containers can run on different compatible systems.
3. **Resource efficiency:** Containers generally require fewer resources than full virtual machines.
4. **Consistency:** Helps maintain similar application environments during development and deployment.
5. **Faster execution:** Containers can usually be started quickly.

## 4. Docker Platform

Docker provides tools for creating, managing and distributing containers.

It helps developers package applications and their dependencies into images, which can then be used to create containers.

### Where Docker is useful

- Deploying web applications.
- Running databases and other services.
- Creating development and testing environments.
- Supporting continuous integration and deployment workflows.
- Running multiple isolated applications on the same host.

## 5. Docker Components and Tools

Docker includes several components that work together.

| Component | Function |
|---|---|
| Docker CLI | Accepts commands from the user |
| Docker Engine | Provides the core container management functionality |
| Docker Daemon | Handles container and image operations |
| Docker Desktop | Provides a graphical environment for managing Docker |
| Docker Hub | Hosts and distributes container images |
| Docker Compose | Manages applications containing multiple services |
| Dockerfile | Defines instructions for creating an image |

### Docker Engine

Docker Engine is responsible for building and running containers.

Its major components include:

- **Docker Client:** Sends commands to the Docker Engine.
- **Docker Daemon (`dockerd`):** Manages images, containers, networks and volumes.
- **Docker API:** Provides communication between the client and daemon.
- **Container Runtime:** Works with lower-level components to start and manage containers.

## 6. Working of Docker Architecture

Docker uses a client-server model to process user commands.

```text
        User
          |
      Docker CLI
          |
      Docker API
          |
     Docker Daemon
          |
      Containerd
          |
       Runtime
          |
      Containers

     Image Registry
          |
    Image Download
```

### Execution flow

1. The user enters a Docker command in the terminal.
2. The Docker client forwards the request to the daemon.
3. The daemon checks for the required image.
4. If the image is unavailable locally, Docker downloads it from a registry.
5. A container is created using the selected image.
6. The container starts executing the application.

## 7. Docker Images

A Docker image is a template used to create containers. It contains the application files and the environment required to execute the application.

Images can be downloaded from Docker Hub or created using a Dockerfile.

Examples of commonly used images:

| Image | Purpose |
|---|---|
| `ubuntu` | Linux-based environment |
| `nginx` | Web server |
| `mysql` | Database server |
| `redis` | In-memory data store |

Command to download an image:

```bash
docker pull nginx
```

This command downloads the Nginx image from the configured image registry.

## 8. Docker Containers

A container is an executable instance created from a Docker image.

The image acts as a template, while the container provides the environment in which the application runs.

### Comparison: Image and Container

| Image | Container |
|---|---|
| Acts as a template | Acts as a running or stopped instance |
| Contains application files and configuration | Executes the application |
| Used to create containers | Created from an image |
| Can be shared through registries | Has its own lifecycle |

Multiple containers can be created from the same image.

## 9. Docker Containers vs Virtual Machines

Both technologies provide isolation, but their architectures are different.

**Virtual Machine structure**

```text
       Hardware
          |
       Host OS
          |
      Hypervisor
          |
    ----------------
    |              |
  Guest OS       Guest OS
    |              |
  App + Libs     App + Libs
```

**Container structure**

```text
       Hardware
          |
       Host OS
          |
    Docker Engine
          |
    ---------------
    |             |
 Container 1   Container 2
    |             |
   App           App
```

| Containers | Virtual Machines |
|---|---|
| Share the host OS kernel | Run a separate guest OS |
| Generally lightweight | Generally require more resources |
| Usually start faster | Usually take longer to start |
| Package applications and dependencies | Include a complete guest OS |
| Suitable for portable application deployment | Suitable when a separate OS environment is required |

## 10. Running Containers with Docker Run

The `docker run` command is used to create and start a container from an image.

General syntax:

```bash
docker run [OPTIONS] IMAGE
```

Example:

```bash
docker run hello-world
```

When this command is executed:

1. Docker searches for the image locally.
2. Downloads it if it is not available.
3. Creates a container from the image.
4. Executes the configured program.
5. Displays the output in the terminal.

The `hello-world` container normally exits after displaying its confirmation message.

## 11. Frequently Used Docker Commands

### Checking Docker

```bash
docker --version
docker version
docker info
```

These commands display the installed Docker version and information about the Docker environment.

### Downloading an image

```bash
docker pull nginx
```

Downloads the Nginx image.

### Viewing available images

```bash
docker images
```

Displays the images currently stored on the local system.

### Creating and running a container

```bash
docker run hello-world
```

Creates and executes a simple test container.

### Running a container in the background

```bash
docker run -d nginx
```

The `-d` option starts the container in detached mode.

### Assigning a container name

```bash
docker run -d --name my-nginx nginx
```

Creates a container with the name `my-nginx`.

### Listing active containers

```bash
docker ps
```

Displays containers that are currently running.

### Listing all containers

```bash
docker ps -a
```

Displays both running and stopped containers.

### Checking container output

```bash
docker logs my-nginx
```

Displays the logs generated by the specified container.

### Accessing a running container

```bash
docker exec -it my-nginx sh
```

Opens an interactive shell inside the container.

Use `exit` to return to the host terminal.

## 12. Port Mapping in Docker

Applications running inside containers may listen on specific ports. Port mapping connects a port on the host system to a port inside the container.

General syntax:

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d --name web-app -p 8080:80 nginx
```

In this example:

- `8080` represents the host port.
- `80` represents the container port.
- `-p` enables port mapping.
- `nginx` specifies the image.

After starting the container, open the following address in the browser:

```text
http://localhost:8080
```

The request received on host port 8080 is forwarded to port 80 inside the container.

## 13. Managing the Container Lifecycle

Docker provides commands to control containers during different stages of execution.

| Command | Description |
|---|---|
| `docker run` | Creates and starts a container |
| `docker create` | Creates a container without starting it |
| `docker start` | Starts an existing container |
| `docker stop` | Stops a running container |
| `docker restart` | Restarts a container |
| `docker pause` | Temporarily suspends container processes |
| `docker unpause` | Resumes suspended processes |
| `docker kill` | Sends a termination signal to the container's main process |
| `docker rm` | Removes a stopped container |

A container may be running, stopped or exited. An exited container remains available in Docker's container list until it is removed.

## 14. Practical Implementation

The practical session involved using Docker commands to download an image, create a container and access a web server through a browser.

### Step 1 – Connect to the EC2 Instance

- Opened the AWS Management Console.
- Accessed the EC2 service.
- Selected the required running instance.
- Connected to the Linux environment through the terminal.

**Screenshots:**
<!-- Add your EC2 connection screenshots here -->

### Step 2 – Check Docker Availability

Executed the following commands:

```bash
docker --version
docker info
```

- Checked the installed Docker version.
- Viewed information about the Docker Engine.
- Confirmed that the Docker environment was available.

**Screenshots:**
<!-- Add your Docker verification screenshots here -->

### Step 3 – Download the Nginx Image

```bash
docker pull nginx
```

- Requested the Nginx image from the registry.
- Docker downloaded the required image layers.
- Waited for the download to complete.

**Screenshot:**
<!-- Add your image download screenshot here -->

### Step 4 – Verify the Downloaded Image

```bash
docker images
```

- Displayed the locally available Docker images.
- Located the downloaded Nginx image.
- Checked its repository name, tag and size.

**Screenshot:**
<!-- Add your Docker images screenshot here -->

### Step 5 – Start an Nginx Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

- Created a container using the Nginx image.
- Assigned the name `my-nginx`.
- Started the container in detached mode.
- Connected host port 8080 to container port 80.

**Screenshot:**
<!-- Add your container creation screenshot here -->

### Step 6 – Check the Container Status

```bash
docker ps
```

- Displayed the active containers.
- Checked whether the Nginx container was running.
- Verified the port mapping information.

**Screenshot:**
<!-- Add your Docker ps screenshot here -->

### Step 7 – Open the Web Server

Opened Google Chrome and entered:

```text
http://localhost:8080
```

The Nginx welcome page was displayed when the container and port mapping were working correctly.

**Screenshot:**
<!-- Add your Nginx browser screenshot here -->

### Step 8 – Inspect Container Logs

```bash
docker logs my-nginx
```

- Viewed the output generated by the container.
- Checked the container logs for information about its execution.

**Screenshot:**
<!-- Add your container logs screenshot here -->

### Step 9 – Enter the Container Environment

```bash
docker exec -it my-nginx sh
```

- Opened an interactive shell inside the running container.
- Accessed the container environment.
- Used `exit` to return to the original terminal.

**Screenshot:**
<!-- Add your container terminal screenshot here -->

### Step 10 – Stop the Container

```bash
docker stop my-nginx
```

- Stopped the running Nginx container.
- Checked that the container was no longer active.

**Screenshot:**
<!-- Add your container stop screenshot here -->

### Step 11 – Start the Existing Container

```bash
docker start my-nginx
```

- Started the previously stopped container.
- Reused the existing container instead of creating another one.

**Screenshot:**
<!-- Add your container start screenshot here -->

### Step 12 – Restart the Container

```bash
docker restart my-nginx
```

This command stopped and started the existing container again.

**Screenshot:**
<!-- Add your container restart screenshot here -->

### Step 13 – Remove the Container

```bash
docker stop my-nginx
docker rm my-nginx
```

- Stopped the container before removing it.
- Removed the container from Docker.
- Confirmed that it was no longer available as an existing container.

**Screenshot:**
<!-- Add your container removal screenshot here -->

### Step 14 – Remove the Downloaded Image

```bash
docker rmi nginx
```

- Removed the local Nginx image when it was no longer required.
- Completed the cleanup of the practical environment.

**Screenshot:**
<!-- Add your image removal screenshot here -->

## 15. Common Issues During Docker Execution

| Issue | Possible Solution |
|---|---|
| Docker daemon is unavailable | Start Docker Engine or Docker Desktop |
| Port is already in use | Select another available host port |
| Image cannot be downloaded | Check the image name and network connection |
| Container exits unexpectedly | Inspect the container status and logs |
| Docker command is not recognized | Check the installation and system PATH |

## 16. Summary

During this session, I explored the fundamentals of Docker and container-based application execution.

The main concepts covered included:

- Containerization and its advantages.
- Docker tools and architecture.
- Docker Engine and its components.
- Images and containers.
- Differences between Docker containers and virtual machines.
- Downloading images from a registry.
- Creating and managing containers.
- Mapping host ports to container ports.
- Monitoring container logs and status.
- Starting, stopping and removing containers.

## Conclusion

The Day 10 session introduced me to Docker and the basic concepts of containerization. I understood how Docker images are used to create containers and how the Docker Engine manages their execution. Through practical commands, I downloaded an Nginx image, launched a container, accessed the web server through a browser and performed different container management operations.

This session helped me understand how Docker provides a convenient way to package, run and manage applications in isolated environments.
