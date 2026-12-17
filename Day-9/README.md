#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 9 – Apache Maven: Build Automation and Project Management

## 1. Introduction

Apache Maven is a build automation and project management tool primarily used for Java applications. It simplifies the development process by managing project dependencies, compiling source code, executing tests and packaging applications.

Maven uses a configuration file called `pom.xml` to manage project information and build instructions. It helps developers perform different development tasks through simple terminal commands.

## 2. Importance of Apache Maven

Maven is commonly used in Java development for the following purposes:

- Automating the application build process.
- Managing external libraries and project dependencies.
- Compiling Java source files.
- Running automated test cases.
- Creating JAR and WAR packages.
- Maintaining consistent project configurations.
- Managing different versions of project libraries.

## 3. Maven Architecture

Maven works with multiple components to manage and build a project.

### Major Components

**1. Project Object Model (POM)**

The `pom.xml` file stores project details, dependencies and build configurations.

**2. Local Repository**

Stores downloaded libraries, plugins and locally installed project artifacts on the system.

**3. Central Repository**

A shared online repository that contains commonly used Java libraries and Maven dependencies.

**4. Remote Repository**

An additional repository that can be configured to obtain or publish project artifacts.

**5. Build Plugins**

Plugins perform specific operations such as compiling source code, executing tests and generating application packages.

## 4. Understanding the Maven Project Structure

A standard Maven project follows a predefined directory structure.

```text
workshop-app/
│
├── pom.xml
│
└── src/
    ├── main/
    │   ├── java/
    │   └── resources/
    │
    └── test/
        ├── java/
        └── resources/
```

| File / Directory | Purpose |
|---|---|
| `pom.xml` | Contains project configuration and dependencies |
| `src/main/java` | Stores application source code |
| `src/main/resources` | Contains application resources and configuration |
| `src/test/java` | Contains test programs |
| `src/test/resources` | Stores resources required for testing |
| `target/` | Stores generated build files and packages |

## 5. Project Object Model – pom.xml

The Project Object Model is the main configuration file used by Maven.

It is written in XML format and provides the information required to manage and build the application.

### Important Elements

- **GroupId:** Identifies the organization or project group.
- **ArtifactId:** Specifies the name of the project.
- **Version:** Represents the current project version.
- **Packaging:** Specifies the output format, such as JAR or WAR.
- **Dependencies:** Lists the external libraries required by the application.

Example:

```xml
<groupId>com.example</groupId>
<artifactId>workshop-app</artifactId>
<version>1.0.0</version>
<packaging>jar</packaging>
```

## 6. Maven Dependencies

Dependencies are external libraries required by a Java project.

Instead of downloading and adding library files manually, developers specify the required dependencies inside `pom.xml`.

Maven reads this information and downloads the necessary libraries from its configured repositories.

For example, a project may require libraries for testing, database connectivity or web application development.

## 7. Maven Artifacts

An artifact is a file generated or managed during the Maven build process.

Some commonly used artifact types are:

| Artifact | Description |
|---|---|
| JAR | Packages Java classes and resources into a single archive |
| WAR | Packages a Java web application |
| EAR | Packages enterprise Java applications |
| POM | Contains Maven project configuration information |

The generated artifact is generally stored inside the `target` directory.

## 8. Maven Build Lifecycle

Maven follows a predefined sequence of build phases. Each phase performs a particular operation during the development process.

### Important Maven Phases

| Phase | Function |
|---|---|
| `validate` | Checks the project configuration |
| `compile` | Compiles the Java source code |
| `test` | Executes the available test cases |
| `package` | Creates the application package |
| `verify` | Performs additional checks on the package |
| `install` | Stores the generated artifact in the local repository |
| `deploy` | Publishes the artifact to a remote repository |

### Common Maven Commands

```bash
mvn clean
mvn validate
mvn compile
mvn test
mvn package
mvn verify
mvn install
mvn deploy
```

**Note:** Maven executes the earlier required phases when a later phase is requested. For example, `mvn package` also performs validation, compilation and testing before packaging.

The `clean` command belongs to a separate lifecycle and removes previously generated build output.

## 9. Practical Implementation on AWS EC2

The practical session involved connecting to an EC2 instance and executing different Maven commands on a Spring Boot application.

### Step 1 – Connect to the EC2 Instance

- Opened the AWS EC2 console.
- Selected the running EC2 instance.
- Connected to the instance using the terminal.
- Accessed the remote Linux environment.

<img width="1600" height="900" alt="1" src="https://github.com/user-attachments/assets/fe9dad22-4fc2-4261-8996-32a26fb20d47" />

#

<img width="1600" height="900" alt="2" src="https://github.com/user-attachments/assets/117d26f8-f26e-4f3f-a775-1fd564ab168a" />

### Step 2 – Open the Workshop Application

Entered the application directory using:

```bash
cd workshop-app
```

This directory contained the Maven project files required for the practical.

<img width="1322" height="972" alt="3" src="https://github.com/user-attachments/assets/ebc9ecfa-5408-4c77-9c73-50b54528c148" />


### Step 3 – Execute the Clean Command

```bash
mvn clean
```

- Removed previously generated build files.
- Cleared the existing `target` directory.
- Prepared the project for a fresh build.
- Checked the terminal for the `BUILD SUCCESS` message.

<img width="1215" height="391" alt="4" src="https://github.com/user-attachments/assets/14208d0e-c57f-4e51-a894-e00231efd55e" />


### Step 4 – Validate the Project

```bash
mvn validate
```

- Checked the project configuration.
- Verified that the required project information was available.
- Observed the build result in the terminal.

<img width="1600" height="900" alt="5" src="https://github.com/user-attachments/assets/bcb060d8-257b-46cf-bbd6-ae0cd6bed4bc" />


### Step 5 – Compile the Application

```bash
mvn compile
```

- Started the Java compilation process.
- Maven processed the application source files.
- Checked the compilation output.
- Confirmed successful completion.

<img width="1600" height="900" alt="6" src="https://github.com/user-attachments/assets/690df76c-4b92-4292-8dd5-8e446ec9a91f" />


### Step 6 – Execute Test Cases

```bash
mvn test
```

- Executed the test cases configured in the project.
- Observed approximately 11 tests during the session.
- Checked the test execution results.
- Verified the `BUILD SUCCESS` message.

<img width="1600" height="900" alt="6" src="https://github.com/user-attachments/assets/ba689abc-afa8-470c-a23b-f0e06c6c82de" />

#

<img width="1600" height="900" alt="7" src="https://github.com/user-attachments/assets/a1a232c0-b9bd-43ec-a309-faec93517e80" />

### Step 7 – Package the Project

```bash
mvn package
```

- Packaged the compiled application.
- Generated the application JAR file.
- Checked the build output.
- Confirmed that the packaging process completed successfully.

<img width="1600" height="900" alt="8" src="https://github.com/user-attachments/assets/03b327ad-1469-4b5a-a449-c326b0e1ae9d" />

#

<img width="1600" height="900" alt="9" src="https://github.com/user-attachments/assets/c6e1de9b-7268-4a17-850b-eb97d04ffb8f" />

### Step 8 – Verify the Build

```bash
mvn verify
```

- Executed the verification phase.
- Performed the configured checks on the generated package.
- Observed the final build status.

<img width="1600" height="900" alt="10" src="https://github.com/user-attachments/assets/a22756f3-0407-4b3d-a5dd-dc6b77e3588a" />

#

<img width="1600" height="900" alt="11" src="https://github.com/user-attachments/assets/e0963cab-ad70-45a1-9791-31e216a1dba0" />


### Step 9 – Open the Target Directory

After completing the build operations, navigated to the directory containing the generated application files.

```bash
cd target
```

The generated application JAR file was available as:

```text
workshop-app.jar
```

<img width="1600" height="255" alt="12" src="https://github.com/user-attachments/assets/001a273c-95ba-4c63-8bb7-57761a821fb8" />


### Step 10 – Run the Application in the Background

Started the Spring Boot application using the following command:

```bash
nohup java -jar workshop-app.jar > app.log &
```

**Explanation of the command:**

- `nohup` – Allows the process to continue running after the terminal session closes.
- `java -jar` – Executes the Java application.
- `workshop-app.jar` – Specifies the application JAR file.
- `> app.log` – Redirects the application output to a log file.
- `&` – Runs the application in the background.

After execution, the terminal displayed the process information.

<img width="1600" height="900" alt="13" src="https://github.com/user-attachments/assets/188fffa6-7c66-4c46-a493-bf989ae52709" />


### Step 11 – Access the Application Through a Browser

- Opened the EC2 instance details in AWS.
- Copied its public IPv4 address.
- Launched Google Chrome.
- Entered the public IP address along with the application's configured port.
- Verified that the registration portal was accessible.

Address format:

```text
http://<EC2-PUBLIC-IP>:<PORT>
```

<img width="1600" height="900" alt="14" src="https://github.com/user-attachments/assets/943f421e-c7e0-4583-b925-5c5abf5c962e" />


### Step 12 – Monitor Background Jobs and Logs

Used the following commands to inspect the running application:

```bash
jobs
cat app.log
tail app.log
```

| Command | Purpose |
|---|---|
| `jobs` | Displays background jobs in the current shell |
| `cat app.log` | Displays the application log file |
| `tail app.log` | Shows the last few lines of the log file |

These commands helped check the background execution and application output.

<img width="1600" height="900" alt="15" src="https://github.com/user-attachments/assets/056732f9-c6a1-4e5e-81f7-55957aa47f1a" />


### Step 13 – Inspect Running Processes

```bash
ps
```

- Displayed the processes running in the terminal environment.
- Observed the Bash and Java processes.
- Identified the application process.

<img width="1600" height="900" alt="15" src="https://github.com/user-attachments/assets/7395c79a-c801-4234-924f-de483b77d148" />


### Step 14 – Stop the Background Application

First, checked the available background jobs:

```bash
jobs
```

Then stopped the application using:

```bash
kill %1
```

This command sent a termination signal to background job number 1.


### Step 15 – Confirm Application Termination

- Checked the terminal after executing the termination command.
- Verified that the background job had stopped.
- Confirmed that the application server was no longer running.

<img width="1571" height="333" alt="16" src="https://github.com/user-attachments/assets/a17b2ee8-2cd2-4a8d-a015-99b7c66a160d" />


## 10. Commands Reference

| Command | Usage |
|---|---|
| `mvn -version` | Checks Maven installation |
| `mvn clean` | Removes generated build files |
| `mvn validate` | Validates project configuration |
| `mvn compile` | Compiles Java source files |
| `mvn test` | Runs project test cases |
| `mvn package` | Generates the application package |
| `mvn verify` | Performs build verification |
| `mvn install` | Installs the artifact locally |
| `mvn deploy` | Publishes the artifact to a remote repository |
| `cd target` | Opens the build output directory |
| `java -jar workshop-app.jar` | Runs the generated application |
| `jobs` | Lists background jobs |
| `ps` | Displays running processes |
| `kill %1` | Stops background job number 1 |

## 11. Conclusion

The Day 9 session provided practical knowledge of Apache Maven and its role in Java application development. I explored the Maven architecture, project configuration, dependencies, artifacts and build lifecycle. I also practised commands such as clean, validate, compile, test, package and verify on an application hosted on AWS EC2.

Additionally, I learned how to execute a generated JAR file in the background, access the application through its public IP address, inspect application logs and manage running processes. This practical helped me understand how Maven supports the build and execution of Java applications.
