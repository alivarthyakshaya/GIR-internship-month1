
**Name:** Alivarthy Akshaya  
**ID:** STU-00057  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Node & Docker Push

# Day 22 & 23 – Jenkins Node & Docker Push

## Introduction

Jenkins is an open-source automation tool used to build, test and deploy applications. It helps developers automate the software development process through pipelines. Jenkins also supports distributed builds, where tasks can be executed on different machines using nodes and agents.

Docker is a platform used to package applications and their dependencies into containers. Jenkins can be integrated with Docker to automatically build Docker images and push them to Docker Hub.

In this implementation, Docker Push was configured in the Jenkins pipeline, and a separate EC2 instance was created to configure a Jenkins agent.

## Jenkins Nodes

Jenkins uses a distributed architecture to execute build tasks across multiple machines. This helps distribute workloads instead of running every task on a single machine.

The main components are:

- **Controller:** The main Jenkins server that manages configurations, jobs and build scheduling.
- **Agent:** A machine connected to the controller that executes the assigned build tasks.
- **Node:** A machine configured to participate in Jenkins build execution.
- **Executor:** A slot that allows a node to run a build task.

Using agents helps Jenkins distribute build workloads and makes the CI/CD process more flexible.

## Docker Push Using Jenkins

Docker Push is the process of uploading a Docker image to a Docker Hub repository. Jenkins can automate this process through pipeline stages.

The general process includes:

1. Configuring Docker credentials in Jenkins.
2. Building a Docker image from the application.
3. Assigning a suitable image tag.
4. Logging in to Docker Hub using stored credentials.
5. Pushing the image to the Docker Hub repository.
6. Verifying the uploaded image.

## Practical Implementation

**Step 1: Allocating an Elastic IP Address**

First, I stopped the existing EC2 instance and allocated an Elastic IP address through the AWS Management Console.

An Elastic IP is a static public IPv4 address that can be associated with an EC2 instance. It helps maintain a consistent public IP address instead of depending on a dynamically assigned public IP.

Even after stopping the instance, the allocated Elastic IP address remained available.

<img width="1910" height="942" alt="Screenshot 2026-12-27 172037" src="https://github.com/user-attachments/assets/f1de8d86-f487-4e9d-b241-4f16297eb8ad" />

#

<img width="1915" height="912" alt="Screenshot 2026-12-27 171510" src="https://github.com/user-attachments/assets/437c6ba2-dc3d-454c-aa7f-42561e9c2a7c" />

#

<img width="1913" height="815" alt="Screenshot 2026-12-27 171540" src="https://github.com/user-attachments/assets/c8e9d41f-e512-420e-ba13-3656e3173e6f" />

#

<img width="1916" height="942" alt="Screenshot 2026-12-27 171709" src="https://github.com/user-attachments/assets/2ff4ce0d-61ff-4b40-b8bc-13fc6ae7efc8" />

#

<img width="1917" height="932" alt="Screenshot 2026-12-27 171827" src="https://github.com/user-attachments/assets/13fbdf63-91b7-40d6-b352-eb48cb5331b6" />

#

<img width="1917" height="1006" alt="Screenshot 2026-12-27 171850" src="https://github.com/user-attachments/assets/1a1f5128-625a-47c1-b145-ac18e6ab67be" />

#

**Step 2: Checking and Removing the Existing Docker Image**

I connected to the EC2 instance and checked the available Docker images using:

```bash
sudo docker images
```

An existing image named `workshop-app:v1` was present. I removed it using:

```bash
sudo docker rmi -f workshop-app:v1
```

After removing the image, I ran the Docker images command again to verify that it was no longer in the list.

<img width="1912" height="727" alt="image" src="https://github.com/user-attachments/assets/498fee5a-15cb-49b5-b3c4-2d453fd2041b" />

#

**Step 3: Adding the Docker Push Stage**

I opened the Jenkins pipeline configuration and added a Docker Push stage to the pipeline script.

This stage performs three important operations:

- Uses the `docker-cred` credential to log in to Docker Hub.
- Tags the Docker image with the appropriate repository name.
- Pushes the tagged image to Docker Hub.

This allows Jenkins to automate the process of publishing the Docker image after it has been built.

<img width="1906" height="1026" alt="image" src="https://github.com/user-attachments/assets/922dfb97-ada8-466d-9557-24fb744e7e37" />

#

**Step 4: Opening Jenkins Credentials**

To allow Jenkins to access Docker Hub, I opened **Manage Jenkins** and selected **Credentials** under the Security section.

Credentials are used to securely store login information required by Jenkins while executing pipeline tasks.

<img width="1896" height="982" alt="Screenshot 2026-12-27 174157" src="https://github.com/user-attachments/assets/09925c4f-45fd-43de-88fa-4c35c320ecac" />

#

<img width="1911" height="1026" alt="Screenshot 2026-12-27 174241" src="https://github.com/user-attachments/assets/d5716cbd-5726-42ff-9a26-7a599d1e2e57" />

#

<img width="1907" height="897" alt="day22   23 start" src="https://github.com/user-attachments/assets/f29335f1-08b2-4af4-b589-f4628c772cee" />

#

**Step 5: Selecting the Credential Type**

In the Add Credentials window, I selected **Username with password** as the credential type.

This option allows Jenkins to store the Docker Hub username and password together.

#

<img width="690" height="762" alt="Screenshot 2026-12-27 174314" src="https://github.com/user-attachments/assets/9c035a89-6285-4dd2-8e34-567b848e855b" />

#

**Step 6: Entering Docker Hub Login Details**

I entered my Docker Hub username and password in the respective fields.

I also configured the following details:

- **ID:** `docker-cred`
- **Description:** `docker-credentials`

The credential ID is used in the Jenkins pipeline script to access the stored Docker Hub login details.

#

<img width="723" height="842" alt="Screenshot 2026-12-27 174815" src="https://github.com/user-attachments/assets/78ed1ce4-a686-4044-b49b-60e9f2601bc3" />

#

**Step 7: Verifying the Credentials**

After saving the credentials, I returned to the Credentials page.

I verified that the `docker-cred` credential was successfully created and displayed in the list.

#

<img width="1902" height="706" alt="Screenshot 2026-12-27 174850" src="https://github.com/user-attachments/assets/b71ad321-8092-4b62-b946-54f4c06fa93d" />

#

**Step 8: Checking the Docker Deploy Stage Error**

I triggered the Jenkins pipeline build. The build failed during the Docker Deploy stage.

I opened the Console Output to identify the reason for the failure. The error indicated that the container name `workshop-app` was already in use.

This happened because a container with the same name already existed, and Docker could not create another container using that name.

#

<img width="1908" height="987" alt="Screenshot 2026-12-27 175018" src="https://github.com/user-attachments/assets/202d5cfb-9274-44e9-be17-5152b3a3e01e" />

#

<img width="1885" height="892" alt="Screenshot 2026-12-27 175048" src="https://github.com/user-attachments/assets/29516752-b988-469d-a29d-c77ef620a769" />

#

<img width="1905" height="822" alt="Screenshot 2026-12-27 175229" src="https://github.com/user-attachments/assets/83e58786-0d53-402e-b236-c5eab8795b6c" />

#

**Step 9: Updating the Docker Pipeline Stages**

To address the issue, I updated the Docker-related stages in the pipeline script.

The Docker Image stage was configured to remove the old image and build `workshop-app:v1` again.

The Docker Deploy stage was configured to run the container on port `8081`.

This updated the pipeline so that the latest application image could be built and deployed.

#

<img width="1868" height="1015" alt="Screenshot 2026-12-27 175715" src="https://github.com/user-attachments/assets/8e3105ee-8cca-4bf7-8f18-b8632103e5ff" />

#

**Step 10: Running the Jenkins Pipeline Successfully**

After updating the pipeline script, I triggered another build using **Build Now**.

The build completed successfully. All stages, starting from Git Checkout to Docker Push, showed green status.

This confirmed that the pipeline executed successfully.

#

<img width="1807" height="812" alt="Screenshot 2026-12-27 180708" src="https://github.com/user-attachments/assets/f768896c-e0c2-4ea6-aa96-9a53a1682975" />

#

**Step 11: Verifying the Docker Hub Repository**

After the successful build, I opened my Docker Hub profile.

I checked the repositories and verified that the `saiviharika/workshop-app` repository was available.

This confirmed that the Docker image had been pushed to Docker Hub.

#

<img width="1896" height="690" alt="Screenshot 2026-12-27 180810" src="https://github.com/user-attachments/assets/eeaa8988-c965-4d7a-a0f1-f186639c57d0" />

#

**Step 12: Creating a New EC2 Instance**

I opened the AWS Management Console and started creating a new EC2 instance with the name `slave-1`.

I selected Ubuntu Server 26.04 LTS as the operating system for the new instance.

This instance was created to be used as a Jenkins agent machine.

#

<img width="1257" height="931" alt="Screenshot 2026-12-27 181934" src="https://github.com/user-attachments/assets/5322e78f-26f6-4e58-8d7e-bbf2c641fb2a" />

#

**Step 13: Selecting the Instance Type and Key Pair**

During the EC2 instance configuration, I selected the following options:

- **Instance Type:** `t3.small`
- **Key Pair:** `aws`

The instance type determines the computing resources available to the machine, while the key pair is used for secure SSH access.

#

<img width="1162" height="667" alt="Screenshot 2026-12-27 181946" src="https://github.com/user-attachments/assets/1088626c-3d38-484d-87ea-87b689e4471d" />

#

**Step 14: Configuring Network and Storage Settings**

I configured the networking and storage details for the new EC2 instance.

The following settings were selected:

- Default VPC
- Public IP enabled
- Security Group: `launch-wizard-7`
- Storage: 20 GiB
- Volume Type: gp3

After configuring these options, I proceeded with the instance creation.

#

<img width="1878" height="870" alt="Screenshot 2026-12-27 181952" src="https://github.com/user-attachments/assets/216d7005-0ab4-4e26-9995-9379ac546279" />

#

<img width="1130" height="823" alt="Screenshot 2026-12-27 183405" src="https://github.com/user-attachments/assets/8c230dd7-1fc7-4a08-b9d9-d30a0ecdf652" />

#

**Step 15: Opening the Jenkins Nodes Section**

After completing the Docker Push configuration, I started configuring a Jenkins agent.

I opened **Manage Jenkins** and selected **Nodes**.

The Nodes section is used to manage the machines connected to Jenkins and configure additional agents for executing build tasks.

#

<img width="268" height="186" alt="Screenshot 2026-12-27 181149" src="https://github.com/user-attachments/assets/fbca3126-bf4c-4984-8415-506ea0906a01" />

#

<img width="1842" height="676" alt="Screenshot 2026-12-27 181234" src="https://github.com/user-attachments/assets/a0b18b03-4005-4d10-a3bb-e9515b164f78" />

#

**Step 16: Adding a New Node in Jenkins**

I returned to the Jenkins Nodes page.

Initially, only the Built-In Node was displayed. I selected the **New Node** option to create an additional node.

This option allows Jenkins to connect to another machine and use it for build execution.

#

<img width="1897" height="597" alt="Screenshot 2026-12-27 181259" src="https://github.com/user-attachments/assets/438aded1-7c23-45f6-918d-4ac0a3134342" />

#

**Step 17: Configuring the New Node**

I entered the node name as `slave-1`.

For the node type, I selected **Permanent Agent**.

A permanent agent is a node that remains configured in Jenkins and can be used whenever it is available for executing assigned tasks.

#

<img width="1271" height="662" alt="Screenshot 2026-12-27 182310" src="https://github.com/user-attachments/assets/4704aa4e-621a-4acf-89f3-f806495e79d4" />

#

**Step 18: Configuring Agent Details**

I entered the configuration details for the new Jenkins agent.

The settings were:

- **Name:** `jenkins-slave-1`
- **Number of Executors:** `1`
- **Remote Root Directory:** `/home/ubuntu`
- **Label:** `slave-1`

The remote root directory specifies the working location on the agent machine. The label helps identify and select the agent in the Jenkins pipeline.

#

<img width="1387" height="607" alt="image" src="https://github.com/user-attachments/assets/78c9ccff-c97d-4fd1-9c8e-609ee6f71515" />

#

**Step 19: Configuring SSH Connection**

I selected **Launch agents via SSH** as the launch method.

I entered the host IP address as `172.31.36.254` and selected the Ubuntu credential.

I also selected the non-verifying host key strategy and configured the agent to remain online as much as possible.

This configuration allows the Jenkins controller to establish an SSH connection with the agent machine.

#

<img width="1677" height="830" alt="Screenshot 2026-12-27 182601" src="https://github.com/user-attachments/assets/c08e11bd-5ab6-49ca-bb41-07aad49fe20c" />

#

<img width="692" height="752" alt="Screenshot 2026-12-27 182621" src="https://github.com/user-attachments/assets/f14c4cee-6635-4d98-962d-b229be054123" />

#

<img width="658" height="950" alt="Screenshot 2026-12-27 182841" src="https://github.com/user-attachments/assets/0a06424f-32e1-4bb7-9ee9-e5dd16c8a409" />

#

<img width="1887" height="948" alt="Screenshot 2026-12-27 184037" src="https://github.com/user-attachments/assets/0e694eca-3ba9-4df2-9f2b-0445ad307ec2" />

#

<img width="1901" height="978" alt="Screenshot 2026-12-27 184045" src="https://github.com/user-attachments/assets/a3455cc0-7a28-4445-9fdd-2465d84e5bba" />

#

**Step 20: Checking the Added Node**

After saving the configuration, I returned to the Jenkins Nodes list.

The newly created `jenkins-slave-1` node was visible. However, its system details were still showing as N/A.

This indicated that the agent was not yet fully connected to Jenkins.

#

<img width="1752" height="591" alt="Screenshot 2026-12-27 184141" src="https://github.com/user-attachments/assets/3f4ccd92-a4e1-4fca-ba30-8b95f5b70457" />

#

**Step 21: Identifying the Agent Connection Issue**

I opened `jenkins-slave-1` to check its connection status.

The node was showing as offline. Jenkins displayed an error indicating that it had failed to launch the agent process.

This showed that the agent connection was not successful and required further configuration.

#

<img width="1903" height="631" alt="Screenshot 2026-12-27 184453" src="https://github.com/user-attachments/assets/34903865-589f-48e1-8ea1-bc23da500037" />

#

**Step 22: Taking the Agent Temporarily Offline**

I opened the option to take `jenkins-slave-1` temporarily offline.

The page provided an optional field to enter the reason for taking the node offline.

This option can be used when an agent needs maintenance or when its configuration needs to be checked.

#

<img width="1915" height="567" alt="Screenshot 2026-12-27 184528" src="https://github.com/user-attachments/assets/fea5dfc0-97ed-44f0-a56a-6ff2f1fe68e7" />

#

<img width="1911" height="552" alt="Screenshot 2026-12-27 184542" src="https://github.com/user-attachments/assets/b605b78c-ff6e-418b-be9e-dde6b994f305" />

#

**Step 23: Updating Packages on the Slave Machine**

I connected to the `slave-1` EC2 instance and opened the terminal.

Before installing the required software, I updated the package list using:

```bash
sudo apt update
```

This command refreshes the available package information so that the required software can be installed.

#

<img width="1816" height="420" alt="Screenshot 2026-12-27 185119" src="https://github.com/user-attachments/assets/d65b4c2b-057b-4b55-b5ae-702cc6348e06" />

#

**Step 24: Installing Docker on the Slave Machine**

Next, I installed Docker on the slave machine using:

```bash
sudo apt install docker.io -y
```

Docker is required on the agent machine because the Jenkins pipeline includes Docker-related operations.

The `-y` option automatically confirms the installation prompts.

**Step 25: Adding the Ubuntu User to the Docker Group**

After installing Docker, I added the Ubuntu user to the Docker group.

```bash
sudo usermod -aG docker ubuntu
```

I verified the group membership using:

```bash
groups ubuntu
```

Adding the user to the Docker group allows the user to execute Docker commands without requiring `sudo` for every command, subject to the group membership being applied to the active session.

**Step 26: Updating the Agent Block in the Pipeline**

I returned to the Jenkins pipeline configuration and edited the agent block.

I added `slave-1` so that the pipeline could be assigned to the newly configured slave node instead of using any available agent.

This configuration specifies which Jenkins node should execute the pipeline.

**Step 27: Configuring Maven in Jenkins Tools**

I opened **Manage Jenkins → Tools** to configure Maven.

I added a Maven installation with the following details:

- **Name:** `m1`
- **Installation:** Automatic installation
- **Source:** Apache
- **Version:** `3.10.3`

Maven is required to build Java applications and manage their dependencies.

**Step 28: Adding JDK Configuration**

In the same Tools section, I added a JDK installation.

I entered the name as `jdk25` and selected the **Install automatically** option.

This configuration allows Jenkins to manage the required Java Development Kit installation.

**Step 29: Installing the Eclipse Temurin Plugin**

I opened the **Available Plugins** section and searched for Eclipse Temurin.

I selected the **Eclipse Temurin installer** plugin for installation.

This plugin provides the installer option required to configure the JDK through Adoptium.

**Step 30: Selecting the JDK Version**

After configuring the plugin, I returned to the JDK configuration.

For `jdk25`, I selected **Install from adoptium.net** and chose the version:

`jdk-25.0.5.1+2`

This completed the JDK installation configuration in Jenkins Tools.

**Step 31: Adding Maven and JDK to the Pipeline Script**

I returned to the Jenkins pipeline script and added a `tools` block.

I configured Maven as `m1` and JDK as `jdk25`.

The pipeline now included the agent block, tools block and Git Checkout stage.

This configuration makes the selected Maven and JDK installations available during pipeline execution.

**Step 32: Checking the Jenkins Agent Status**

After completing the configurations, I checked the Jenkins Nodes page again.

The `jenkins-slave-1` node was still showing as offline.

The agent connection issue was not completely resolved, so it was left for further troubleshooting in the next day's implementation.

## Conclusion

In this implementation, I learned how to integrate Docker Push into a Jenkins pipeline and configure Docker Hub credentials for automated image publishing.

I also learned how to create a separate EC2 instance and configure it as a Jenkins agent. The required Docker, Maven and JDK configurations were completed on the respective machines and in Jenkins.

Although the Jenkins agent was still offline at the end of the implementation, this task helped me understand Jenkins distributed architecture, agent configuration and the integration of Docker with CI/CD pipelines.










<img width="1910" height="942" alt="Screenshot 2026-12-27 172037" src="https://github.com/user-attachments/assets/f1de8d86-f487-4e9d-b241-4f16297eb8ad" />

<img width="1915" height="912" alt="Screenshot 2026-12-27 171510" src="https://github.com/user-attachments/assets/437c6ba2-dc3d-454c-aa7f-42561e9c2a7c" />

<img width="1913" height="815" alt="Screenshot 2026-12-27 171540" src="https://github.com/user-attachments/assets/c8e9d41f-e512-420e-ba13-3656e3173e6f" />

<img width="1916" height="942" alt="Screenshot 2026-12-27 171709" src="https://github.com/user-attachments/assets/2ff4ce0d-61ff-4b40-b8bc-13fc6ae7efc8" />

<img width="1917" height="932" alt="Screenshot 2026-12-27 171827" src="https://github.com/user-attachments/assets/13fbdf63-91b7-40d6-b352-eb48cb5331b6" />

<img width="1917" height="1006" alt="Screenshot 2026-12-27 171850" src="https://github.com/user-attachments/assets/1a1f5128-625a-47c1-b145-ac18e6ab67be" />

<img width="1912" height="727" alt="image" src="https://github.com/user-attachments/assets/498fee5a-15cb-49b5-b3c4-2d453fd2041b" />

<img width="1906" height="1026" alt="image" src="https://github.com/user-attachments/assets/922dfb97-ada8-466d-9557-24fb744e7e37" />

<img width="1896" height="982" alt="Screenshot 2026-12-27 174157" src="https://github.com/user-attachments/assets/09925c4f-45fd-43de-88fa-4c35c320ecac" />

<img width="1911" height="1026" alt="Screenshot 2026-12-27 174241" src="https://github.com/user-attachments/assets/d5716cbd-5726-42ff-9a26-7a599d1e2e57" />

<img width="1907" height="897" alt="day22   23 start" src="https://github.com/user-attachments/assets/f29335f1-08b2-4af4-b589-f4628c772cee" />

<img width="690" height="762" alt="Screenshot 2026-12-27 174314" src="https://github.com/user-attachments/assets/9c035a89-6285-4dd2-8e34-567b848e855b" />

<img width="723" height="842" alt="Screenshot 2026-12-27 174815" src="https://github.com/user-attachments/assets/78ed1ce4-a686-4044-b49b-60e9f2601bc3" />

<img width="1902" height="706" alt="Screenshot 2026-12-27 174850" src="https://github.com/user-attachments/assets/b71ad321-8092-4b62-b946-54f4c06fa93d" />

<img width="1908" height="987" alt="Screenshot 2026-12-27 175018" src="https://github.com/user-attachments/assets/202d5cfb-9274-44e9-be17-5152b3a3e01e" />

<img width="1885" height="892" alt="Screenshot 2026-12-27 175048" src="https://github.com/user-attachments/assets/29516752-b988-469d-a29d-c77ef620a769" />

<img width="1905" height="822" alt="Screenshot 2026-12-27 175229" src="https://github.com/user-attachments/assets/83e58786-0d53-402e-b236-c5eab8795b6c" />

<img width="1868" height="1015" alt="Screenshot 2026-12-27 175715" src="https://github.com/user-attachments/assets/8e3105ee-8cca-4bf7-8f18-b8632103e5ff" />

<img width="1807" height="812" alt="Screenshot 2026-12-27 180708" src="https://github.com/user-attachments/assets/f768896c-e0c2-4ea6-aa96-9a53a1682975" />

<img width="1896" height="690" alt="Screenshot 2026-12-27 180810" src="https://github.com/user-attachments/assets/eeaa8988-c965-4d7a-a0f1-f186639c57d0" />

<img width="1257" height="931" alt="Screenshot 2026-12-27 181934" src="https://github.com/user-attachments/assets/5322e78f-26f6-4e58-8d7e-bbf2c641fb2a" />

<img width="1162" height="667" alt="Screenshot 2026-12-27 181946" src="https://github.com/user-attachments/assets/1088626c-3d38-484d-87ea-87b689e4471d" />

<img width="1878" height="870" alt="Screenshot 2026-12-27 181952" src="https://github.com/user-attachments/assets/216d7005-0ab4-4e26-9995-9379ac546279" />

<img width="1130" height="823" alt="Screenshot 2026-12-27 183405" src="https://github.com/user-attachments/assets/8c230dd7-1fc7-4a08-b9d9-d30a0ecdf652" />

<img width="268" height="186" alt="Screenshot 2026-12-27 181149" src="https://github.com/user-attachments/assets/fbca3126-bf4c-4984-8415-506ea0906a01" />

<img width="1842" height="676" alt="Screenshot 2026-12-27 181234" src="https://github.com/user-attachments/assets/a0b18b03-4005-4d10-a3bb-e9515b164f78" />

<img width="1897" height="597" alt="Screenshot 2026-12-27 181259" src="https://github.com/user-attachments/assets/438aded1-7c23-45f6-918d-4ac0a3134342" />

<img width="1271" height="662" alt="Screenshot 2026-12-27 182310" src="https://github.com/user-attachments/assets/4704aa4e-621a-4acf-89f3-f806495e79d4" />

<img width="1901" height="957" alt="Screenshot 2026-12-27 182547" src="https://github.com/user-attachments/assets/23f0e9a7-b0de-49c8-a3c4-e95f2a57c19a" />

<img width="1677" height="830" alt="Screenshot 2026-12-27 182601" src="https://github.com/user-attachments/assets/c08e11bd-5ab6-49ca-bb41-07aad49fe20c" />

<img width="692" height="752" alt="Screenshot 2026-12-27 182621" src="https://github.com/user-attachments/assets/f14c4cee-6635-4d98-962d-b229be054123" />

<img width="658" height="950" alt="Screenshot 2026-12-27 182841" src="https://github.com/user-attachments/assets/0a06424f-32e1-4bb7-9ee9-e5dd16c8a409" />

root remote directory will be the getting from pwd 
<img width="1887" height="948" alt="Screenshot 2026-12-27 184037" src="https://github.com/user-attachments/assets/0e694eca-3ba9-4df2-9f2b-0445ad307ec2" />

<img width="1901" height="978" alt="Screenshot 2026-12-27 184045" src="https://github.com/user-attachments/assets/a3455cc0-7a28-4445-9fdd-2465d84e5bba" />

<img width="1752" height="591" alt="Screenshot 2026-12-27 184141" src="https://github.com/user-attachments/assets/3f4ccd92-a4e1-4fca-ba30-8b95f5b70457" />

<img width="1903" height="631" alt="Screenshot 2026-12-27 184453" src="https://github.com/user-attachments/assets/34903865-589f-48e1-8ea1-bc23da500037" />

<img width="1915" height="567" alt="Screenshot 2026-12-27 184528" src="https://github.com/user-attachments/assets/fea5dfc0-97ed-44f0-a56a-6ff2f1fe68e7" />

<img width="1911" height="552" alt="Screenshot 2026-12-27 184542" src="https://github.com/user-attachments/assets/b605b78c-ff6e-418b-be9e-dde6b994f305" />

<img width="1816" height="420" alt="Screenshot 2026-12-27 185119" src="https://github.com/user-attachments/assets/d65b4c2b-057b-4b55-b5ae-702cc6348e06" />

<img width="1866" height="462" alt="Screenshot 2026-12-27 185128" src="https://github.com/user-attachments/assets/ff1273f1-0bca-429b-93d7-6c498e156d85" />

<img width="1310" height="383" alt="Screenshot 2026-12-27 185136" src="https://github.com/user-attachments/assets/e567b94c-e1bf-44c9-a643-33daad210bbd" />

<img width="1871" height="392" alt="Screenshot 2026-12-27 185314" src="https://github.com/user-attachments/assets/6359c26a-8cb6-4982-b30c-c78479511bfe" />

<img width="1592" height="927" alt="Screenshot 2026-12-27 185450" src="https://github.com/user-attachments/assets/524e6d1f-d557-4d6c-8352-b84763a57bea" />

<img width="1901" height="336" alt="Screenshot 2026-12-27 185653" src="https://github.com/user-attachments/assets/f83ce2ec-be61-4a8f-893f-6d0cd7e4311d" />

<img width="1902" height="557" alt="Screenshot 2026-12-27 185823" src="https://github.com/user-attachments/assets/14b6dcb6-7dd2-4cc0-93ff-ef502f43c262" />

<img width="1901" height="590" alt="Screenshot 2026-12-27 185840" src="https://github.com/user-attachments/assets/a745b1d1-3f63-4046-8f83-3dcd890e924f" />

<img width="1637" height="656" alt="Screenshot 2026-12-27 185636" src="https://github.com/user-attachments/assets/b2d8b3ef-6307-441f-be58-0fe1253fb079" />

<img width="817" height="632" alt="Screenshot 2026-12-27 185931" src="https://github.com/user-attachments/assets/4bb8fd1f-2fa1-49be-bd96-a1f7c7d8e25d" />

<img width="1600" height="836" alt="Screenshot 2026-12-27 190114" src="https://github.com/user-attachments/assets/2a0a2f19-f8dc-4b53-b917-9666f50fce8a" />

<img width="1767" height="986" alt="Screenshot 2026-12-27 190838" src="https://github.com/user-attachments/assets/6cf2fd90-8f16-4e70-a938-387ccbf14bd4" />

<img width="1841" height="355" alt="Screenshot 2026-12-27 190900" src="https://github.com/user-attachments/assets/10dbbbf4-d959-4c08-aebb-d5e6db63547f" 
/>

<img width="1886" height="515" alt="Screenshot 2026-12-27 190919" src="https://github.com/user-attachments/assets/dd3a9fa2-82bc-48d3-8d51-3eee011ac402" />

<img width="1911" height="807" alt="Screenshot 2026-12-27 192321" src="https://github.com/user-attachments/assets/cdbb445d-f0a9-437b-9eb7-40b13f664c1b" />
