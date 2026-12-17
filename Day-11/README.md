#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 11 – Dockerfile: Building and Deploying a Spring Boot Application

## Session Overview

This session focused on creating a Dockerfile for a Java Spring Boot application and using it to build a custom Docker image. The application was packaged with Maven and deployed inside a Docker container on an AWS EC2 Ubuntu instance.

The practical demonstrated how Dockerfile instructions automate application setup and how a container can be created from the resulting image.

## Objectives of the Session

- Understand the purpose of a Dockerfile.
- Identify the differences between Docker images and containers.
- Learn commonly used Dockerfile instructions.
- Create a Dockerfile for a Spring Boot application.
- Build a custom Docker image.
- Run a Java application inside a Docker container.
- Understand container port mapping and application access.
- Verify and manage Docker images and containers.

## 1. Understanding Dockerfile-Based Deployment

A Dockerfile is a text file containing instructions that Docker follows to create an image.

It describes the base environment, application files, build commands and startup command required to run an application.

Instead of manually configuring the application environment every time, developers can define these steps once in a Dockerfile and reuse the resulting image.

### Benefits of using a Dockerfile

- **Automation:** Reduces repeated manual configuration.
- **Consistency:** Helps maintain the same application environment across machines.
- **Portability:** Makes it easier to run an application in different environments.
- **Simplified deployment:** Packages the application and its runtime requirements.
- **Reproducibility:** Allows the image to be rebuilt using defined instructions.

## 2. How Images and Containers Work Together

Docker follows a sequence in which an image is created first and then used to start a container.

| Docker Image | Docker Container |
|---|---|
| A packaged template containing application requirements. | An instance created from a Docker image. |
| Created using `docker build`. | Created and started using `docker run`. |
| Listed using `docker images`. | Running containers are displayed using `docker ps`. |
| Acts as the foundation for containers. | Provides an environment in which the application runs. |

### Deployment workflow

1. Prepare the Spring Boot project.
2. Create the Dockerfile.
3. Specify the required Java and Maven environment.
4. Build the application and generate its JAR file.
5. Create a Docker image.
6. Start a container from the image.
7. Map the application port.
8. Verify the application and container status.

## 3. Environment and Technologies

The following tools were used or discussed during the practical:

| Technology | Purpose |
|---|---|
| AWS EC2 | Provides the cloud virtual machine. |
| Ubuntu | Operating system on the EC2 instance. |
| SSH | Establishes a secure remote connection. |
| Java | Programming language and application runtime. |
| Spring Boot | Framework used for the Java application. |
| Maven | Builds and packages the application. |
| Docker | Builds images and manages containers. |
| Dockerfile | Defines the image creation instructions. |
| Nano | Terminal editor used to create or modify the Dockerfile. |

## 4. Preparing the Application on EC2

### 4.1 Establish an SSH connection

Connect to the Ubuntu EC2 instance from the local terminal using the private key.

```bash
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the public IPv4 address of your instance. Use the actual filename of your private key.

**Command details:**

- `chmod 400 Aws.pem` restricts access to the private key.
- `ssh` establishes a secure connection.
- `ubuntu` is the login username.
- The public IP identifies the EC2 instance.

### 4.2 Locate the Spring Boot project

Move into the application directory and list its contents.

```bash
cd workshop_app
ls
```

The project directory contained files and folders similar to the following:

```text
Dockerfile
Dockerfile-bad
Dockerfile-org
README.md
pom.xml
src/
target/
```

Some important project components:

- `pom.xml` – Contains Maven configuration and dependencies.
- `src/` – Stores the Java source code and application resources.
- `target/` – Contains generated build files.
- `Dockerfile` – Contains instructions for building the Docker image.

### 4.3 Preserve and edit the Dockerfile

The existing Dockerfile was renamed to keep a separate copy.

```bash
mv Dockerfile Dockerfile-org
```

Create or open a new Dockerfile using Nano:

```bash
nano Dockerfile
```

To view the file contents directly in the terminal:

```bash
cat Dockerfile
```

## 5. Creating the Dockerfile

Before writing the Dockerfile, the practical referred to the official Maven image available on Docker Hub.

The selected image tag was:

```text
maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

The tag identifies a Maven image based on Eclipse Temurin Java 25 and Alpine Linux. The exact tag must be available in the image registry for the build to succeed.

### Dockerfile used in the practical

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Radhika"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

### Explanation of Dockerfile instructions

**1. FROM – Select the base image**

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

- Specifies the starting image for the custom image.
- Provides the Maven and Java environment required for the build.
- Other Dockerfile instructions are applied on top of this image.

**2. LABEL – Add image information**

```dockerfile
LABEL maintainer="Radhika"
```

- Adds metadata to the image.
- Identifies the maintainer.
- Helps organize and identify Docker images.

**3. WORKDIR – Set the working directory**

```dockerfile
WORKDIR /App
```

- Sets `/App` as the working directory inside the image.
- Subsequent instructions use this directory unless another location is specified.

**4. COPY – Transfer project files**

```dockerfile
COPY . .
```

- Copies files from the build context into the image.
- The first dot represents the source directory.
- The second dot represents the destination working directory.

**5. RUN – Build the application**

```dockerfile
RUN mvn clean package
```

- Executes Maven during image construction.
- `clean` removes previous build output.
- `package` builds and packages the application.

**6. RUN – Copy the generated JAR**

```dockerfile
RUN cp target/workshop-app.jar /App
```

- Copies the generated JAR file into `/App`.
- The filename must match the artifact generated by Maven.

**7. EXPOSE – Specify the application port**

```dockerfile
EXPOSE 8081
```

- Documents the port used by the application inside the container.
- Does not automatically publish the port to the host machine.
- Port publishing is configured when starting the container.

**8. ENTRYPOINT – Start the application**

```dockerfile
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

- Defines the main command executed when the container starts.
- `java` starts the Java runtime.
- `-jar` instructs Java to execute the JAR file.
- `workshop-app.jar` is the application package.

### Saving the Dockerfile in Nano

After entering the instructions:

1. Press `Ctrl + O` to save the file.
2. Press `Enter` to confirm the filename.
3. Press `Ctrl + X` to exit Nano.

Verify the saved content:

```bash
cat Dockerfile
```

## 6. Building the Custom Docker Image

The Dockerfile contains a Maven build instruction:

```bash
mvn clean package
```

This command cleans previous build output and packages the Spring Boot application.

The practical output showed:

```text
BUILD SUCCESS
```

The generated application artifact was:

```text
/app/target/workshop-app.jar
```

### Create the Docker image

Execute the following command from the directory containing the Dockerfile:

```bash
docker build -t workshop-app:v2 .
```

**Understanding the command:**

| Command part | Description |
|---|---|
| `docker build` | Starts the image-building process. |
| `-t` | Assigns a name and tag. |
| `workshop-app` | Name of the image. |
| `v2` | Version tag. |
| `.` | Specifies the current directory as the build context. |

**Common error during image creation**

An error occurred when the build command was entered without the final dot.

```text
docker: 'docker build' requires 1 argument
```

The corrected command is:

```bash
docker build -t workshop-app:v2 .
```

The final dot is important because it tells Docker which directory to use as the build context.

After processing the Dockerfile instructions, Docker should display a successful image creation message similar to:

```text
Successfully built <image-id>
Successfully tagged workshop-app:v2
```

### Verify the generated image

```bash
docker images
```

This command displays the Docker images available locally.

The practical output included entries such as:

```text
eclipse-temurin:21-jre-alpine
hello-world:latest
maven:4.0.0-rc-7-eclipse-temurin-25-alpine
workshop-app:v1
workshop-app:v2
```

The newly created image was:

```text
workshop-app:v2
```

## 7. Starting the Spring Boot Application

After creating the image, a container can be started from it.

### Option A: Run the container in the foreground

```bash
docker run workshop-app:v2
```

This command starts the application and displays its logs directly in the terminal.

The practical output showed messages similar to:

```text
:: Spring Boot :: (v3.5.16)

Tomcat started on port 8081 (http)

Started WorkshopApplication
```

These messages indicate that the Spring Boot application started inside the container.

Press `Ctrl + C` to stop the foreground process.

**Note:** This command does not publish the application's port to the EC2 host. It is useful for checking application startup, but browser access requires port mapping.

### Option B: Run the container in the background

For accessing the application through a browser, use:

```bash
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2
```

| Option | Purpose |
|---|---|
| `-d` | Runs the container in detached mode. |
| `--name workshop-app` | Assigns a name to the container. |
| `-p 8081:8081` | Maps the host port to the container port. |
| `workshop-app:v2` | Specifies the image used to create the container. |

### Understanding port mapping

Docker uses the following format:

```text
-p HOST_PORT:CONTAINER_PORT
```

In this practical:

- Host port: `8081`
- Container port: `8081`

This mapping allows requests received on the EC2 host port to reach the application inside the container.

## 8. Checking Container Status and Application Logs

After starting the container, verify whether it is running.

**List running containers:**

```bash
docker ps
```

**List all containers, including stopped ones:**

```bash
docker ps -a
```

**Display application logs:**

```bash
docker logs workshop-app
```

**Continuously monitor the logs:**

```bash
docker logs -f workshop-app
```

Press `Ctrl + C` to stop viewing the continuous logs. This does not stop the detached container.

## 9. Accessing the Application

Once the container is running with port mapping, the application can be accessed using the EC2 public IP address.

Open the following address in a browser:

```text
http://<EC2-PUBLIC-IP>:8081
```

Replace the placeholder with the actual public IPv4 address of the EC2 instance.

### EC2 Security Group configuration

For external browser access, the EC2 security group must allow inbound TCP traffic on port `8081`.

The required rule is:

| Setting | Value |
|---|---|
| Type | Custom TCP |
| Protocol | TCP |
| Port range | 8081 |
| Source | Your public IP address for restricted testing |

The application must also be listening on the mapped container port.

## 10. Exploring the Container Environment

Docker provides a command to open a shell inside a running container.

First, identify the running container:

```bash
docker ps
```

Then execute:

```bash
docker exec -it workshop-app /bin/sh
```

Once inside the container, use basic Linux commands to inspect the files:

```bash
ls
ls -a
ls -la
```

The practical demonstrated files such as:

```text
Dockerfile
Dockerfile-bad
Dockerfile-org
README.md
pom.xml
src/
target/
workshop-app.jar
```

To leave the container shell:

```bash
exit
```

The selected Alpine-based environment generally provides `/bin/sh`, even when Bash is not installed.

## 11. Managing and Removing Docker Resources

After testing the application, Docker provides commands to stop and remove containers.

**Stop the running container:**

```bash
docker stop workshop-app
```

**Remove the stopped container:**

```bash
docker rm workshop-app
```

**Check the available containers:**

```bash
docker ps -a
```

**Remove the custom image:**

```bash
docker rmi workshop-app:v2
```

The image can be removed after its dependent containers have been removed.

Only execute removal commands when you intend to delete those resources.

## 12. Practical Screenshot Record

Add your own screenshots under the `screenshots` folder in the Day-11 directory.

### 1. EC2 connection and project directory

![EC2 connection and project directory](screenshots/01-ec2-connection-and-project-directory.jpg)

### 2. Dockerfile creation and editing

![Dockerfile editing](screenshots/02-dockerfile-creation-and-editing.jpg)

### 3. Dockerfile instructions

![Dockerfile instructions](screenshots/03-dockerfile-instructions.jpg)

### 4. Maven build output

![Maven build output](screenshots/04-maven-build-output.jpg)

### 5. Docker image build

![Docker image build](screenshots/05-docker-image-build.jpg)

### 6. Available Docker images

![Docker images](screenshots/06-docker-images-list.jpg)

### 7. Spring Boot application startup

![Spring Boot startup](screenshots/07-spring-boot-container-startup.jpg)

### 8. Container status and logs

![Container status and logs](screenshots/08-container-status-and-logs.jpg)

### 9. Container inspection

![Container inspection](screenshots/09-container-inspection.jpg)

## 13. Command Reference

The following commands summarize the major operations performed during the practical.

```bash
# Connect to EC2
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>

# Navigate to the application
cd workshop_app
ls

# Rename and edit Dockerfile
mv Dockerfile Dockerfile-org
nano Dockerfile
cat Dockerfile

# Build the custom image
docker build -t workshop-app:v2 .

# Display available images
docker images

# Run the application in the foreground
docker run workshop-app:v2

# Run the application in detached mode with port mapping
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2

# Verify container status
docker ps
docker ps -a

# View application logs
docker logs workshop-app

# Enter the container
docker exec -it workshop-app /bin/sh

# Exit the container shell
exit

# Stop and remove the container
docker stop workshop-app
docker rm workshop-app
```

**Important:** The foreground and detached commands are alternative ways of starting the application. Do not run both using the same container name at the same time. Stop the existing container before starting another one with that name.

## 14. Conclusion

The session demonstrated how Dockerfiles simplify the process of preparing and deploying Java applications. I understood the purpose of important Dockerfile instructions, created a custom image for a Spring Boot application using Maven, and explored how containers are started, inspected and managed.

The practical also demonstrated how Docker can be used with AWS EC2 to run an application in an isolated container environment.
