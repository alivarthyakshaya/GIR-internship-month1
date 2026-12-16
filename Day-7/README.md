#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 8 – Spring Boot Application Deployment on EC2

## 1. Application Deployment

Application deployment is the process of making an application available on a server so that users can access it.

In this practical, a Java-based Spring Boot application is deployed on an AWS EC2 instance.

### Important Technologies

| Technology | Description |
|---|---|
| Java | Programming language and runtime used by the application |
| Spring Boot | Framework for developing Java applications |
| Maven | Tool used to build projects and manage dependencies |
| JAR | Package containing the application files |
| EC2 | AWS service that provides virtual servers |
| SSH | Used to connect securely to a remote server |
| SCP | Used to transfer files securely |
| Security Group | Controls network traffic to and from EC2 |

## 2. Spring Boot Deployment Workflow

The deployment process involves the following steps:

1. Prepare the Spring Boot project.
2. Build the project using Maven.
3. Generate the executable JAR file.
4. Launch an EC2 instance.
5. Install a compatible Java runtime.
6. Transfer the JAR file to EC2.
7. Run the application.
8. Access the application through a browser.

## 3. Understanding Application Ports

A port is a communication endpoint through which an application receives network requests.

Spring Boot commonly uses port `8080` by default.

The port can be configured in `application.properties`:

```properties
server.port=8080
```

The same port must be allowed in the EC2 security group's inbound rules to access the application externally.

## 4. Build the Spring Boot Application

Open Git Bash or a terminal and navigate to the project directory:

```bash
cd path/to/spring-boot-demo
```

Check the installed versions:

```bash
java -version
mvn -version
```

Build the application:

```bash
mvn clean package
```

If the project contains Maven Wrapper, use:

```bash
./mvnw clean package
```

**Command explanation:**
- `clean` removes previous build files.
- `package` compiles and packages the application.

After successful execution, the JAR file will be generated inside the `target` folder.

```bash
ls -lh target/*.jar
```

## 5. Launch an EC2 Instance

Follow these steps in the AWS Management Console:

1. Open the EC2 dashboard.
2. Select **Launch Instances**.
3. Enter an instance name, such as `spring-boot-demo`.
4. Select Ubuntu Server.
5. Choose an appropriate instance type.
6. Select or create a key pair.
7. Configure the network settings.
8. Launch the instance.
9. Wait until the instance is running.

### Security Group Inbound Rules

| Type | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote terminal access |
| Custom TCP | 8080 | Access the Spring Boot application |

SSH access should preferably be restricted to your own IP address. The application port should be opened only to the required sources.

## 6. Connect to EC2 Using SSH

SSH (Secure Shell) provides a secure connection to the remote EC2 server.

Open Git Bash and navigate to the folder containing your `.pem` file:

```bash
cd ~/Downloads
```

Change the key permissions:

```bash
chmod 400 aws.pem
```

Connect to the Ubuntu instance:

```bash
ssh -i aws.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace the placeholder with the public IPv4 address of your instance.

## 7. Install Java on EC2

Java is required to execute the Spring Boot JAR file.

Update the package information:

```bash
sudo apt update
```

Check whether Java is installed:

```bash
java -version
```

If Java is not installed, install the required version. For example, for Java 17:

```bash
sudo apt install -y openjdk-17-jre
```

Verify the installation:

```bash
java -version
```

The installed Java version must be compatible with the application.

## 8. Transfer the JAR File Using SCP

SCP (Secure Copy Protocol) is used to securely transfer files from the local computer to the EC2 instance.

Open a new Git Bash terminal on your local computer and execute:

```bash
scp -i aws.pem target/<application-name>.jar ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

This transfers the generated JAR file to the EC2 user's home directory.

To verify the transferred file, run the following command on EC2:

```bash
ls -lh ~/*.jar
```

## 9. Run the Spring Boot Application

Execute the JAR file on the EC2 instance:

```bash
java -jar ~/<application-name>.jar
```

The terminal displays the application startup messages.

Once the application starts successfully, it listens on the configured port.

### Running the Application in the Background

For a temporary demonstration, use:

```bash
nohup java -jar ~/<application-name>.jar > app.log 2>&1 &
```

To view the logs:

```bash
tail -f app.log
```

To check the running Java process:

```bash
ps -ef | grep '[j]ava'
```

## 10. Test the Deployed Application

Open a browser on your local computer and enter:

```text
http://<EC2-PUBLIC-IP>:8080/
```

Replace the IP address and port with the actual values used by your application.

If deployment is successful, the browser displays the response returned by the Spring Boot application.

### Common Issues During Deployment

| Problem | Possible Check |
|---|---|
| SSH connection failure | Check the key file, IP address and security group |
| Java not found | Verify Java installation |
| JAR file not found | Check the file location and filename |
| Application fails to start | Check Java compatibility and application logs |
| Browser cannot access application | Check the application port and inbound rules |

Useful troubleshooting commands:

```bash
java -version
ps -ef | grep '[j]ava'
sudo ss -lntp
```

## 11. Practical Implementation

### Step 1: Launch an EC2 Instance

- Opened the AWS EC2 dashboard.
- Selected an appropriate Ubuntu instance.
- Configured the required security group rules.

### Step 2: Establish SSH Connection

- Opened Git Bash.
- Changed the permissions of the `.pem` key file.
- Connected to the EC2 instance using SSH.

### Step 3: Configure Java

- Updated the Ubuntu package information.
- Checked the installed Java version.
- Installed the required Java runtime.

### Step 4: Build and Transfer the Application

- Built the Spring Boot project using Maven.
- Generated the executable JAR file.
- Transferred the JAR file to EC2 using SCP.
- Verified the transferred file.

### Step 5: Execute the Application

- Ran the JAR file using the `java -jar` command.
- Checked the startup messages in the terminal.
- Verified that the application was running.

### Step 6: Test the Application

- Opened the EC2 public IP address with the application port.
- Checked the application response in the browser.
- Verified the deployment.

## 12. Important Commands

| Command | Purpose |
|---|---|
| `java -version` | Checks Java version |
| `mvn -version` | Checks Maven version |
| `mvn clean package` | Builds the application |
| `ls -lh target/*.jar` | Lists generated JAR files |
| `chmod 400 aws.pem` | Changes key permissions |
| `ssh -i aws.pem ubuntu@IP` | Connects to EC2 |
| `scp -i aws.pem file.jar ubuntu@IP:/home/ubuntu/` | Transfers the JAR |
| `java -jar application.jar` | Runs the application |
| `tail -f app.log` | Displays application logs |

## 13. Conclusion

In this session, I understood the process of deploying a Spring Boot application on an AWS EC2 instance. I learned how to build an application using Maven, generate an executable JAR file, configure an EC2 environment and install a compatible Java runtime.

I also practised connecting to the server using SSH, transferring application files through SCP and executing the application on EC2. Finally, I tested the deployed application through a browser and understood the importance of security group rules and application ports.
