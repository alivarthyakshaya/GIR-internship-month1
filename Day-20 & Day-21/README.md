#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 20 & Day 21 – Jenkins Fundamentals & Pipelines

## 1. Introduction

In these sessions, we learned how Jenkins pipelines and GitHub webhooks help automate software development activities.

On Day 20, we focused on Jenkins pipelines, Jenkinsfile, pipeline stages, steps, Groovy syntax and build logs.

On Day 21, we learned about GitHub webhooks and how they connect GitHub repositories with Jenkins to trigger automated builds when changes are made.

These concepts help reduce manual work and make the software development process more efficient.

---

# Day 20 – Jenkins Pipeline

## 2. What is a Jenkins Pipeline?

A Jenkins Pipeline is a set of automated steps used to build, test and deliver an application.

Instead of performing each task manually, we can define the entire workflow in a pipeline and allow Jenkins to execute it automatically.

A pipeline divides the process into different stages, making it easier to understand, monitor and troubleshoot the execution.

## 3. What is a Jenkinsfile?

A Jenkinsfile is a text file that contains the instructions for executing a Jenkins pipeline.

It defines the stages, steps and commands that Jenkins needs to perform during a build.

The Jenkinsfile is generally stored in the application's source code repository so that the pipeline configuration can be maintained along with the project.

## 4. What is Groovy?

Groovy is a programming language used by Jenkins to define pipeline scripts.

Jenkins uses Groovy-based syntax to describe different stages and steps of a pipeline.

It allows developers to organize build instructions and automate tasks in a structured way.

## 5. Pipeline Stages

Stages divide a pipeline into separate sections, where each section represents a major activity in the build process.

Some commonly used stages are:

- **Git Checkout:** Retrieves the application source code from a Git repository.
- **Test:** Runs test cases to check whether the application is working correctly.
- **Build:** Compiles and packages the application.
- **Docker Image:** Creates a Docker image containing the application.

Dividing a pipeline into stages makes it easier to identify where a build succeeds or fails.

## 6. Pipeline Steps

Steps are the individual instructions executed inside a pipeline stage.

For example, a stage may contain a command to retrieve source code, run Maven tests or build a Docker image.

Jenkins executes these steps in the order defined in the pipeline.

## 7. Types of Jenkins Pipelines

### Declarative Pipeline

A Declarative Pipeline follows a structured syntax and uses predefined sections such as `pipeline`, `agent`, `stages` and `steps`.

It is easier to read and maintain, especially for beginners.

### Scripted Pipeline

A Scripted Pipeline provides more flexibility and uses Groovy-based programming syntax to define the workflow.

It is useful when more complex pipeline logic is required.

## 8. Pipeline Execution and Build Logs

Once a pipeline is configured, Jenkins executes the defined stages and displays the execution results.

Build logs provide information about the commands executed, stage progress, errors and final build status.

They are useful when checking whether a pipeline completed successfully or when identifying problems during execution.

---

# Day 21 – Jenkins Webhooks

## 9. What is a Webhook?

A webhook is a mechanism that allows one application to notify another application automatically when a particular event occurs.

Instead of continuously checking for changes, the receiving application gets notified when an event takes place.

In our practical, we learned how GitHub can notify Jenkins when changes are made to a repository.

For example, when a developer pushes new code to GitHub, a webhook can notify Jenkins and trigger a new build.

## 10. What are GitHub Webhooks?

GitHub webhooks allow a GitHub repository to send event notifications to an external application.

These notifications are sent through HTTP requests to a configured URL.

When connected with Jenkins, GitHub can notify Jenkins about repository events such as:

- Code pushes.
- Pull request activities.
- Other configured repository events.

This helps automate the build process whenever new changes are introduced.

## 11. What are Build Triggers?

Build triggers define the conditions under which Jenkins should start a job.

A Jenkins job can be started manually or automatically through configured triggers.

Some common build triggers include:

- Manual build trigger.
- Scheduled build trigger.
- GitHub webhook trigger.
- Source code management polling.

Using webhooks helps Jenkins start builds based on repository events rather than depending only on manual execution.

## 12. Jenkins and GitHub Integration

Jenkins can be integrated with GitHub to automate the process of retrieving and building application code.

The basic workflow is:

1. A developer makes changes to the source code.
2. Changes are committed and pushed to GitHub.
3. GitHub sends a webhook notification to Jenkins.
4. Jenkins receives the notification and triggers the configured job.
5. The pipeline executes its defined stages.
6. Jenkins displays the build results.

This integration connects source code management with the automated build process.

## 13. Webhook Security

Webhook security is important because webhooks allow external applications to communicate with Jenkins.

Some important security practices include:

- Use HTTPS for secure communication.
- Protect webhook secrets and credentials.
- Allow only trusted and required events.
- Restrict access to Jenkins.
- Avoid exposing sensitive information in configuration files or logs.
- Verify incoming webhook requests where supported.

These precautions help prevent unauthorized requests from triggering or interacting with Jenkins.

## 14. Benefits of Jenkins Webhooks

- Automatically notifies Jenkins about repository changes.
- Reduces the need for manual build execution.
- Connects GitHub with Jenkins.
- Helps start builds whenever configured events occur.
- Supports continuous integration workflows.
- Makes the development process faster and more consistent.

---

## 15. Conclusion

The combined Day 20 and Day 21 sessions helped us understand how Jenkins pipelines and GitHub webhooks work together to automate software development activities.

On Day 20, we learned about Jenkinsfiles, Groovy syntax, pipeline stages, steps and build logs.

On Day 21, we learned how GitHub webhooks connect repository events with Jenkins build triggers and support automated pipeline execution.

Overall, these sessions helped us understand how Jenkins supports continuous integration by automating repetitive tasks and connecting source code changes with the build process.








DAY-20

<img width="1917" height="832" alt="Screenshot 2026-12-24 204852" src="https://github.com/user-attachments/assets/1d461209-82b2-4af8-a9ed-54c21c3ce02b" />

<img width="1587" height="751" alt="image" src="https://github.com/user-attachments/assets/5fdda319-9611-4b00-ba82-96141830fca6" />

<img width="1917" height="1045" alt="image" src="https://github.com/user-attachments/assets/b86a6982-346a-4a36-9308-1a501a89045f" />

<img width="1468" height="817" alt="Screenshot 2026-12-27 150925" src="https://github.com/user-attachments/assets/f61f6622-5a32-4edd-83d8-7dc876496212" />

pipeline { 
    agent any 
    stages { 
        stage("Git Checkout") { 
            steps { 
                git branch: 'main', url: 'https://github.com/alivarthyakshaya/workshop_app.git' 
            }
        } //stage1 Git 
        stage("Test ") { 
            steps { 
                sh "mvn clean test" 
            }
        } //stage2 Git 
        stage("Build ") { 
            steps { 
                sh "mvn clean package -DskipTests" 
            } 
        } //stage3 Git 
        stage("Docker image ") {
            steps { 
                sh "docker build -t workshop_app:v1 ." 
            } 
        } //stage4 Git 
    } //stages 
} //pipeline


<img width="1852" height="1007" alt="Screenshot 2026-12-27 152051" src="https://github.com/user-attachments/assets/66d5c490-032a-420d-a9f3-12e3452f7ade" />

<img width="1900" height="798" alt="Screenshot 2026-12-27 152550" src="https://github.com/user-attachments/assets/f7672f25-8251-4bba-84a8-7bbf77e69cf6" />

<img width="1912" height="912" alt="image" src="https://github.com/user-attachments/assets/18af3bad-c8bb-430f-b2a8-361099cccbdb" />

<img width="1911" height="886" alt="Screenshot 2026-12-27 152919" src="https://github.com/user-attachments/assets/45690b3e-95ea-499a-8bb5-9016769b09be" />

<img width="1913" height="877" alt="Screenshot 2026-12-27 153102" src="https://github.com/user-attachments/assets/3e93418f-8143-420e-af71-9fe135b01b25" />

<img width="1907" height="785" alt="Screenshot 2026-12-27 153137" src="https://github.com/user-attachments/assets/acab1c08-438d-4f0b-8e59-dae2caedc1b2" />

<img width="1901" height="1010" alt="image" src="https://github.com/user-attachments/assets/68d76333-d201-4c19-95c5-fad79a7f2269" />

<img width="1900" height="877" alt="Screenshot 2026-12-27 153243" src="https://github.com/user-attachments/assets/da1e858d-6a81-4f29-9615-49a1301342f5" />

<img width="1902" height="1095" alt="Screenshot 2026-12-27 154155" src="https://github.com/user-attachments/assets/0185fc7b-d25e-49b9-b457-590b05fa65b7" />

<img width="1917" height="1097" alt="Screenshot 2026-12-27 154217" src="https://github.com/user-attachments/assets/99b8452d-fc03-432f-adc7-ce01c56d4feb" />

<img width="713" height="217" alt="Screenshot 2026-12-27 154225" src="https://github.com/user-attachments/assets/b488d90d-8009-44ee-8235-fe9f48ccc6a4" />

<img width="1902" height="965" alt="image" src="https://github.com/user-attachments/assets/5edaf6fb-2f75-49e2-82a8-246632397b09" />

<img width="1907" height="792" alt="Screenshot 2026-12-27 154508" src="https://github.com/user-attachments/assets/2ffd3e9b-5aa3-4f52-8406-e7ade96c30ec" />

<img width="1900" height="1036" alt="image" src="https://github.com/user-attachments/assets/c1c2c5ad-0df2-4a88-b1a0-03dfd948974d" />

<img width="1782" height="946" alt="Screenshot 2026-12-27 154907" src="https://github.com/user-attachments/assets/214f8f97-c41c-4f70-a963-dfb92138d816" />

<img width="1895" height="787" alt="Screenshot 2026-12-27 154949" src="https://github.com/user-attachments/assets/5be6861f-65fe-4430-8836-12353c5f212d" />

Trouble shooting

<img width="1182" height="1107" alt="Screenshot 2026-12-27 160003" src="https://github.com/user-attachments/assets/18b2ddf2-e065-4184-9ccc-0b421a73c6e8" />

<img width="1331" height="1102" alt="Screenshot 2026-12-27 160014" src="https://github.com/user-attachments/assets/f9f18921-044c-4fba-a24e-f13f56a854b1" />

<img width="1872" height="1105" alt="Screenshot 2026-12-27 160030" src="https://github.com/user-attachments/assets/a709d26c-d2a5-4e14-8cbf-f6715b2264e4" />

<img width="1666" height="957" alt="image" src="https://github.com/user-attachments/assets/560e01d8-9a64-4cfa-95de-9d777946ea4e" />

restart the jenkins

<img width="753" height="177" alt="image" src="https://github.com/user-attachments/assets/c78eec6b-6c45-436d-9b95-683b1f51d862" />

successfull

<img width="1912" height="1007" alt="image" src="https://github.com/user-attachments/assets/79183bc9-878a-4db6-902c-528a1f727754" />

stored inside jenkins workspace

<img width="1891" height="906" alt="image" src="https://github.com/user-attachments/assets/b7b00092-0694-4d06-b3a5-738d2d6c73ad" />




DAY-21

<img width="1902" height="992" alt="Screenshot 2026-12-27 161155" src="https://github.com/user-attachments/assets/cbf39b38-8a93-4125-968a-2686be2440dd" />

<img width="1807" height="963" alt="Screenshot 2026-12-27 161305" src="https://github.com/user-attachments/assets/8dc4eed6-6548-4c39-9cbe-40140352c073" />

<img width="1847" height="972" alt="Screenshot 2026-12-27 161349" src="https://github.com/user-attachments/assets/7e4f53e8-58da-4b20-ac02-c7b298ddbdc2" />

<img width="1896" height="991" alt="Screenshot 2026-12-27 161433" src="https://github.com/user-attachments/assets/60ebdc05-de89-4ebe-a69f-465802c7bda0" />

<img width="1896" height="1062" alt="Screenshot 2026-12-27 161456" src="https://github.com/user-attachments/assets/b3d511ef-30a4-40d1-a8e8-73fbeb0b8535" />

<img width="1901" height="1002" alt="Screenshot 2026-12-27 161744" src="https://github.com/user-attachments/assets/6915d58b-879e-48e1-99f9-ace22e349412" />

<img width="1905" height="747" alt="image" src="https://github.com/user-attachments/assets/0ce1a0fd-7aea-42a3-91c7-11fcc1b3ac82" />

<img width="432" height="547" alt="Screenshot 2026-12-27 162232" src="https://github.com/user-attachments/assets/d006c8f3-4893-4a10-855d-e7f945bad178" />

<img width="1898" height="1021" alt="Screenshot 2026-12-27 162324" src="https://github.com/user-attachments/assets/1a920cc4-dfa5-46a1-b3a6-01195e98dd56" />

<img width="1897" height="934" alt="Screenshot 2026-12-27 162341" src="https://github.com/user-attachments/assets/f483f2d6-8014-45b1-9d6a-6c320e685b48" />

<img width="1807" height="1017" alt="image" src="https://github.com/user-attachments/assets/bf0f9d62-f682-4b04-8307-e651ac8b736c" />

as the image already exists and to not to get any error we are removing it and build
<img width="1911" height="406" alt="image" src="https://github.com/user-attachments/assets/8891b43e-4357-45c6-b236-914d47d07ec3" />

<img width="1897" height="332" alt="image" src="https://github.com/user-attachments/assets/2bfdf96d-c1b2-4ed7-9572-aa733645afec" />

<img width="1887" height="985" alt="image" src="https://github.com/user-attachments/assets/a7c066cd-bbdd-4882-93fb-6b9d8d794291" />

<img width="1906" height="121" alt="image" src="https://github.com/user-attachments/assets/80844a89-92f8-490a-a25a-73e08205be84" />

<img width="1908" height="1068" alt="image" src="https://github.com/user-attachments/assets/072abeda-2aff-4327-9a46-e023a3de1758" />

<img width="1893" height="1002" alt="image" src="https://github.com/user-attachments/assets/c1e0e623-be86-4d41-9fc3-8da11c8f37d9" />

did some changes and commiting them
<img width="923" height="935" alt="image" src="https://github.com/user-attachments/assets/f0c89480-9089-47c1-8843-15585c525a99" />

<img width="942" height="732" alt="Screenshot 2026-12-27 165858" src="https://github.com/user-attachments/assets/d5d1f60e-4840-4903-a9db-56f89bee0cc7" />

<img width="1897" height="1015" alt="Screenshot 2026-12-27 165932" src="https://github.com/user-attachments/assets/51b9f927-bc37-485a-bdb2-966fbb28059c" />
