

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies
#### Topic: Jenkins and CI/CD

# Day 18 – Jenkins and CI/CD Automation

## 1. Introduction to Jenkins

Jenkins is an open-source automation tool widely used in software development and DevOps. It helps automate different activities involved in the software development lifecycle, such as building applications, testing code, analysing code quality and deploying applications.

Whenever developers introduce new features or modify existing functionality, the updated code needs to go through several processes before it is released. Performing these processes manually for every change can be time-consuming and may lead to human errors.

Jenkins simplifies this process by connecting different tools and automating their execution through pipelines. It can integrate with tools such as GitHub, Maven, SonarQube and Docker.

## 2. Why Do We Need Automation?

As software applications grow, the number of code changes, builds and tests also increases. Manually performing every task after each change becomes difficult to manage.

Automation allows these activities to be performed consistently whenever new code is introduced.

### Importance of Automation

- Reduces repetitive manual work.
- Helps detect bugs at an early stage.
- Reduces the possibility of human errors.
- Improves software quality.
- Saves development and testing time.
- Makes application releases faster and more consistent.
- Allows developers to focus on developing new features.

### Automated Software Development Workflow

```text
Source Code
     |
     v
Application Build
     |
     v
SAST (SonarQube)
     |
     v
Docker Image Creation
     |
     v
Image Scanning
     |
     v
Deployment
```

In this workflow, Jenkins coordinates the different stages of software development.

- **Source Code:** Developers write or modify application code and store it in GitHub.
- **Build:** The source code is compiled and packaged into an executable application.
- **SAST:** Static Application Security Testing examines source code for potential security issues. Tools such as SonarQube also help analyse code quality and identify bugs.
- **Image Creation:** The application is packaged into a Docker image.
- **Image Scanning:** The container image is examined for known vulnerabilities.
- **Deployment:** The validated application is released into the required environment.

By automating these stages, teams can identify problems before the application reaches production.

## 3. Continuous Integration (CI)

Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever a developer introduces a new feature or modifies an existing feature, the updated code is committed and pushed to GitHub.

In a properly configured CI workflow, each relevant push automatically triggers the Jenkins pipeline. Jenkins retrieves the updated code and performs the configured build, testing and code analysis activities.

### Working of Continuous Integration

- Developers write or modify application code.
- Changes are committed and pushed to GitHub.
- Jenkins receives a notification about the changes.
- The CI pipeline is triggered automatically.
- The application is built and tested.
- Code quality and errors are analysed.
- Developers receive the results of the pipeline.

The main objective of CI is to identify bugs and integration problems as early as possible.

If an issue is detected, developers can correct it before the updated application moves to the release or deployment stage.

Continuous Integration focuses on integrating and validating code rather than directly deploying every change to production.

## 4. Continuous Delivery and Continuous Deployment (CD)

CD can refer to Continuous Delivery or Continuous Deployment. Both practices extend the automation process beyond Continuous Integration.

### 4.1 Continuous Delivery

Continuous Delivery ensures that the application is consistently maintained in a release-ready state.

The application undergoes automated building, testing and validation so that it can be released whenever required.

However, the final decision to release the application into production generally involves manual approval.

The release process may include:

- Preparing a stable application version.
- Assigning an appropriate version number or release name.
- Completing the required testing and validation.
- Keeping the application ready for production.
- Obtaining approval before the production release.

In Continuous Delivery, the application is ready to deploy, but the production release is controlled by a manual decision.

### 4.2 Continuous Deployment

Continuous Deployment takes automation further by automatically releasing validated changes into production.

The application can move through different environments, such as:

- **Testing Environment:** Used to verify application functionality and identify errors.
- **Staging Environment:** Used to validate the application in an environment similar to production.
- **Production Environment:** The live environment where actual users access the application.

Only after the required tests and validation checks are passed does the application automatically proceed to production.

If a required check fails, the deployment process is stopped until the issue is resolved.

### Difference Between CI, Continuous Delivery and Continuous Deployment

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Main purpose | Integrate and validate code | Keep the application release-ready | Automatically release validated changes |
| Build process | Automated | Automated | Automated |
| Testing | Automated | Automated | Automated |
| Production release | Not the main objective | Requires a release decision or approval | Automated after successful checks |
| Main focus | Early detection of bugs | Release readiness | Automatic production deployment |

## 5. How Jenkins Works

Jenkins connects the source code repository with the tools required to automate software development activities.

The three primary components discussed in a Jenkins-based workflow are:

### GitHub

GitHub acts as the source code repository where developers store and manage their application code.

Whenever developers commit and push changes, GitHub records the updated version of the code.

### Application Code

The application code contains the features and functionality developed by the team.

Whenever changes are introduced, the updated code needs to be built, tested and validated before it is released.

### Jenkinsfile

A Jenkinsfile is a file that contains the instructions required to execute a Jenkins pipeline.

It defines the stages of the automation process and the order in which they should be executed.

These stages may include:

- Retrieving source code.
- Building the application.
- Testing the application.
- Analysing code quality.
- Creating a Docker image.
- Scanning the image.
- Deploying the application.

Multiple stages are combined to form a pipeline. Maintaining these instructions in a Jenkinsfile allows the pipeline configuration to be stored and version-controlled alongside the application code.

## 6. Jenkins Pipeline

A Jenkins pipeline is a sequence of automated stages that work together to complete a software development workflow.

Instead of manually executing each task, Jenkins follows the instructions defined in the pipeline.

Each stage performs a particular operation and passes the result to the next stage.

### Basic Pipeline Flow

```text
GitHub Repository
       |
       v
Jenkins Pipeline Trigger
       |
       v
Source Code Checkout
       |
       v
Build
       |
       v
Testing
       |
       v
Code Quality Analysis
       |
       v
Docker Image Creation
       |
       v
Image Scan
       |
       v
Deployment
```

If a required stage fails, the pipeline can be configured to stop before proceeding to the next stage.

This helps prevent faulty or unvalidated application versions from being released.

## 7. GitHub Webhooks and Jenkins

One important question in an automated workflow is how the Jenkins server knows that a developer has made changes to the GitHub repository.

This is where **webhooks** are used.

A webhook is a mechanism that allows one application to notify another application when a specific event occurs.

In Jenkins, GitHub webhooks can be used to notify the Jenkins server whenever new code is pushed to the repository.

### Working of a Webhook

1. The developer modifies the application code.
2. The changes are committed and pushed to GitHub.
3. GitHub detects the push event.
4. GitHub sends a notification to the configured Jenkins webhook endpoint.
5. Jenkins receives the notification.
6. The configured pipeline is triggered.
7. Jenkins retrieves the updated code and begins executing the automation stages.

### Webhook Communication

```text
Developer
    |
    v
Commit and Push
    |
    v
GitHub Repository
    |
    | Webhook Notification
    v
Jenkins Server
    |
    v
Pipeline Execution
```

Webhooks reduce the need to manually start a Jenkins build whenever a developer makes a change.

They support Continuous Integration by allowing the build and testing process to begin automatically after relevant repository events.

## 8. Jenkins Architecture

Jenkins supports distributed execution through an architecture known as **Controller-Agent Architecture**, traditionally called Master-Slave Architecture.

In this architecture, the controller manages the Jenkins environment and assigns work to connected agents.

This becomes particularly useful when multiple developers are working on different projects and generating several build requests.

### 8.1 Jenkins Controller (Master)

The Jenkins controller is the central component responsible for managing and coordinating automation activities.

Its responsibilities include:

- Receiving pipeline triggers.
- Managing job and pipeline configurations.
- Scheduling build requests.
- Assigning tasks to available agents.
- Monitoring pipeline execution.
- Maintaining build results and logs.

The controller coordinates the workflow while agents can perform the resource-intensive tasks.

### 8.2 Jenkins Agents (Slaves)

Jenkins agents are worker processes that execute tasks assigned by the controller.

Agents can run on separate physical machines, virtual machines or containers.

They can perform activities such as:

- Building applications.
- Executing automated tests.
- Analysing source code.
- Creating Docker images.
- Performing deployment tasks.

### 8.3 Why Do We Need Multiple Agents?

When the number of build requests increases, a single Jenkins machine may not have sufficient CPU, memory or other resources to execute all the tasks efficiently.

Running too many jobs on one machine can result in resource exhaustion and slower pipeline execution.

To manage the increased workload, additional agents can be connected to the Jenkins controller.

The controller distributes tasks among available agents, allowing multiple jobs to execute without placing the entire workload on a single machine.

### Controller-Agent Architecture

```text
               Jenkins Controller
                       |
         -----------------------------
         |             |             |
         v             v             v
      Agent 1       Agent 2       Agent 3
         |             |             |
      Build          Testing      Image Creation
```

The controller manages the scheduling of tasks, while the agents provide the execution resources.

### Difference Between Controller and Agent

| Jenkins Controller | Jenkins Agent |
|---|---|
| Manages the Jenkins environment. | Executes assigned tasks. |
| Schedules build requests. | Performs build and testing activities. |
| Coordinates pipeline execution. | Provides resources for task execution. |
| Assigns work to available agents. | Returns execution results to the controller. |
| Manages connected agents. | Helps distribute the workload. |

## 9. Jenkins Plugins

Plugins are additional software components that enhance the functionality of Jenkins.

Jenkins provides plugin support to integrate with different development tools and extend its existing automation capabilities.

Instead of developing every integration from the beginning, teams can use available plugins according to their project requirements.

### Common Jenkins Plugins

| Plugin | Purpose |
|---|---|
| Git Plugin | Supports source code retrieval from Git repositories. |
| GitHub Plugin | Integrates Jenkins with GitHub repositories. |
| Pipeline Plugin | Supports the creation and execution of pipelines. |
| Maven Integration Plugin | Supports Maven-based application builds. |
| SonarQube Scanner Plugin | Supports integration with SonarQube code analysis. |
| Docker Pipeline Plugin | Supports Docker operations within pipelines. |

Plugins make Jenkins flexible and allow it to support different tools and workflows within the software development lifecycle.

## 10. Advantages of Jenkins

- Jenkins is open-source and customizable.
- It supports Continuous Integration and Continuous Delivery or Deployment.
- It automates repetitive software development activities.
- It helps detect bugs and build failures early.
- It integrates with tools such as GitHub, Maven, SonarQube and Docker.
- It supports distributed execution through multiple agents.
- It provides plugin support to extend its functionality.
- It improves the consistency and reliability of application releases.
- It reduces manual effort and saves development time.

## 11. Conclusion

Jenkins is an important automation tool in the software development lifecycle. It helps automate repetitive activities such as building applications, testing code, analysing code quality and deploying software.

Through Continuous Integration and Continuous Delivery or Deployment, Jenkins helps teams manage code changes and release applications in a structured manner.

GitHub webhooks allow Jenkins to respond automatically to repository changes, while the controller-agent architecture helps distribute workloads across multiple machines. Jenkinsfiles define pipeline instructions, and plugins extend the functionality of Jenkins by integrating different tools.

Overall, Jenkins helps improve software quality, reduce manual errors and identify issues at an early stage of development.

