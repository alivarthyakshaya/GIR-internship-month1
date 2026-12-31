**Name:** Alivarthy Akshaya  
**ID:** STU-00057  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** OWASP Dependency-Check and Trivy

# Day 29 & 30 – Security Scanning Tools

## 1. Introduction

Security scanning is an important part of software development. Applications use different libraries, dependencies, and container images, which may contain security vulnerabilities.

Security scanning tools help identify these issues and provide information about possible risks. OWASP Dependency-Check and Trivy are two tools used to scan software components and detect known vulnerabilities.

## 2. OWASP Dependency-Check

### What is OWASP Dependency-Check?

OWASP Dependency-Check is an open-source security tool used to identify known vulnerabilities in application dependencies.

Applications use different external libraries and packages to perform various operations. Some of these libraries may contain security issues. Dependency-Check scans the project dependencies and compares them with known vulnerability information.

It helps developers identify vulnerable libraries and understand whether they need to be updated.

### Important Concepts

- **Dependencies:** External libraries and packages used by an application.
- **CVE:** Common Vulnerabilities and Exposures, used to identify known security vulnerabilities.
- **NVD:** National Vulnerability Database, which contains information about known vulnerabilities.
- **Vulnerability Report:** Displays the security issues found during scanning.
- **Remediation:** Fixing vulnerabilities by updating or replacing affected dependencies.

### Working of OWASP Dependency-Check

1. The project and its dependency files are selected for scanning.
2. Dependency-Check identifies the libraries used in the project.
3. The dependency information is compared with known vulnerability databases.
4. Vulnerable dependencies are identified.
5. A report is generated with the detected CVE details.
6. The findings are reviewed to identify dependencies that need to be updated.

### Features of OWASP Dependency-Check

- Identifies vulnerable project dependencies.
- Provides CVE information about detected vulnerabilities.
- Generates vulnerability reports.
- Helps identify outdated or affected libraries.
- Supports integration with Maven, Gradle, and CI/CD pipelines.

### Advantages of OWASP Dependency-Check

- Helps improve application security.
- Detects known vulnerabilities in third-party libraries.
- Makes dependency checking easier.
- Helps developers decide which libraries need updates.
- Supports security checks during the development process.

## 3. Trivy – Vulnerability Scanning

### What is Trivy?

Trivy is an open-source vulnerability scanning tool developed by Aqua Security. It is commonly used to scan container images and identify security issues in the packages and dependencies they contain.

Docker images include application files, libraries, and operating system packages. Some of these components may have known vulnerabilities.

Trivy scans these components and provides information about the detected vulnerabilities, helping developers understand and fix security issues before deployment.

### What is Container Image Scanning?

Container image scanning is the process of checking a container image for known security vulnerabilities.

A container image may contain different software packages and dependencies. If any of these components have security weaknesses, they can affect the application.

Trivy examines the image and identifies vulnerable packages so that the necessary updates can be applied.

### Important Concepts

- **Trivy:** A tool used to scan container images and identify vulnerabilities.
- **Docker Image:** A package containing the files and dependencies required to run an application.
- **CVE:** A unique identifier used for publicly known security vulnerabilities.
- **Severity:** Indicates how serious a detected vulnerability is.
- **Remediation:** Fixing identified vulnerabilities by updating affected packages or images.

### Vulnerability Severity Levels

Trivy classifies vulnerabilities into different levels based on their severity.

- **CRITICAL:** Very serious vulnerabilities that require immediate attention.
- **HIGH:** Serious vulnerabilities that should be fixed as soon as possible.
- **MEDIUM:** Vulnerabilities with a moderate level of risk.
- **LOW:** Vulnerabilities with a lower level of risk.
- **UNKNOWN:** Vulnerabilities whose severity is not clearly identified.

### Working of Trivy

1. A container image is selected for scanning.
2. Trivy examines the packages and dependencies inside the image.
3. The identified components are checked against known vulnerability information.
4. Vulnerabilities are detected and classified based on severity.
5. A report is generated with details about the affected packages.
6. The vulnerable packages can be updated, and the image can be scanned again.

### Features of Trivy

- Scans Docker and other supported container images.
- Identifies vulnerabilities in software packages.
- Displays vulnerability severity levels.
- Provides information about affected packages.
- Helps identify available fixes.
- Can be integrated into CI/CD pipelines.

### Advantages of Trivy

- Helps improve container image security.
- Detects vulnerable software packages.
- Makes it easier to understand security risks.
- Helps developers identify packages that need updates.
- Supports automated security scanning.
- Helps prevent vulnerable images from being deployed.

## 4. Vulnerability Detection and Remediation

Both OWASP Dependency-Check and Trivy help identify security vulnerabilities in software components.

When a vulnerability is detected, the report is checked to understand the affected package and its severity. The required package or dependency can then be updated to a safer version.

After making the changes, another scan can be performed to check whether the vulnerabilities have been resolved.

## 5. Role of Security Scanning Tools in DevSecOps

Security scanning tools help include security checks in the software development process.

OWASP Dependency-Check checks application dependencies, whereas Trivy is mainly used for scanning container images and identifying vulnerable packages.

Both tools can be integrated into CI/CD pipelines to detect security issues during development and before deployment. This helps developers identify problems early and maintain more secure applications.

## 6. Conclusion

OWASP Dependency-Check and Trivy are useful tools for identifying security vulnerabilities in software projects.

Dependency-Check helps find vulnerabilities in application dependencies, while Trivy helps scan container images and identify vulnerable packages.

Learning these tools provides a basic understanding of dependency security, container scanning, CVE findings, and vulnerability remediation. They also help make security scanning an important part of the DevSecOps process.




<img width="1905" height="1083" alt="Screenshot 2026-12-30 200350" src="https://github.com/user-attachments/assets/e84df983-f126-40bd-aa64-619610d262c4" />

<img width="1907" height="887" alt="Screenshot 2026-12-30 200536" src="https://github.com/user-attachments/assets/f839d4f0-fcc6-4e50-a917-213b80697c11" />

<img width="1906" height="743" alt="Screenshot 2026-12-30 200752" src="https://github.com/user-attachments/assets/38c240a2-b2b2-4bc4-bebf-dcd589783665" />


###

<img width="1695" height="1140" alt="Screenshot 2026-12-30 212408" src="https://github.com/user-attachments/assets/00c91ca1-6de2-42d9-ab98-2f19aa93e0d1" />

<img width="792" height="288" alt="Screenshot 2026-12-30 212450" src="https://github.com/user-attachments/assets/3c6d6109-f223-4a5a-8052-d147cba7fa07" />

<img width="1911" height="1107" alt="Screenshot 2026-12-30 212511" src="https://github.com/user-attachments/assets/4fe58ea0-c91e-4bf4-a60e-6f326ac3b7ee" />

<img width="1307" height="1096" alt="Screenshot 2026-12-30 213143" src="https://github.com/user-attachments/assets/25c6a359-fa5c-4f5f-b1d6-322d52c7b30f" />

<img width="1797" height="1072" alt="Screenshot 2026-12-30 213200" src="https://github.com/user-attachments/assets/fba8061f-c678-40b2-af55-1c80026fd720" />

<img width="1527" height="607" alt="Screenshot 2026-12-30 213649" src="https://github.com/user-attachments/assets/73006677-216f-4160-b32b-1bdc928d4e04" />

<img width="1721" height="837" alt="Screenshot 2026-12-30 213705" src="https://github.com/user-attachments/assets/041b63f3-2f26-474d-8dfe-5e55134df88f" />

<img width="1911" height="1045" alt="Screenshot 2026-12-30 214713" src="https://github.com/user-attachments/assets/32b22b33-deeb-47df-8817-34f17225e991" />
