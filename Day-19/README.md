

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies
#### Topic: Jenkins Installation, Configuration and Setup

# Day 19 – Jenkins Installation & Setup

## 1. Introduction

Jenkins is an open-source automation server used to automate repetitive tasks in the software development lifecycle. It helps developers build, test and deploy applications through automated workflows.

Before using Jenkins for CI/CD activities, it is necessary to install Jenkins, configure its initial settings and prepare an environment where automation jobs can be executed.

Jenkins provides a web-based interface through which users can manage jobs, install plugins, monitor builds and configure automation processes.

## 2. Jenkins Installation Requirements

Jenkins requires a suitable runtime environment and system resources to operate.

The basic requirements include:

- A supported operating system such as Windows, Linux or macOS.
- A compatible Java runtime environment.
- Sufficient memory and storage.
- A web browser to access the Jenkins dashboard.
- An internet connection for downloading Jenkins and its plugins.

Jenkins can be installed on a local machine, a virtual machine or a cloud-based server such as AWS EC2.

## 3. Java Runtime Environment in Jenkins

Jenkins is a Java-based application. Therefore, it requires a compatible Java runtime to start and operate.

Java provides the environment in which the Jenkins server executes. The Java version must be compatible with the installed Jenkins release.

### Importance of Java in Jenkins

- Provides the runtime environment required by Jenkins.
- Allows Jenkins to execute its core application.
- Supports the operation of Jenkins plugins.
- Helps maintain compatibility with the Jenkins server.

The Java runtime used to operate Jenkins is separate from the Java version that may be required to build an individual application.

## 4. Jenkins Installation

Jenkins can be installed through different methods depending on the operating system and the requirements of the organization.

### Local Installation

Jenkins can be installed directly on a personal computer or laptop. This is useful for learning Jenkins and understanding basic automation concepts.

### Server-Based Installation

Jenkins can be installed on a dedicated server or virtual machine. This allows multiple users to access a centralized automation environment.

### Cloud-Based Installation

Jenkins can also be hosted on cloud platforms such as AWS. Cloud hosting allows teams to access the automation server remotely and allocate resources according to their requirements.

Regardless of the installation method, Jenkins requires a compatible Java runtime and appropriate system configuration.

## 5. Initial Jenkins Setup

After Jenkins is installed and started, an initial configuration process is required before the automation environment is ready for use.

The initial setup generally includes:

- Unlocking the Jenkins installation.
- Installing the required plugins.
- Creating an administrator account.
- Configuring the Jenkins URL.
- Accessing the Jenkins dashboard.

### Unlocking Jenkins

When Jenkins is started for the first time, it generates an initial administrator password.

This password is used to unlock the Jenkins setup wizard and prevent unauthorized users from completing the initial configuration.

### Installing Suggested Plugins

Jenkins provides a set of suggested plugins during the initial setup.

These plugins enable commonly used features and integrations required for basic Jenkins operations.

Additional plugins can be installed later depending on the tools and technologies used in the project.

### Administrator Account

An administrator account is created to manage the Jenkins environment.

The administrator can configure Jenkins, manage plugins, create jobs and control access to the automation server.

### Jenkins URL

The Jenkins URL is the address used to access the Jenkins server.

It is also used by certain integrations and notifications that require the server's address.

## 6. Jenkins Dashboard

The Jenkins dashboard is the main web-based interface through which users interact with the Jenkins server.

It provides a centralized view of jobs, build activities and server configuration.

The dashboard helps users monitor automation tasks without directly interacting with the underlying server for every operation.

### Main Components of the Jenkins Dashboard

- **New Item:** Used to create a new Jenkins job.
- **Build Queue:** Displays jobs waiting for an available executor.
- **Build Executor Status:** Shows the status of available execution resources.
- **Manage Jenkins:** Provides access to server configuration and administration.
- **Jobs:** Displays the automation jobs created in Jenkins.

The dashboard makes it easier to manage and monitor multiple automation activities from a single interface.

## 7. Jenkins Jobs

A Jenkins job is a configured automation task that Jenkins can execute.

Jobs define the activities that need to be performed when they are triggered. These activities may include building applications, running tests or executing a sequence of pipeline stages.

### Common Types of Jenkins Jobs

| Job Type | Description |
|---|---|
| Freestyle Project | A flexible job used to configure individual automation tasks. |
| Pipeline | A job that organizes multiple automation stages into a structured workflow. |
| Multibranch Pipeline | Automatically discovers and manages pipelines for different branches of a repository. |

### Job Execution

A Jenkins job can be triggered manually or automatically, depending on its configuration.

Once triggered, Jenkins schedules the job for execution and records the results.

The build history and console output help users understand whether the job completed successfully or encountered an error.

## 8. Jenkins Plugins

Plugins are additional software components that extend the functionality of Jenkins.

Jenkins provides core automation features, while plugins allow it to integrate with different development tools and services.

This makes Jenkins adaptable to different project requirements.

### Common Jenkins Plugins

| Plugin | Purpose |
|---|---|
| Git Plugin | Supports integration with Git repositories. |
| GitHub Plugin | Supports integration between Jenkins and GitHub. |
| Pipeline Plugin | Enables the creation and execution of pipelines. |
| Maven Integration Plugin | Supports Maven-based application build activities. |
| Docker Pipeline Plugin | Supports Docker operations within Jenkins pipelines. |
| SonarQube Scanner Plugin | Supports integration with SonarQube code analysis. |

### Importance of Plugins

- Extends the functionality of Jenkins.
- Supports integration with external tools.
- Helps automate different development activities.
- Allows Jenkins to support project-specific requirements.
- Reduces the need to develop custom integrations.

Plugins can be managed through the Jenkins administration interface.

## 9. Jenkins Configuration

Jenkins configuration involves managing the settings required for the automation server to operate according to project requirements.

The configuration determines how Jenkins manages jobs, connects with external tools and executes automation tasks.

### Global Tool Configuration

Global tool configuration allows Jenkins to maintain information about the tools required for builds.

These tools may include:

- Java
- Maven
- Git

Configuring tools centrally helps Jenkins jobs use the required software versions and environments.

### Job Configuration

Each Jenkins job has its own configuration that defines how the job should operate.

Job configuration may include:

- Source code repository details.
- Branch information.
- Build triggers.
- Build environment.
- Automation stages.

### Build Triggers

Build triggers determine when Jenkins should start executing a job.

A job may be triggered manually, according to a schedule or when a configured event occurs in a source code repository.

Automatic triggers help reduce the need to manually start every build.

## 10. Jenkins Pipeline

A Jenkins pipeline is a structured sequence of automated stages that work together to complete a software development workflow.

Instead of performing every activity separately, Jenkins can coordinate the required tasks within a single pipeline.

A pipeline may include application building, testing, code analysis and deployment.

The instructions for a pipeline can be maintained in a file called a Jenkinsfile, which is commonly stored alongside the application source code.

Using pipelines makes automation more organized, repeatable and easier to maintain.

## 11. Practical Implementation – Jenkins Installation on AWS EC2

In this practical session, Jenkins was installed on an AWS EC2 instance. After completing the initial configuration, a pipeline job was created and executed. The Pipeline Stage View plugin was then installed to visualize the execution of different pipeline stages.

### Step 1: Launch an EC2 Instance

- Open the AWS Management Console.
- Navigate to the EC2 service.
- Select **Launch instances**.

<img width="1880" height="947" alt="Screenshot 2026-12-24 203858" src="https://github.com/user-attachments/assets/5035c59e-c407-49f2-89fd-ac8039550142" />

#
 
- Enter `Jenkins-master` as the instance name.
- Select the Ubuntu operating system.

<img width="1227" height="912" alt="Screenshot 2026-12-24 203947" src="https://github.com/user-attachments/assets/4bc0ed81-6f94-4b8c-9651-0befa9453f16" />

#

- Choose the `m7i-flex.large` instance type.
- Select the required key pair for SSH connectivity.

<img width="1238" height="633" alt="Screenshot 2026-12-24 204153" src="https://github.com/user-attachments/assets/aecdf7e2-f338-4651-825e-a4304abb4ccc" />

#

- Configure the storage capacity as 80 GB.
- Review the instance configuration and launch the instance.

**Instance configuration:**

| Parameter | Value |
|---|---|
| Instance Name | Jenkins-master |
| Instance Type | m7i-flex.large |
| Operating System | Ubuntu |
| Storage | 80 GB |
| Jenkins Port | 8080 |

<img width="1912" height="995" alt="Screenshot 2026-12-24 204431" src="https://github.com/user-attachments/assets/b373fba7-8c95-4786-9cc0-1cf43449a5fe" />


### Step 2: Configure Network Settings

In the network settings, configure the required inbound rules for accessing the instance.

During the class, an HTTP rule was configured using port 80 and the custom source `0.0.0.0/0`.

Jenkins uses port 8080 by default, so browser access to Jenkins also requires connectivity on port 8080. Restrict administrative access to your own IP address rather than exposing it publicly.

<img width="1912" height="995" alt="Screenshot 2026-12-24 204431" src="https://github.com/user-attachments/assets/68303fa4-b09d-4a37-a2ef-8a6ee301a9e7" />


### Step 3: Connect to the EC2 Instance

Once the instance is running, copy its public IPv4 DNS from the EC2 dashboard.

Open Git Bash and connect to the instance using the SSH command.

```bash
ssh -i "aws.pem" ubuntu@<public-ipv4-dns>
```

<img width="1917" height="832" alt="Screenshot 2026-12-24 204852" src="https://github.com/user-attachments/assets/c0bd8def-b937-49f3-bc3b-c498b0435db6" />

#

<img width="1915" height="941" alt="Screenshot 2026-12-24 204906" src="https://github.com/user-attachments/assets/05b673e8-d576-4164-9b60-d4b7a870fcdf" />

Replace the key filename and public DNS with the values associated with the instance.

After successful connection, the terminal provides access to the Ubuntu server.

<img width="1687" height="890" alt="Screenshot 2026-12-24 205138" src="https://github.com/user-attachments/assets/0b73c009-d958-49a0-83e3-78ee41a362dc" />


### Step 4: Set the Hostname

The hostname identifies the server within the operating system.

Set the hostname to `JenkinsMaster` using the following command:

```bash
sudo hostnamectl set-hostname JenkinsMaster
```

Verify the hostname:

```bash
hostname
```

Using a recognizable hostname makes it easier to identify the Jenkins server when working with multiple instances.

<img width="1706" height="1020" alt="Screenshot 2026-12-24 205744" src="https://github.com/user-attachments/assets/b6b84523-c87e-471f-b3fa-72ef55f4ed94" />


### Step 5: Update the Package Repository

Before installing Java and Jenkins, update the available package information.

```bash
sudo apt update
```

This command refreshes the package index and helps the system identify available software versions.

<img width="1706" height="1020" alt="Screenshot 2026-12-24 205744" src="https://github.com/user-attachments/assets/eea5a457-bb8c-4179-8531-6391014462d6" />


### Step 6: Check the Java Version

Jenkins requires a compatible Java runtime to operate.

Check whether Java is already installed using:

```bash
java -version
```

If Java is not installed, install the required Java runtime.

The following command was used in the class:

```bash
sudo apt install openjdk-25-jre-headless
```

This requires an Ubuntu release or configured package repository that provides OpenJDK 25.

After installation, verify the Java version again.

```bash
java -version
```

Java 25 is supported by recent Jenkins releases. The headless runtime provides the components required to run Java applications without a graphical desktop environment.

<img width="1780" height="952" alt="Screenshot 2026-12-24 205807" src="https://github.com/user-attachments/assets/b08ab36e-cb62-4d17-b85d-16d509761527" />


### Step 7: Add the Jenkins Repository Key

To install Jenkins through the Ubuntu package manager, the Jenkins package repository must first be configured.

Download the Jenkins repository signing key using the following command:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

The signing key allows the package manager to verify packages provided by the Jenkins repository.

<img width="1865" height="1075" alt="Screenshot 2026-12-24 210643" src="https://github.com/user-attachments/assets/c969817f-dca8-4e11-9dff-d15662a0d3a2" />


### Step 8: Add the Jenkins Package Repository

After downloading the signing key, add the Jenkins Long-Term Support (LTS) repository to the system.

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```

This registers the Jenkins repository with the Ubuntu package manager.

Refresh the package index again so that the newly added repository is recognized.

```bash
sudo apt update
```

If Jenkins cannot be located during the first installation attempt, verify that the repository was added successfully and the package index has been updated.

<img width="1865" height="1075" alt="Screenshot 2026-12-24 210643" src="https://github.com/user-attachments/assets/ec31e5f9-8d0c-4ce8-a127-d3747932ffaf" />


### Step 9: Install Jenkins

Once Java and the Jenkins repository are available, install Jenkins using:

```bash
sudo apt install jenkins -y
```

The `-y` option automatically confirms the installation prompts.

After installation, check the Jenkins service status.

```bash
sudo systemctl status jenkins
```

The expected service status is:

```text
Active: active (running)
```

This indicates that the Jenkins service is running successfully.

<img width="1826" height="1065" alt="Screenshot 2026-12-24 211020" src="https://github.com/user-attachments/assets/e66ab0dd-c46c-4372-ad73-f64ee662af47" />

#

<img width="1901" height="812" alt="Screenshot 2026-12-24 211031" src="https://github.com/user-attachments/assets/d369a7d0-368d-4a04-ba5f-1fc7180ce292" />


### Step 10: Access Jenkins in the Browser

Return to the AWS EC2 dashboard and copy the public IPv4 address of the Jenkins instance.

<img width="1917" height="785" alt="Screenshot 2026-12-24 211409" src="https://github.com/user-attachments/assets/230bcb1b-112a-4a65-9e31-e12e86e23588" />

#

Open a new browser tab and enter the address using port 8080.

```text
http://<public-ipv4-address>:8080
```

The Jenkins **Unlock Jenkins** page appears when accessing a newly installed Jenkins server.

The page requests an initial administrator password to continue the setup process.

<img width="1908" height="1048" alt="Screenshot 2026-12-24 211430" src="https://github.com/user-attachments/assets/6cbad8d9-a609-4324-b908-ab40fd07cb24" />


### Step 11: Retrieve the Initial Administrator Password

The initial administrator password is stored in the Jenkins directory on the EC2 instance.

Return to the Git Bash terminal and navigate to the Jenkins directory.

```bash
cd /var/lib/jenkins
```

List the available files and directories.

```bash
ls
```

Navigate to the secrets directory.

```bash
cd secrets
```

List the files inside the directory.

```bash
sudo ls
```

Locate the file named `initialAdminPassword`.

Display the password using:

```bash
sudo cat initialAdminPassword
```

Alternatively, the password can be retrieved directly using:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the generated password and enter it on the Unlock Jenkins page.

<img width="1866" height="862" alt="Screenshot 2026-12-24 212114" src="https://github.com/user-attachments/assets/bf5fbcc1-1573-4a91-8da6-4ed240911e7d" />


### Step 12: Install Suggested Plugins

After unlocking Jenkins, the **Customize Jenkins** page appears.

Select **Install suggested plugins** to install the commonly required plugins for basic Jenkins functionality.

Jenkins begins downloading and installing the selected plugins.

Wait until the installation process is completed.

These plugins provide support for common automation activities and integrations.

<img width="1198" height="945" alt="Screenshot 2026-12-24 212540" src="https://github.com/user-attachments/assets/bc2eaf3d-8cb7-4707-a09c-f26ba530cfde" />

#

<img width="1236" height="967" alt="Screenshot 2026-12-24 212706" src="https://github.com/user-attachments/assets/7d5a105f-144d-4d79-86a1-3fb5df838a3d" />


### Step 13: Create the First Administrator User

After the suggested plugins are installed, Jenkins asks us to create the first administrator account.

Enter the required details:

- Username
- Password
- Confirm password
- Full name
- Email address

Select **Save and Continue**.

This account is used to access and manage the Jenkins server.

<img width="1230" height="952" alt="Screenshot 2026-12-24 212919" src="https://github.com/user-attachments/assets/ffe762b9-ca35-4640-a1c3-6c374e68f86a" />

#

<img width="1227" height="961" alt="Screenshot 2026-12-24 213020" src="https://github.com/user-attachments/assets/decc4fe9-446e-4392-87f5-8bc5695b1312" />


### Step 14: Configure the Jenkins Instance

The next page displays the instance configuration, including the Jenkins URL.

Verify the URL and select **Save and Finish**.

Once the configuration is completed, Jenkins displays the message:

**Jenkins is ready!**

Select **Start using Jenkins** to open the dashboard.

<img width="1237" height="965" alt="Screenshot 2026-12-24 213100" src="https://github.com/user-attachments/assets/e4e7743c-20e2-4c56-b25c-1fb9a5a890ce" />

#

<img width="1223" height="957" alt="Screenshot 2026-12-24 213108" src="https://github.com/user-attachments/assets/61dfe1dc-d86d-459d-8f48-3149d81e3af3" />

### Step 15: Open the Jenkins Dashboard

The Jenkins dashboard provides access to jobs, build history, server settings and other automation features.

From this dashboard, new jobs can be created and existing jobs can be managed.

<img width="1898" height="880" alt="Screenshot 2026-12-24 213347" src="https://github.com/user-attachments/assets/d63d22c8-81f6-410d-bc80-92d0083fcf76" />


### Step 16: Create a New Pipeline Job

To create a pipeline, select **New Item** from the Jenkins dashboard.

Enter the following job name:

```text
internship pipeline
```

Select **Pipeline** as the job type and click **OK**.

This creates a new pipeline job that can be configured with multiple automation stages.

<img width="822" height="883" alt="Screenshot 2026-12-24 213455" src="https://github.com/user-attachments/assets/85a85323-534e-47d7-a233-117338af740e" />


### Step 17: Configure the Pipeline Script

After creating the pipeline job, the configuration page appears.

Navigate to the **Pipeline** section and select the script option.

The pipeline script contains the instructions that Jenkins follows during execution.

<img width="1861" height="1032" alt="Screenshot 2026-12-24 214134" src="https://github.com/user-attachments/assets/a98d90d7-305a-4675-8e78-d060573b666b" />

The stages discussed in the session included:

- **Git Checkout:** Retrieves the application source code.
- **Build:** Builds the application.
- **Test:** Executes the required test cases.
- **Deploy:** Represents the application deployment stage.

The stages are organized within a pipeline script so that Jenkins can execute them in the defined order.

After entering the script, save the configuration.

<img width="1847" height="1003" alt="Screenshot 2026-12-24 214648" src="https://github.com/user-attachments/assets/2a689a70-4bf1-4192-9442-90026b96c0fa" />


### Step 18: Execute the Pipeline

Open the newly created `internship pipeline` job.

The job page displays available actions and build information.

Select **Build Now** to start executing the pipeline.

Jenkins begins processing the stages defined in the pipeline script.

<img width="1891" height="767" alt="Screenshot 2026-12-24 214924" src="https://github.com/user-attachments/assets/d6c2477e-30e9-4f6a-9257-6a20b0df7dc9" />


### Step 19: Verify the Build Status

After starting the build, check the build history.

Select the completed build to view its details.

The build status indicates whether the pipeline completed successfully or encountered an error.

A successful build indicates that the configured pipeline execution completed without a reported failure.

<img width="1892" height="810" alt="Screenshot 2026-12-24 214933" src="https://github.com/user-attachments/assets/c239a687-135c-47d4-8f3b-251a89dc5c15" />


### Step 20: View the Console Output

Open the completed build and select **Console Output**.

The console displays the execution details of the pipeline, including the stages and messages generated during the build.

At the end of a successful execution, Jenkins displays:

```text
Finished: SUCCESS
```

Console output helps developers understand the sequence of execution and identify the stage where a failure occurs, if any.

<img width="1917" height="1023" alt="Screenshot 2026-12-24 215115" src="https://github.com/user-attachments/assets/63cf71fd-135f-4863-be79-0853f9f17f34" />


### Step 21: Install the Pipeline Stage View Plugin

To display the pipeline stages visually, install the Pipeline Stage View plugin.

Follow these steps:

1. Open the Jenkins dashboard.
2. Select **Manage Jenkins**.
3. Navigate to **Plugins**.
4. Open the **Available plugins** section.
5. Search for `Pipeline Stage View`.
6. Select the plugin.
7. Start the installation.
8. Wait for the installation to complete successfully.

The plugin provides a graphical representation of pipeline stages and their execution results.

<img width="1902" height="806" alt="Screenshot 2026-12-24 215136" src="https://github.com/user-attachments/assets/dbac9dea-9012-4b63-9de5-5121a0d40b8a" />

#

<img width="1907" height="781" alt="Screenshot 2026-12-24 215313" src="https://github.com/user-attachments/assets/d044d03b-0f95-4964-b462-878f195aae76" />

#

<img width="1901" height="630" alt="Screenshot 2026-12-24 215337" src="https://github.com/user-attachments/assets/996a5b3a-7f2f-4fb1-9492-0dabee00043b" />

#

<img width="1790" height="1036" alt="Screenshot 2026-12-24 215407" src="https://github.com/user-attachments/assets/d3bbcfe0-e840-44a3-a93e-2f0e8715e428" />


### Step 22: View the Pipeline Stage Diagram

Return to the Jenkins dashboard after installing the plugin.

Open the `internship pipeline` job.

The Stage View displays the different stages of the pipeline along with their execution status.

This makes it easier to understand the workflow and identify which stages have completed successfully.

<img width="1906" height="552" alt="Screenshot 2026-12-24 215429" src="https://github.com/user-attachments/assets/9f7b5ca7-1c1e-4a75-908e-7703aafbe24c" />

#

<img width="1912" height="716" alt="Screenshot 2026-12-24 215541" src="https://github.com/user-attachments/assets/fb458c19-a905-461e-9a99-86dafdc4f4b7" />

## 12. Conclusion

In this practical session, Jenkins was installed and configured on an AWS EC2 instance. Java was installed as the required runtime environment, and the Jenkins package repository was configured to complete the installation.

The initial administrator setup was completed, suggested plugins were installed, and a pipeline job named `internship pipeline` was created.

The pipeline was executed using the Build Now option, and its result was verified through the console output. Finally, the Pipeline Stage View plugin was installed to visualize the pipeline stages.

This practical session provided an understanding of how Jenkins can be installed, configured and used to execute and monitor automated workflows.
