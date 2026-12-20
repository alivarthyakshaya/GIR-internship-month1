

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 13 – SonarQube for Static Code Analysis

## 1. Overview of SonarQube

SonarQube is a code quality and security analysis platform that examines source code to identify potential defects, security risks, and areas that need improvement.

It helps developers maintain reliable and maintainable applications by providing detailed reports about problems found in their code.

### Main Purposes

- Detect programming errors and potential bugs.
- Identify security weaknesses.
- Find code structures that are difficult to maintain.
- Monitor code quality through analysis reports.
- Encourage consistent coding practices.

## 2. Understanding Static Code Analysis

Static Code Analysis is a technique used to inspect source code without running the application. It examines the code against predefined rules to identify possible problems.

SonarQube performs this analysis and presents the results through a dashboard.

### Advantages

1. Finds potential issues before application deployment.
2. Helps developers locate problematic code.
3. Reduces the effort required for debugging.
4. Supports better coding practices.
5. Helps improve application security and maintainability.

## 3. Types of Issues Detected

SonarQube categorizes code quality problems into different types.

### Bugs

Bugs are defects that can cause an application to behave incorrectly or produce unexpected results.

### Code Smells

Code smells are indicators of code that may be poorly structured or unnecessarily complicated. They can make future modifications and maintenance more difficult.

### Vulnerabilities

Vulnerabilities are weaknesses in source code that could create security risks if exploited.

## 4. Quality Profiles and Quality Gates

### Quality Profiles

A Quality Profile contains a collection of coding rules that SonarQube applies when analysing a project.

Its purpose is to:
- Establish rules for source code inspection.
- Maintain consistent coding standards.
- Identify violations according to the selected rules.

### Quality Gates

A Quality Gate evaluates whether a project satisfies defined quality conditions.

It provides a status indicating whether the analysis results meet the configured requirements. This helps teams decide whether code is ready to move forward in the development process.

## 5. Docker-Based SonarQube Deployment

Docker makes it possible to run SonarQube inside a container instead of installing the application directly on the operating system.

The container provides an isolated runtime environment, while Docker commands are used to create, start, stop, and manage the SonarQube service.

In this practical, an AWS EC2 Ubuntu instance was used to host the SonarQube container.

## 6. Practical Implementation

### Step 1: Starting EC2 and Opening the Required Port

Started the AWS EC2 instance and accessed the security group associated with it.

Added an inbound security group rule for TCP port `9000`, which is the default web interface port used by SonarQube.

This configuration allows access to the SonarQube dashboard through the EC2 instance, subject to the security group's source restrictions.

<img width="1355" height="523" alt="image" src="https://github.com/user-attachments/assets/7cd39eb3-528a-4062-b270-c72ba18490d1" />

### Step 2: Locating the SonarQube Docker Image

Opened Docker Hub and searched for SonarQube. Navigated to the official image repository to examine the available image information and deployment instructions.

<img width="1212" height="322" alt="image" src="https://github.com/user-attachments/assets/6f588d44-d1e9-4a53-9560-9c9a3d5c69cd" />


### Step 3: Preparing the Configuration

Opened GitHub and referred to the SonarQube Docker configuration instructions available through the image documentation.

Used the configuration while preparing the project setup. During this process, a conflict was encountered with the existing Docker configuration.

<img width="1895" height="1105" alt="1" src="https://github.com/user-attachments/assets/f2112fcb-8164-4112-bb7d-635988790486" />

### Step 4: Handling the Existing Container Conflict

Worked on resolving the Docker configuration conflict by checking the existing container setup.

Used the required Docker commands to stop and remove the conflicting container before attempting to start the SonarQube service again.

Re-executed the configuration and examined the terminal output to check the execution status.


### Step 5: Opening the SonarQube Web Interface

After configuring the service, opened Google Chrome and entered the EC2 public IPv4 address with port `9000`.

```text
http://<EC2-PUBLIC-IP>:9000
```

Refreshed the browser and checked whether the SonarQube web interface was accessible.

<img width="1353" height="625" alt="image" src="https://github.com/user-attachments/assets/6cc99eb9-3eaa-4913-b143-937f565d769e" />


### Step 6: Signing In to the Dashboard

Opened the SonarQube login page and entered the initial administrator credentials.

The default credentials used during the initial login were:

- Username: `admin`
- Password: `admin`

Successfully accessed the dashboard.

**Security note:** Default credentials should be changed immediately after the first login.

<img width="1908" height="1027" alt="2" src="https://github.com/user-attachments/assets/81914436-6a39-4533-97cd-0307bf24d7aa" />


### Step 7: Updating the Administrator Password

After the initial login, SonarQube requested a password update.

Entered a new password and saved the changes. Once the password update was completed, proceeded to the main projects dashboard.

<img width="1368" height="642" alt="image" src="https://github.com/user-attachments/assets/730c5a13-40f9-4bc5-a932-3ff8ff692e11" />

### Step 8: Executing the Required Commands

Continued with the practical by executing the required commands in the terminal for the SonarQube setup and code analysis activity.

Checked the command output to observe the execution results.

<img width="1900" height="1075" alt="5" src="https://github.com/user-attachments/assets/b31437e3-69f6-4623-a7cf-857020dccf9f" />


### Step 9: Examining the Analysis Results

Refreshed the SonarQube dashboard and navigated to the **Issues** section.

The analysis results displayed two issues detected in the project. Opened the section to inspect the reported problems.

<img width="1407" height="222" alt="6" src="https://github.com/user-attachments/assets/aa938197-2936-4e82-b7a7-328e474b467d" />


### Step 10: Inspecting Individual Issues

Opened the reported issues one at a time to understand the problem identified by SonarQube.

Examined the issue descriptions and recommendations to determine what changes were required in the source code.

<img width="1897" height="1055" alt="7" src="https://github.com/user-attachments/assets/8705ecb7-b843-414e-b496-8d1e2ba5987f" />


### Step 11: Correcting the Source Code

Used the file location provided in the issue details to identify the corresponding source file.

Opened the file using the Nano text editor, made the necessary correction, and saved the changes.

Repeated the same procedure for the remaining reported issues.

**Commands:**

```bash
nano <source-file-path>
```

<img width="1352" height="652" alt="image" src="https://github.com/user-attachments/assets/74040448-3df9-464c-91ca-e038b7c81708" />

#

<img width="1342" height="705" alt="image" src="https://github.com/user-attachments/assets/6044d168-8bfb-46a5-8126-fa14a9121abf" />


## 7. Key Commands and Configuration

| Command / Setting | Purpose |
|---|---|
| `docker ps` | Checks running Docker containers. |
| `docker ps -a` | Lists all containers, including stopped ones. |
| `docker stop <container_id>` | Stops a running container. |
| `docker rm <container_id>` | Removes a stopped container. |
| `docker run` | Creates and starts a container. |
| `nano <source-file-path>` | Opens a source file for editing. |
| TCP `9000` | Default SonarQube web interface port. |

## 8. Conclusion

This session introduced SonarQube and its role in analysing source code for quality and security problems. The practical involved preparing an AWS EC2 instance, configuring the required network port, deploying SonarQube through Docker, accessing its web dashboard, and completing the initial administrator setup.

The session also covered examining the Issues section, understanding the reported code problems, and editing source files to correct identified issues. Overall, the exercise demonstrated how static code analysis can support better software quality, security, and maintainability.

