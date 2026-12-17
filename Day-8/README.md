#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 8 – Deploying a Spring Boot Application on AWS EC2

## 1. Session Overview

This session focused on deploying a Java-based Spring Boot application on an AWS EC2 virtual machine.

The practical involved creating a cloud server, connecting to it through Git Bash, preparing the application environment, building the project with Maven and running the generated JAR file. Finally, the application was accessed and tested through a web browser.

## 2. Tools and Technologies

| Technology | Purpose |
|---|---|
| AWS EC2 | Provides the cloud environment to host the application |
| Spring Boot | Framework used to develop the Java application |
| Java | Runtime environment for executing the application |
| Maven | Handles project dependencies and builds the application |
| Git Bash | Provides terminal access to the EC2 instance |
| Google Chrome | Used to access and test the deployed application |

## 3. Deployment Procedure

### Activity 1 – Creating an EC2 Instance

The first step was to create a virtual machine that would host the Spring Boot application.

1. Logged in to the AWS Management Console.
2. Opened the EC2 service.
3. Selected the **Launch Instance** option.
4. Provided a name for the instance and selected the required Amazon Machine Image.
5. Chose the instance type as instructed during the session.
6. Configured the key pair and network settings.
7. Reviewed the selected configuration and launched the instance.
8. Checked the EC2 dashboard to confirm that the instance was running.

<img width="1303" height="557" alt="image" src="https://github.com/user-attachments/assets/faad21f2-d45d-48aa-9174-79f69ee24e10" />

#

<img width="1292" height="547" alt="image" src="https://github.com/user-attachments/assets/958d743e-6426-4612-bc52-ee585d6a2b2a" />

#

<img width="1288" height="523" alt="image" src="https://github.com/user-attachments/assets/33febf20-f010-4618-91e1-69540116622d" />


### Activity 2 – Establishing an SSH Connection

After launching the instance, I connected to the remote EC2 server using Git Bash.

1. Opened Git Bash on the local computer.
2. Changed the directory to the location containing the EC2 `.pem` key file.
3. Used the SSH command with the private key and public IP address.
4. Accepted the host confirmation if prompted.
5. Verified that the remote Ubuntu terminal was accessible.

Example SSH command:

```bash
ssh -i "aws.pem" ubuntu@<EC2-PUBLIC-IP>
```

<img width="1298" height="560" alt="image" src="https://github.com/user-attachments/assets/70cfc1ba-e93a-4b13-87f0-b90aea9d43f6" />


### Activity 3 – Opening the Application Directory

Once connected to the EC2 instance, I accessed the directory containing the Spring Boot project.

```bash
cd workshop_app/
```

This allowed me to work with the application files stored on the server.

<img width="712" height="633" alt="image" src="https://github.com/user-attachments/assets/775177bb-c947-44ba-8686-a899232a8d74" />


### Activity 4 – Setting Up Maven

Maven was required to build the Spring Boot project and manage its dependencies.

The following activities were performed:

1. Checked whether Maven was already available on the EC2 instance.
2. Installed Maven in the server environment.
3. Verified the installation by checking its version.

Command used for verification:

```bash
mvn -version
```

The version information confirmed that Maven was available in the environment.

<img width="1143" height="675" alt="image" src="https://github.com/user-attachments/assets/38346531-9cdf-4ccb-882b-be16a3582f43" />


### Activity 5 – Building the Spring Boot Project

After preparing the environment, I moved to the project directory and started the Maven build process.

1. Opened the Spring Boot application project folder.
2. Executed the Maven clean and package command.
3. Maven processed the required dependencies.
4. The project source files were compiled.
5. Checked the terminal output to confirm that the build completed successfully.

Command:

```bash
mvn clean package
```

The `BUILD SUCCESS` message indicated that the application was built without build errors.
<img width="932" height="673" alt="image" src="https://github.com/user-attachments/assets/47b76805-b3af-404a-aab2-e3b53cc476a7" />

### Activity 6 – Executing the Generated JAR File

Maven generated the executable JAR file inside the project's `target` directory.

The application was started using the following procedure:

1. Navigated to the generated `target` directory.
2. Located the `workshop-app.jar` file.
3. Executed the JAR file using Java.
4. Monitored the terminal for Spring Boot startup messages.
5. Confirmed that the embedded Tomcat server had started.

Commands:

```bash
cd target
java -jar workshop-app.jar
```

The application continued running in the terminal after successful startup.

<img width="1137" height="675" alt="image" src="https://github.com/user-attachments/assets/7c96929a-d814-4cfb-9004-f08b0898aa28" />

### Activity 7 – Updating EC2 Security Group Rules

To make the running application accessible through a browser, the EC2 security group's inbound rules had to be configured.

1. Returned to the AWS EC2 console.
2. Opened the Security Groups section.
3. Selected the security group attached to the running instance.
4. Navigated to the **Inbound Rules** tab.
5. Selected **Edit Inbound Rules**.
6. Added a custom TCP rule for the application's configured port.
7. Saved the changes.

This allowed incoming traffic through the selected application port. The source range should be restricted to the required users or network wherever possible.

<img width="1301" height="671" alt="image" src="https://github.com/user-attachments/assets/ec6b4d3e-5179-4ec2-83e5-56c0ee73da94" />

#

<img width="1290" height="557" alt="image" src="https://github.com/user-attachments/assets/7d909b38-ba70-4c54-9a36-6c100cbd7e94" />

#

<img width="1306" height="541" alt="image" src="https://github.com/user-attachments/assets/c36a671e-6621-42ea-a95d-02281f8a5f0c" />


### Activity 8 – Opening the Deployed Application

After configuring the inbound rule, I tested the application from the local browser.

1. Copied the public IPv4 address of the EC2 instance.

#

<img width="1301" height="552" alt="image" src="https://github.com/user-attachments/assets/19f26865-600a-4ded-abc3-cdbbb5aa69bf" />

#

<img width="1297" height="546" alt="image" src="https://github.com/user-attachments/assets/b0998e6e-61c5-4e70-a028-31bd1ba449d1" />

3. Opened Google Chrome.
4. Entered the public IP address along with the application's port.
5. Checked whether the registration page loaded successfully.

Address format:

```text
http://<EC2-PUBLIC-IP>:<PORT>
```

The Spring Boot registration application was accessible through the browser.

<img width="1266" height="647" alt="image" src="https://github.com/user-attachments/assets/313b7065-8ac1-4da4-a46e-b94b3c004e1c" />


### Activity 9 – Verifying the Course Registration Functionality

The final activity involved testing the application after deployment.

1. Opened the registration page in Chrome.
2. Entered the required course registration information.
3. Submitted the registration form.
4. Checked the EC2 terminal where the Spring Boot application was running.
5. Observed the registration message printed in the terminal.
6. Confirmed that the application received and processed the submitted request.

This test demonstrated that the deployed application was accessible and responding to user input.

<img width="1317" height="645" alt="image" src="https://github.com/user-attachments/assets/879cd810-2f6c-4885-bcc8-ccde603cab15" />

#

<img width="1306" height="228" alt="image" src="https://github.com/user-attachments/assets/c128ab70-70cf-43ef-9d8c-bd287ea3229e" />


## 4. Commands Used During the Session

| Command | Description |
|---|---|
| `cd workshop_app/` | Opens the application directory |
| `mvn -version` | Displays the installed Maven version |
| `mvn clean package` | Cleans and builds the project |
| `cd target` | Opens the generated build directory |
| `java -jar workshop-app.jar` | Executes the Spring Boot application |
| `ssh -i "aws.pem" ubuntu@<EC2-PUBLIC-IP>` | Connects to the EC2 instance |

## 5. Session Outcomes

By completing the practical activities, I gained experience in:

- Creating and managing an AWS EC2 instance.
- Establishing a remote connection using SSH.
- Working with application files on a cloud server.
- Installing and verifying Maven.
- Building a Spring Boot project and generating its JAR file.
- Running a Java application using the JAR file.
- Configuring inbound network access through an EC2 Security Group.
- Accessing the deployed application using a browser.
- Testing the course registration functionality and observing server-side output.

## Conclusion

The Day 8 practical demonstrated the process of deploying a Spring Boot application on an AWS EC2 instance. Starting from EC2 configuration and SSH access, I worked through Maven setup, project compilation and application execution. I also configured the required inbound network rule and tested the registration functionality through Chrome.

This session provided practical exposure to running a Java web application in a cloud environment and understanding the basic steps involved in application deployment.
