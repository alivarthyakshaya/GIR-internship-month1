#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 11 – Creating a Docker Image Using a Dockerfile

## 1. Overview

A Dockerfile is a configuration file containing instructions that Docker follows to create an image. It defines the environment required by an application, including the base image, project files, dependencies, build commands, and startup instructions.

Using a Dockerfile makes the image creation process repeatable and reduces the need for manually configuring application environments.

## 2. Important Dockerfile Commands

The following instructions are useful when preparing a Dockerfile:

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image. |
| `LABEL` | Adds information or metadata to the image. |
| `WORKDIR` | Sets the working directory inside the image. |
| `COPY` | Transfers project files into the image. |
| `RUN` | Executes commands while building the image. |
| `EXPOSE` | Documents the port used by the application. |
| `CMD` | Provides a default command for container startup. |
| `ENTRYPOINT` | Defines the main application command executed when the container starts. |

## 3. Creating an Image

Docker uses the `docker build` command to read a Dockerfile and generate an image.

**General syntax:**

```bash
docker build -t image-name:tag .
```

Here:
- `docker build` starts the image-building process.
- `-t` assigns a name and version tag.
- `.` indicates that the current directory is used as the build context.

## 4. Practical Work

### Step 1: Establishing an EC2 Connection

Started by opening the AWS EC2 instance details and preparing the private key required for SSH access.

<img width="1877" height="982" alt="Screenshot 2026-12-18 115511" src="https://github.com/user-attachments/assets/174b9bb4-4f8f-43f9-a72f-83e27a3859f2" />

#

<img width="1338" height="642" alt="Screenshot 2026-12-19 092431" src="https://github.com/user-attachments/assets/36de7ff0-4d8e-4353-a135-f90495012fc3" />


### Step 2: Opening the Project Directory

Connected to the Ubuntu EC2 instance through Git Bash using the PEM key. After the connection was established, moved into the application project directory to work with its files.

<img width="887" height="1090" alt="Screenshot 2026-12-19 095936" src="https://github.com/user-attachments/assets/56b9ff68-df2f-4c59-997f-9b1c25e38d29" />


### Step 3: Finding a Suitable Maven Image

Visited Docker Hub and searched for Maven images. Compared the available tags to identify an image containing the tools needed to build the Java application.

<img width="1866" height="1020" alt="Screenshot 2026-12-19 094027" src="https://github.com/user-attachments/assets/ebbf42bf-a408-43c7-a452-3184bdac4b11" />


### Step 4: Choosing the Base Image

Selected the following Maven image tag:

```text
maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

This image provides a Maven and Java 25 environment based on Alpine Linux. It was selected as the starting point for building the application image.

<img width="1481" height="1007" alt="Screenshot 2026-12-19 094219" src="https://github.com/user-attachments/assets/3fc90b7d-3b5f-446e-b68f-b6c830a9f783" />


### Step 5: Creating a Separate Dockerfile

To retain the previous Dockerfile, renamed it before creating a new file. Used Nano to open the new Dockerfile for editing.

```bash
mv Dockerfile Dockerfile-ORJF
nano Dockerfile
```

The new file was used to define the build and execution instructions for the workshop application.

<img width="580" height="102" alt="image" src="https://github.com/user-attachments/assets/7fb9b9ca-a8d0-4709-8dfc-f6aef845abf9" />

### Step 6: Defining the Image Configuration

Entered the following instructions into the Dockerfile:

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Alivarthy Akshaya"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

**Purpose of each instruction:**

- `FROM` – Provides the Maven and Java environment required for the build.
- `LABEL` – Adds maintainer information to the image.
- `WORKDIR` – Sets `/App` as the working directory.
- `COPY` – Copies the application project into the image.
- `RUN mvn clean package` – Cleans the previous build output and packages the application into a JAR file.
- `RUN cp target/workshop-app.jar /App` – Places the generated JAR file in the application directory.
- `EXPOSE 8081` – Documents the port on which the application listens inside the container.
- `ENTRYPOINT` – Launches the Spring Boot application using the Java command.

<img width="1912" height="1133" alt="Screenshot 2026-12-19 095025" src="https://github.com/user-attachments/assets/07db769a-399f-4e78-8555-8fcb43018d66" />


### Step 7: Checking the Dockerfile

After entering the instructions, saved the file and displayed its contents in the terminal to confirm that the configuration was written correctly.

```bash
cat Dockerfile
```

### Step 8: Generating the Docker Image

Executed the build command from the project directory to create an image named `workshop` with the tag `v2`.

```bash
docker build -t workshop:v2 .
```

Docker processed the instructions in the Dockerfile, prepared the application build, and generated the custom image.

<img width="745" height="241" alt="image" src="https://github.com/user-attachments/assets/23d48f2d-64c6-4e4d-84bb-83885e5e4440" />

#

<img width="1260" height="638" alt="Screenshot 2026-12-19 100037" src="https://github.com/user-attachments/assets/b89743c2-9141-4c88-a2f6-7fe765fc987e" />


### Step 9: Starting the Application Container

Once the image was created, used the Docker run command to launch the application from the newly built image.

```bash
docker run workshop:v2
```

The application started inside the container using the startup command defined in the Dockerfile.

<img width="756" height="32" alt="Screenshot 2026-12-19 100121" src="https://github.com/user-attachments/assets/83bbeed4-9da4-43d4-bc87-69b483c4cb11" />


### Step 10: Opening the Workshop Registration Portal

Accessed the running application through a web browser using the appropriate EC2 public IP address and mapped application port.

The workshop registration page appeared in the browser, confirming that the application was accessible from the container.

<img width="1897" height="1052" alt="Screenshot 2026-12-19 100132" src="https://github.com/user-attachments/assets/0e2057de-4aec-4c46-ba61-1cd9c862b078" />


### Step 11: Entering the Running Container

Used `docker exec` to open an interactive shell inside the running container. This provided access to the container's internal environment for inspection.

```bash
docker exec -it <container_id> /bin/bash
```

Replace `<container_id>` with the actual ID of the running container.

<img width="1445" height="412" alt="Screenshot 2026-12-19 100145" src="https://github.com/user-attachments/assets/6ba5ef34-3653-4efc-bc0f-5252cdc2ead2" />


## 5. Commands Used

| Command | Description |
|---|---|
| `mv` | Renames the existing Dockerfile. |
| `nano Dockerfile` | Opens the Dockerfile for editing. |
| `cat Dockerfile` | Displays the file contents. |
| `docker build -t workshop:v2 .` | Builds the custom image. |
| `docker run workshop:v2` | Starts a container from the image. |
| `docker exec -it <container_id> /bin/bash` | Opens an interactive shell inside the container. |

## 6. Conclusion

This session covered the process of preparing a Dockerfile and using it to build a custom image for a Spring Boot application. The practical exercise included selecting a Maven base image, configuring Dockerfile instructions, building the image, launching the application, accessing its registration portal, and inspecting the running container.

The exercise demonstrated how Dockerfiles simplify application packaging by defining the build environment and startup process in a reusable configuration file.
