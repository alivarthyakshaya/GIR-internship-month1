
#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 28 – GitLeaks: Secret Detection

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

<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/bcc79bad-c59f-4f5c-9b83-eba77438c2e4" />

#

<img width="1546" height="982" alt="image" src="https://github.com/user-attachments/assets/23e63d56-9d26-4f41-a013-63d93a4c2ffb" />

#

**Step 2: Navigate to the Project Directory**

Check the available files and open the project folder.

```bash
ls
cd hackathon-app
ls
```

<img width="1105" height="307" alt="image" src="https://github.com/user-attachments/assets/c93078e8-e8a4-4e4d-a029-7bcdc6b46f33" />

#

**Step 3: Clean the Project**

Do this step only if it contains 'target' directory.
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

<img width="1771" height="87" alt="image" src="https://github.com/user-attachments/assets/3dcb1b07-c2c2-4cd8-b22c-ccfbe5419ff7" />

#

**Step 5: Extract the GitLeaks File**

Extract the GitLeaks executable from the downloaded archive.

```bash
tar -xzf gitleaks_8.30.1_linux_x64.tar.gz gitleaks
```

<img width="1771" height="87" alt="image" src="https://github.com/user-attachments/assets/672c762b-0eaa-48c2-a7fa-4dc82ab7bf42" />

#

**Step 6: Remove the Downloaded Archive**

Delete the archive after extraction.

```bash
sudo rm -f gitleaks_8.30.1_linux_x64.tar.gz
```

<img width="1118" height="375" alt="image" src="https://github.com/user-attachments/assets/35b26519-8c17-4f2c-9477-b661295defef" />

#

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

<img width="1125" height="135" alt="image" src="https://github.com/user-attachments/assets/bfab446f-a07d-4b87-9b50-ec10c14fea08" />

#

**Step 8: Perform the Initial Secret Scan**

Run GitLeaks to detect exposed secrets in the project repository.

```bash
gitleaks detect --source .
```

<img width="816" height="238" alt="image" src="https://github.com/user-attachments/assets/190c27fc-ff7a-42d6-ba2e-a3d98c0a3c38" />

#

**Step 9: Run a Verbose Scan**

Use verbose mode to view more details about the detected secrets.

```bash
gitleaks detect --source . --verbose
```

<img width="1777" height="1083" alt="image" src="https://github.com/user-attachments/assets/48fc9077-f99a-41f6-b25d-2302d2aab525" />

#

<img width="1857" height="566" alt="image" src="https://github.com/user-attachments/assets/6119055d-b9e9-434f-9c2c-68468a840dd3" />

#

**Step 10: Open the Files Containing Secrets**

Open each file reported by GitLeaks using the nano editor.

```bash
nano <file-path-of-the-leak>
```

<img width="1135" height="100" alt="image" src="https://github.com/user-attachments/assets/87690eba-31f3-4cc8-ba8e-0e4e6d24eca4" />

#

**Step 11: Remove Exposed Credentials**

Remove the hardcoded AWS Access Key and Secret Access Key from the files.

Replace them with placeholders:

```text
${access-key}
${secret-access-key}
```

These placeholders should be connected to environment variables or a secrets manager when the application runs.

<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/95a696a1-a38f-4e71-ad73-c8033f4dfc1f" />

#

<img width="1917" height="786" alt="image" src="https://github.com/user-attachments/assets/ac124603-cdbb-4d87-a90a-25b84f8ee4cf" />

#

**Step 12: Scan the Project Again**

Run GitLeaks again to check whether any secrets remain in the project directory.

```bash
gitleaks dir -v --redact .
```

<img width="1110" height="801" alt="image" src="https://github.com/user-attachments/assets/1afe17e4-fb42-431b-9412-ade30f69a426" />

#

**Step 13: Repeat the Remediation Process**

If GitLeaks detects any more secrets, open the corresponding files, remove the exposed credentials, and run the scan again.

Continue this process until no secrets are detected in the scanned directory.

<img width="1352" height="817" alt="image" src="https://github.com/user-attachments/assets/3c6f9174-716e-48c8-bb31-b6023aa14381" />

#

<img width="1917" height="1137" alt="image" src="https://github.com/user-attachments/assets/3085466e-ab7a-4dc3-a02e-f296f2c956d2" />

#

<img width="1045" height="662" alt="image" src="https://github.com/user-attachments/assets/16736ef8-c4b4-48da-ba99-1eb635007e2b" />

#

<img width="1917" height="1150" alt="image" src="https://github.com/user-attachments/assets/e2f09fe2-9b40-4aff-9171-b8ae61ea37a6" />

#

<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/f25674c3-c9b5-468e-8f79-90a8ad48059a" />

#

<img width="1917" height="1143" alt="image" src="https://github.com/user-attachments/assets/d771571b-b290-480e-87f5-d62590d63d70" />

#



**Step 14: Verify the Final Result**

After removing the detected secrets, perform the scan again and verify that the project directory has no remaining detected secrets.

<img width="1255" height="1112" alt="image" src="https://github.com/user-attachments/assets/265ab33e-3c04-4aaa-94cb-4754849b3555" />

#

## 9. Conclusion

In this task, GitLeaks was installed and configured on an EC2 instance to scan the `hackathon-app` project for exposed secrets. The scan identified hardcoded AWS credentials, which were removed and replaced with placeholders. The project was scanned again to verify the corrections.

This implementation helped me understand the importance of secret detection, credential protection, and secure coding practices in DevSecOps.
