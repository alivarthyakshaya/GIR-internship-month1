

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

## 11. Conclusion

Jenkins installation and initial configuration form the foundation of an automated CI/CD environment.

The Java runtime allows Jenkins to operate, while the dashboard provides a centralized interface for managing jobs, plugins and server settings.

Plugins extend Jenkins functionality, and job configuration determines how automation tasks are executed.

Once the required environment is configured, Jenkins can be used to coordinate software development activities through automated jobs and pipelines.

