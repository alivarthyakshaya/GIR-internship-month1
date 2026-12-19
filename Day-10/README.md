#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 10 – Working with Docker Images and Containers

## Session Overview

This session introduced Docker and its role in application deployment. The practical focused on understanding Docker components, creating images, launching containers, and accessing a web application through port mapping.

The session also demonstrated how to stop containers, remove images, rebuild images, and verify application availability.

## 1. Fundamentals of Docker

Docker is an open-source containerization platform that allows developers to package and execute applications in isolated environments.

It combines application code, dependencies, libraries, and configuration into a portable unit. This makes it easier to run an application across different systems without repeatedly configuring the environment.

### Why Docker is useful

- Provides consistent application environments.
- Reduces differences between development and deployment systems.
- Makes applications easier to package and distribute.
- Supports lightweight application deployment.
- Allows multiple applications to run in isolated containers.

## 2. Understanding Docker Architecture

Docker uses different components to process user commands and manage containers.

### Main components

**Docker Client**

The client is the interface through which users interact with Docker. Commands such as `docker run` and `docker build` are entered through the client.

**Docker Daemon**

The daemon runs in the background and manages Docker images, containers, networks, and other resources.

**Docker REST API**

The API provides a communication interface between the Docker client and daemon.

## 3. Images and Containers

Docker images and containers are closely related, but they serve different purposes.

### Docker Image

An image is a packaged template containing the files and requirements needed to run an application. It is used as the foundation for creating containers.

### Docker Container

A container is an instance created from an image. It provides an isolated runtime environment in which the application executes.

### Comparison

| Docker Image | Docker Container |
|---|---|
| Acts as a template for an application. | Acts as an instance of an image. |
| Contains application files and dependencies. | Executes the application. |
| Used to create containers. | Created and started using Docker commands. |
| Can be reused to create multiple containers. | Has its own runtime state. |

## 4. Docker Run and Port Mapping

### Running a container

The `docker run` command creates and starts a container from a specified image.

For example:

```bash
docker run hello-world
```

If the image is not available locally, Docker attempts to download it before running the container.

### Connecting container ports to host ports

An application running inside a container may not be directly accessible from the host machine. Port mapping allows external requests to reach the application.

**General syntax:**

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE_NAME
```

The `-p` option connects the specified host port to the application port inside the container.

## 5. Practical Exercise – Building and Running a Docker Application

The practical involved working with the `workshop-app` project and deploying its Docker image as a container.

<img width="1330" height="686" alt="image" src="https://github.com/user-attachments/assets/eff677dc-e9a3-4219-96c9-7c3d2603059d" />

#

<img width="1338" height="642" alt="image" src="https://github.com/user-attachments/assets/801cfcca-e76c-4b38-b0cc-36aed3384b94" />


### Step 1: Inspect the Dockerfile and verify Docker

The Dockerfile was displayed to check the instructions used for building the application image.

The `hello-world` image was also executed to verify that Docker was functioning correctly.

```bash
cat Dockerfile
docker run hello-world
```

<img width="873" height="1107" alt="Screenshot 2026-12-18 115400" src="https://github.com/user-attachments/assets/bf14b30e-46e9-484b-94d2-03d10f0dd5d0" />


### Step 2: Generate the application image

The Docker image was created using the project files in the current directory.

```bash
docker build -t workshop-app:version1 .
```

**Command explanation:**

- `docker build` starts the image creation process.
- `-t` assigns a name and version tag.
- `workshop-app` is the image name.
- `version1` identifies the image version.
- `.` specifies the current directory as the build context.

<img width="1341" height="577" alt="Screenshot 2026-12-18 115422" src="https://github.com/user-attachments/assets/a1f96a96-22a8-4bfe-9c3a-2e14fd154481" />


### Step 3: Start a container from the image

After building the image, the `docker run` command was used to start a container.

```bash
docker run workshop-app:version1
```

This starts the application using the specified image.

<img width="1278" height="440" alt="Screenshot 2026-12-18 114457" src="https://github.com/user-attachments/assets/4edc0713-9d0c-4454-aa09-a555e66d6d58" />


### Step 4: Stop the container and remove the image

The running containers were checked before stopping the required container.

```bash
docker ps
```

Stop the container using its ID:

```bash
docker stop <container_id>
```

The image was then removed:

```bash
docker rmi workshop-app:version1
```

To check the available containers and images:

```bash
docker ps -a
docker images
```

These commands help verify the container status and the locally available images.

### Step 5: Build the image again

The image was created again using the same name and tag.

```bash
docker build -t workshop-app:version1 .
```

Verify the image:

```bash
docker images
```

This displays the newly available image in the local Docker image list.

<img width="715" height="185" alt="Screenshot 2026-12-18 115450" src="https://github.com/user-attachments/assets/aaa94095-1ea0-4b88-8a51-7ff0074b33de" />

### Step 6: Launch a named container with port mapping

The application was started in detached mode and assigned the container name `workshop`.

```bash
docker run --name workshop -p <host_port>:<container_port> -d workshop-app:version1
```

**Explanation of the options:**

| Option | Description |
|---|---|
| `--name workshop` | Assigns a name to the container. |
| `-p` | Maps the host port to the container port. |
| `-d` | Runs the container in the background. |
| `workshop-app:version1` | Specifies the image used to create the container. |

The actual host and container port values should be the ones configured for the application during the practical.

<img width="1912" height="522" alt="Screenshot 2026-12-18 115501" src="https://github.com/user-attachments/assets/f7e5ff52-9c10-460b-a129-3193fc826c85" />



### Step 7: Verify the application in a browser

After starting the container, the mapped host port was used to open the workshop registration application in a browser.

The registration portal appeared successfully, indicating that the application was accessible while the container was running.

<img width="1335" height="685" alt="image" src="https://github.com/user-attachments/assets/46174330-e8f8-44e2-bc21-77a1c09ab27f" />

#

<img width="1866" height="1010" alt="Screenshot 2026-12-18 115804" src="https://github.com/user-attachments/assets/09f0a85d-069e-4b8e-8841-2cbf861dacbd" />


# 

<img width="1897" height="1061" alt="Screenshot 2026-12-18 121937" src="https://github.com/user-attachments/assets/73a7c457-b9de-4265-ba37-a59fe25083ea" />


### Step 8: Stop the application container

After checking the application, the container was stopped using its assigned name.

```bash
docker stop workshop
```

This stops the running container and makes the application unavailable through that container.

<img width="1861" height="265" alt="Screenshot 2026-12-18 122046" src="https://github.com/user-attachments/assets/4cf25072-0255-4571-8791-efe13c331178" />

### Step 9: Confirm that the application is no longer available

The browser was refreshed after stopping the container.

The registration portal was no longer accessible through the mapped port. This demonstrated the relationship between the container's running state and application availability.

<img width="1906" height="1012" alt="Screenshot 2026-12-18 122055" src="https://github.com/user-attachments/assets/bb8b4421-7702-4f1e-a007-ecdf88c39fac" />


## 6. Important Docker Commands

The following commands were used during the practical:

| Command | Purpose |
|---|---|
| `cat Dockerfile` | Displays Dockerfile contents. |
| `docker run hello-world` | Verifies Docker functionality. |
| `docker build -t workshop-app:version1 .` | Builds a Docker image. |
| `docker run workshop-app:version1` | Starts a container from the image. |
| `docker ps` | Displays running containers. |
| `docker stop CONTAINER_ID` | Stops a container. |
| `docker rmi workshop-app:version1` | Removes the specified image. |
| `docker ps -a` | Displays all containers. |
| `docker images` | Lists available images. |

## 7. Practical Workflow Summary

The following sequence represents the main image and container operations demonstrated during the session.

```bash
# Inspect Dockerfile
cat Dockerfile

# Verify Docker installation
docker run hello-world

# Build the application image
docker build -t workshop-app:version1 .

# Run the image
docker run workshop-app:version1

# Check running containers
docker ps

# Stop the container
docker stop <container_id>

# Remove the image
docker rmi workshop-app:version1

# Check container and image lists
docker ps -a
docker images

# Build the image again
docker build -t workshop-app:version1 .

# Run a named container with port mapping
docker run --name workshop -p <host_port>:<container_port> -d workshop-app:version1

# Stop the named container
docker stop workshop
```

## 8. Conclusion

This session provided an introduction to Docker and its use in application deployment. I explored Docker architecture, understood the differences between images and containers, and practised building and running an application image.

The practical also covered container lifecycle management, image removal, port mapping, and browser-based application verification. Observing the application become unavailable after stopping its container helped demonstrate how Docker controls the execution of deployed applications.
