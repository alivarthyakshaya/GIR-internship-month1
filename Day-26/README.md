**Name:** Alivarthy Akshaya  
**ID:** STU-00057  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Nexus Repository Manager

# Day 26 – Nexus Repository Manager

## 1. Introduction

Nexus Repository Manager is a repository management tool used to store, organize, and manage software packages and build artifacts in a centralized location. It helps developers maintain application dependencies and share generated build files across different projects.

During software development, applications depend on several external libraries and packages. Managing these dependencies separately can become difficult, especially when multiple developers or projects use the same components. Nexus provides a common platform where these artifacts can be stored and accessed whenever required.

It can be integrated with tools such as Maven, Jenkins, and Docker to support software development and CI/CD workflows.

## 2. What is Nexus Repository Manager?

Nexus Repository Manager is a repository management solution developed by Sonatype. It provides a central location for storing and distributing software components such as JAR files, WAR files, Docker images, and other application packages.

It allows development teams to upload their own application artifacts and download dependencies from external repositories. It also maintains different versions of packages, making it easier to manage and reuse them.

Nexus supports multiple repository formats and provides access control, repository configuration, and artifact management features.

## 3. Types of Repositories in Nexus

Nexus mainly supports three types of repositories:

- **Hosted Repository:** Used to store internally developed packages and application artifacts. These repositories are useful for maintaining project builds and release versions.
- **Proxy Repository:** Acts as an intermediate repository between the local environment and an external repository. It downloads and caches required packages, reducing repeated downloads.
- **Group Repository:** Combines multiple repositories under a single repository URL. It provides a common access point for retrieving packages from different repositories.

## 4. Advantages of Nexus Repository Manager

- **Centralized Storage:** Stores application packages and build artifacts in a single location.
- **Dependency Management:** Helps manage project dependencies and different versions of software components.
- **Caching:** Stores previously downloaded packages and reduces repeated downloads from external repositories.
- **Multiple Formats:** Supports different package formats such as Maven, Docker, and npm.
- **CI/CD Integration:** Can be integrated with Jenkins and other automation tools.
- **Artifact Reusability:** Allows stored artifacts to be reused across multiple projects.
- **Version Management:** Maintains different versions of application packages for easier tracking and deployment.

# 5. Practical Implementation

## Step 1: Updating Packages and Installing Java

The first step involves preparing the Ubuntu EC2 instance for Nexus Repository Manager installation. The package list is updated to retrieve the latest package information from the configured repositories.

Java is required to run Nexus Repository Manager, so the required Java Development Kit versions are installed using the Ubuntu package manager.

The following command updates the package information:

```bash
sudo apt update
```

The Java installation can be performed using the appropriate JDK package:

```bash
sudo apt install openjdk-<version>-jdk -y
```

The version placeholder should match the Java version used in the environment. Installing the required JDK provides the Java runtime and development tools needed by the application.

![Screenshot 1](https://github.com/user-attachments/assets/aba54158-811a-44b4-ab61-7ffbb9cc848b)

## Step 2: Verifying Java and Downloading Nexus

After installing Java, the installed version is checked to confirm that the Java environment is available.

```bash
java -version
```

The working directory is then changed to `/opt`. This directory is commonly used to store additional application software and manually installed packages in Linux systems.

```bash
cd /opt
```

The Nexus Repository Manager installation package is downloaded using the `wget` command. The downloaded archive contains the files required to install and configure the Nexus application.

```bash
wget <Nexus-download-URL>
```

Once the download is completed, the package is available in the `/opt` directory for extraction and further configuration.

![Screenshot 2](https://github.com/user-attachments/assets/a7b516ca-92bc-4adb-a7b0-d87c6caffc77)

## Step 3: Extracting and Preparing the Nexus Directory

The downloaded Nexus archive is extracted to obtain the application files. The `ls` command is used to display the available files and directories in the current location.

```bash
ls
```

The archive is extracted using the `tar` command:

```bash
tar -xvzf <downloaded-Nexus-archive>.tar.gz
```

After extraction, the Nexus installation directory is identified. The directory is renamed to `nexus` to make it easier to access and manage.

```bash
mv <extracted-Nexus-directory> nexus
```

A separate system user is created to run the Nexus application. Using a dedicated user helps separate application processes from the root user and provides better permission management.

The user details can be checked using:

```bash
getent passwd nexus
```

This verifies whether the Nexus system user has been created successfully.

![Screenshot 3](https://github.com/user-attachments/assets/aecd5f15-ff58-4f9a-a8dc-52fd2ffbe5c1)

## Step 4: Configuring Nexus Ownership and Service

After preparing the Nexus directory, the required ownership permissions are assigned to the Nexus user. This allows the application to access its installation and data directories without permission-related issues.

The ownership can be configured using the following command:

```bash
sudo chown -R nexus:nexus /opt/nexus
```

The `nexus.rc` configuration file is opened using the Nano editor to specify the user under which the Nexus application should run.

```bash
sudo nano /opt/nexus/bin/nexus.rc
```

The following setting is used in the configuration file:

```bash
run_as_user="nexus"
```

The systemd service configuration is reloaded so that the updated service settings are recognized by the system.

```bash
sudo systemctl daemon-reload
```

The Nexus service is enabled and started using the following commands:

```bash
sudo systemctl enable nexus
sudo systemctl start nexus
```

The service status is checked to verify whether Nexus is running properly.

```bash
sudo systemctl status nexus
```

A running service indicates that the Nexus application has started successfully and is ready for further configuration.

![Screenshot 4](https://github.com/user-attachments/assets/84abdba1-240d-4406-9538-26727658576a)

## EC2 Security Group and Application Configuration

## Step 5: Opening the EC2 Security Group

The EC2 instance security group is accessed through the AWS Management Console. A security group acts as a virtual firewall that controls incoming and outgoing network traffic for an EC2 instance.

The inbound rules section contains the configurations that determine which ports are accessible from outside the instance.

For accessing the Nexus application through a web browser, the required application ports must be allowed in the security group. The inbound rules section is opened to configure the necessary network access.

![Screenshot 5](https://github.com/user-attachments/assets/f26612d7-caab-4143-b09f-960e9bf0d089)

## Step 6: Adding Inbound Rules

The required inbound rules are added to the EC2 security group to allow incoming connections through the configured application ports.

The following ports are added:

- **Port 8083:** Added as part of the required application network configuration.
- **Port 8081:** Used for accessing the Nexus Repository Manager web interface.

The rules are saved after entering the required port and source details. These configurations allow the services to receive incoming requests through the specified ports.

Security group rules should be restricted to trusted IP addresses wherever possible instead of allowing unrestricted access.

![Screenshot 6](https://github.com/user-attachments/assets/78f9cebc-2d75-43ca-97b6-6afc3e085290)

## Step 7: Updating the Application Configuration

The `application.properties` file contains configuration settings used by the application. It is opened using the Nano text editor to update the application port according to the required network configuration.

```bash
nano application.properties
```

The required port configuration is updated in the file. The port setting determines the network port on which the application listens for incoming requests.

After making the necessary changes, the file is saved. Proper port configuration helps the application communicate through the expected network settings.

![Screenshot 7](https://github.com/user-attachments/assets/2e1c6488-cd1c-4a5b-b9a9-a182cda0d288)

## Step 8: Cloning the Workshop Application Repository

The workshop application source code is obtained from GitHub using the `git clone` command. Cloning creates a local copy of the repository so that the project files can be accessed and configured in the EC2 environment.

```bash
git clone https://github.com/alivarthyakshaya/workshop_app.git
```

The project directory is accessed using the `cd` command:

```bash
cd workshop_app
```

The `ls` command displays the available project files and folders.

```bash
ls
```

This helps verify that the repository has been downloaded and that the required application files are available. The application environment is checked after the configuration changes before proceeding with Nexus access and artifact deployment.

![Screenshot 8](https://github.com/user-attachments/assets/e89d984d-7bbc-4d44-bde9-8d7f13b98da0)

## Accessing Nexus Repository Manager

## Step 9: Opening the Nexus Login Page

After starting the Nexus service and configuring the required network access, the Nexus Repository Manager interface can be opened through a web browser.

The EC2 instance's public IP address is used along with port `8081` to access the application.

```text
http://<EC2-Public-IP>:8081
```

The Nexus login page appears with the authentication fields. The default administrator username is used for the initial login.

The login process provides access to the Nexus dashboard, where repository settings, stored artifacts, and administrative configurations can be managed.

![Screenshot 9](https://github.com/user-attachments/assets/bd116e2f-df6c-4114-9822-35fa99d7778f)

## Step 10: Retrieving the Administrator Password

During the initial installation, Nexus generates a temporary administrator password. This password is stored in the `admin.password` file inside the Nexus data directory.

The `cat` command is used to display the contents of the password file.

```bash
cat /opt/sonatype-work/nexus3/admin.password
```

The generated password is used on the Nexus login page to authenticate the administrator account.

This initial password is required to complete the first-time login and access the Nexus application.

![Screenshot 10](https://github.com/user-attachments/assets/346f3be1-8319-48a5-a0a3-5213e63b0ad0)

## Step 11: Completing the Initial Login

The administrator username and generated password are entered on the Nexus login page to access the application.

After successful authentication, the initial setup process is completed. The Nexus dashboard becomes available and provides access to different repository management features.

The dashboard includes options for browsing repositories, creating new repositories, managing stored components, and configuring application settings.

This interface acts as the central management area for handling software artifacts and repository operations.

![Screenshot 11](https://github.com/user-attachments/assets/31a9336b-6652-451a-9569-7b30976d4b3d)

## Creating a Repository and Deploying Artifacts

## Step 12: Updating the Maven Repository Configuration

Maven is a build automation and dependency management tool used for Java-based projects. It can communicate with Nexus to upload application artifacts and retrieve dependencies from configured repositories.

The project configuration file is opened using the Nano editor to add the required Nexus repository configuration.

```bash
nano pom.xml
```

The repository details are added to the project configuration so that Maven can identify the destination for deploying the generated artifacts.

The configuration connects the Maven project with the Nexus Repository Manager and specifies the repository information required during deployment.

After updating the configuration, the file is saved. This allows Maven to use the configured repository when the deployment command is executed.

![Screenshot 12](https://github.com/user-attachments/assets/2b12ae4b-6489-4b1a-ac5f-741c92a46bc9)

## Step 13: Deploying Artifacts Using Maven

Once the Maven repository configuration is completed, the deployment process is started from the project directory.

The following Maven command is executed:

```bash
mvn clean deploy -DskipITs
```

The command contains three important parts:

- **clean:** Removes previously generated build files from the target directory before starting a new build.
- **deploy:** Builds the project, packages the application, and uploads the generated artifacts to the configured remote repository.
- **-DskipITs:** Skips the integration tests during the Maven build process.

During execution, Maven performs the required build operations and communicates with the Nexus repository using the configured deployment settings.

The build output displays the different Maven phases and their execution status. A successful deployment indicates that the generated application artifacts have been uploaded to the configured Nexus repository.

The terminal output is checked to verify that the Maven deployment process has completed successfully.

![Screenshot 13](https://github.com/user-attachments/assets/bd102313-d8a6-4b3f-b70d-fb9b1fa1dd0b)

![Screenshot 14](https://github.com/user-attachments/assets/2c1468b4-6186-4012-8d44-ea55c498971e)

## Step 14: Verifying the Deployed Artifacts

After the Maven deployment process is completed, the Nexus Repository Manager dashboard is accessed through the browser.

The **Repository Browser** section is opened to view the available repositories and their stored components.

The **Maven Releases** repository is selected to verify the artifacts uploaded through the Maven deployment process.

The deployed release files are displayed inside the repository. Their presence confirms that the Maven project artifacts have been successfully published and are available in Nexus.

This verification helps ensure that the connection between Maven and Nexus is working correctly and that the repository can store the generated application packages.

![Screenshot 15](https://github.com/user-attachments/assets/5f873258-3bae-416d-a595-a1d508faeda5)

# 6. Conclusion

Nexus Repository Manager provides a centralized platform for storing, managing, and distributing software artifacts. It helps development teams maintain application packages and dependencies in an organized manner.

The implementation covers setting up Nexus Repository Manager on an Ubuntu EC2 instance, configuring the required permissions and service, allowing network access through security group rules, and accessing the Nexus dashboard.

The integration with Maven demonstrates how application artifacts can be built and deployed to a remote repository. The deployed artifacts can then be viewed and managed through the Nexus Repository Browser.

This implementation provides an understanding of artifact management and its importance in software development and CI/CD workflows.
