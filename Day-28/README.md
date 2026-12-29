
#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 24 – GitLeaks: Secret Detection

## 1. Introduction

GitLeaks is an open-source security tool used to detect exposed secrets and credentials in source code repositories. It helps developers identify sensitive information that may have been accidentally added to their code.

Secrets such as AWS access keys, passwords, API tokens, and private keys should never be stored directly in source code. GitLeaks helps identify these security risks and allows developers to remove exposed credentials.

## 2. Objectives

- Understand the risks of exposing secrets in source code.
- Learn about GitLeaks and its purpose.
- Scan repositories using GitLeaks.
- Identify exposed credentials and API tokens.
- Learn how to remove detected secrets.

## 3. What is Secret Detection?

Secret detection is the process of identifying sensitive information accidentally exposed in source code, configuration files, or repositories.

Examples of exposed secrets include:

- AWS Access Keys
- AWS Secret Access Keys
- API Tokens
- Database Passwords
- Private Keys
- Authentication Credentials

Exposing these details can allow unauthorized users to access applications, services, or cloud resources.

## 4. What is GitLeaks?

GitLeaks is an open-source tool that scans repositories and directories to identify hardcoded secrets.

It searches for patterns that may indicate exposed credentials and displays the detected information so developers can investigate and fix the issue.

### Features of GitLeaks

- Detects hardcoded passwords and credentials.
- Identifies exposed API tokens and access keys.
- Scans Git repositories and directories.
- Provides details about detected secrets.
- Helps developers improve repository security.

## 5. How GitLeaks Works

1. GitLeaks scans the selected repository or directory.
2. It searches files and Git history for patterns matching known secret formats, depending on the scan command.
3. It reports the detected secrets.
4. Developers open the affected files and remove the exposed credentials.
5. The scan is performed again to verify the changes.

## 6. Commonly Exposed Secrets

| Secret Type | Description |
|---|---|
| AWS Access Key | Used to identify an AWS account or IAM identity. |
| AWS Secret Access Key | Used with an access key to authenticate AWS requests. |
| API Token | Used to access an application or service. |
| Database Password | Used to connect to a database. |
| Private Key | Used in secure authentication and communication. |

## 7. Secret Remediation

When GitLeaks detects exposed credentials, developers should:

- Remove hardcoded secrets from source code.
- Use environment variables or a secrets manager to store sensitive values.
- Revoke or rotate credentials that have been exposed.
- Scan the project again after making corrections.
- Avoid committing credentials to repositories.

## 8. Implementation

**Step 1: Connect to the EC2 Instance**

Open Git Bash and connect to the EC2 instance using SSH.

```bash
ssh -i <key-file.pem> ubuntu@<Public-IP>
```

**Step 2: Navigate to the Project Directory**

Check the available files and open the project folder.

```bash
ls
cd hackathon-app
ls
```

**Step 3: Clean the Project**

Remove the generated `target` directory using Maven.

```bash
mvn clean
ls
```

**Step 4: Download GitLeaks**

Download the GitLeaks package using the following command.

```bash
wget -q https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz
```

**Step 5: Extract the GitLeaks File**

Extract the GitLeaks executable from the downloaded archive.

```bash
tar -xzf gitleaks_8.30.1_linux_x64.tar.gz gitleaks
```

**Step 6: Remove the Downloaded Archive**

Delete the archive after extraction.

```bash
sudo rm -f gitleaks_8.30.1_linux_x64.tar.gz
```

**Step 7: Install GitLeaks**

Move the executable to the system's binary directory and provide executable permissions.

```bash
sudo install -m 755 gitleaks /usr/local/bin/gitleaks
```

Verify the installation:

```bash
ls -l /usr/local/bin/gitleaks
gitleaks --version
```

The installed version was displayed as `8.30.1`.

**Step 8: Perform the Initial Secret Scan**

Run GitLeaks to detect exposed secrets in the project repository.

```bash
gitleaks detect --source .
```

**Step 9: Run a Verbose Scan**

Use verbose mode to view more details about the detected secrets.

```bash
gitleaks detect --source . --verbose
```

**Step 10: Open the Files Containing Secrets**

Open each file reported by GitLeaks using the nano editor.

```bash
nano <file-path-of-the-leak>
```

**Step 11: Remove Exposed Credentials**

Remove the hardcoded AWS Access Key and Secret Access Key from the files.

Replace them with placeholders:

```text
${access-key}
${secret-access-key}
```

These placeholders should be connected to environment variables or a secrets manager when the application runs.

**Step 12: Scan the Project Again**

Run GitLeaks again to check whether any secrets remain in the project directory.

```bash
gitleaks dir -v --redact .
```

**Step 13: Repeat the Remediation Process**

If GitLeaks detects any more secrets, open the corresponding files, remove the exposed credentials, and run the scan again.

Continue this process until no secrets are detected in the scanned directory.

**Step 14: Verify the Final Result**

After removing the detected secrets, perform the scan again and verify that the project directory has no remaining detected secrets.

## 9. Conclusion

In this task, GitLeaks was installed and configured on an EC2 instance to scan the `hackathon-app` project for exposed secrets. The scan identified hardcoded AWS credentials, which were removed and replaced with placeholders. The project was scanned again to verify the corrections.

This implementation helped me understand the importance of secret detection, credential protection, and secure coding practices in DevSecOps.
