#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 2 – AWS EC2, Spot Instances and Linux Fundamentals

## 1. Objective

The main objectives of Day 2 were:

- To understand different Amazon EC2 pricing models.
- To learn about AWS Spot Instances and their benefits.
- To launch a Spot Instance using the AWS Management Console.
- To connect to a Linux EC2 instance using SSH.
- To understand basic Linux commands and file permissions.
- To learn how to manage and terminate Spot Instances.

## 2. Introduction to Amazon EC2

Amazon Elastic Compute Cloud (EC2) is a web service provided by AWS that allows users to launch and manage virtual servers called instances in the cloud.

EC2 provides scalable computing capacity and allows users to configure:

- Operating System (OS)
- Instance Type
- Storage
- Security Groups
- Key Pairs
- Network Settings

EC2 is commonly used for hosting applications, running websites, testing software and managing workloads.

## 3. EC2 Pricing Models

Amazon EC2 provides different pricing models depending on the user's requirements.

<img width="1012" height="527" alt="Screenshot 2026-12-11 152547" src="https://github.com/user-attachments/assets/b7d5a6e6-8dbe-4974-bb7f-441e7a979a62" />

### 1. On-Demand

- No long-term commitment is required.
- Users pay only for the computing capacity they use.
- Linux and Ubuntu instances are billed per second with a 60-second minimum.

### 2. Spot

- Uses unused EC2 capacity available in AWS.
- Offers discounts of up to 90% compared to On-Demand pricing.
- AWS can interrupt Spot Instances when it needs the capacity back.
- AWS provides a two-minute interruption notice before certain interruptions.

### 3. Reserved Instances

- Provides discounted pricing with a commitment of one year or three years.
- Offers savings of up to 72% compared to On-Demand pricing.
- Payment options include:
  - All Upfront
  - Partial Upfront
  - No Upfront

### 4. Savings Plans

- Offers discounts in exchange for a commitment to a fixed hourly spending amount.
- Commitment periods are one year or three years.
- Compute Savings Plans cover EC2, Fargate and Lambda.
- EC2 Instance Savings Plans cover EC2 usage.

## 4. Types of Spot Instance Requests

AWS provides two types of Spot Instance requests.

### 1. One-Time Request

- The request is fulfilled once.
- If the Spot Instance is interrupted, the instance is terminated and the request closes.
- AWS does not automatically launch a replacement instance through that request.

### 2. Persistent Request

- The request remains active until it is cancelled or expires.
- If the instance is interrupted, AWS can fulfil the request again when capacity becomes available.
- The interruption behaviour can be configured according to the available options.

## 5. Steps to Launch a Spot Instance

1. Navigate to EC2 and click Launch Instance.
2. Enter a name (e.g., Spot-Instance) and select Ubuntu as the AMI.
3. Choose an instance type (e.g., t3.micro) and select the existing .pem key pair.
4. Configure network settings using the existing Security Group (SSH from My IP) and enable Auto-assign Public IP.
5. Under Advanced Details, select Spot as the Purchasing Option, choose One-time, and leave the maximum price optional.
6. Review the configuration and click Launch Instance.
7. Wait until the instance is running and its status checks are completed.

## 6. Practical Implementation

### Step-1
<img width="1245" height="987" alt="WhatsApp Image 2026-12-11 at 2 48 29 PM" src="https://github.com/user-attachments/assets/a1c3fc85-c4b8-4566-8894-596ff959680e" />

### Step-2
<img width="1246" height="981" alt="WhatsApp Image 2026-12-11 at 2 48 30 PM" src="https://github.com/user-attachments/assets/41be2a81-ab8b-4ac3-b807-10c6eade1dc3" />

### Step-3
<img width="1217" height="725" alt="WhatsApp Image 2026-12-11 at 2 48 30 PM (1)" src="https://github.com/user-attachments/assets/4a5ceddb-f735-4d46-8b40-ee11bbcec90e" />

### Step-4
<img width="1600" height="859" alt="WhatsApp Image 2026-12-11 at 2 48 31 PM" src="https://github.com/user-attachments/assets/da781489-46f9-416c-a4fe-91e8c6b1fb67" />

### Step-5
<img width="1280" height="60" alt="WhatsApp Image 2026-12-11 at 2 48 31 PM (1)" src="https://github.com/user-attachments/assets/3f12b5c2-3072-41d4-b540-0314067891bf" />

## 7. Connecting to an EC2 Instance Using SSH

SSH (Secure Shell) is used to securely connect to a remote Linux server.

The following details are required:

- `.pem` file: Private key downloaded while creating the key pair.
- Public IPv4 Address: IP address of the EC2 instance.
- Username: `ubuntu` for Ubuntu instances.
- Port: 22 for SSH connections.

### Steps to Connect

**Step 1:** Open Git Bash or a terminal.

**Step 2:** Navigate to the folder containing the `.pem` file.

```bash
cd ~/Downloads
```

**Step 3:** Change the key file permissions.

```bash
chmod 400 aws.pem
```

**Step 4:** Connect to the EC2 instance.

```bash
ssh -i aws.pem ubuntu@<public-ip>
```

Replace `<public-ip>` with the actual public IPv4 address of the instance.

**Important:** Never upload your `.pem` private key file to GitHub or share it publicly.

## 8. Basic Linux Commands

Linux commands are used to navigate directories, manage files and perform operations on a Linux system.

### Directory Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -a` | Displays all files, including hidden files. |
| `ls -la` | Displays detailed information about all files. |
| `cd ..` | Moves to the parent directory. |
| `cd .` | Refers to the current directory. |
| `cd` | Moves to the home directory. |
| `cd ~` | Moves to the user's home directory. |
| `man ls` | Displays the manual page for the ls command. |

Press `q` to exit the manual page.

### Linux Directory Structure

| Directory | Description |
|---|---|
| `/bin` | Contains essential command binaries. |
| `/boot` | Contains bootloader and kernel files. |
| `/dev` | Contains device files. |
| `/etc` | Contains system configuration files. |
| `/home` | Contains regular users' home directories. |
| `/root` | Home directory of the root user. |
| `/lib` | Contains essential shared libraries. |
| `/media` | Used for mounting removable media. |
| `/mnt` | Used as a temporary mount point. |
| `/opt` | Contains optional third-party software. |

### File and Directory Management Commands

| Command | Description |
|---|---|
| `touch file_name` | Creates an empty file. |
| `mkdir folder_name` | Creates a new directory. |
| `cat file_name` | Displays the contents of a file. |
| `vi file_name` | Opens a file using the vi editor. |

### Basic vi Editor Commands

- `i` – Enters insert mode to edit the file.
- `Esc` – Exits insert mode.
- `:wq` – Saves the changes and exits.
- `:q!` – Exits without saving changes.

## 9. Linux File Permissions

Linux uses file permissions to control who can read, write or execute files and directories.

### Example

```bash
-rwxr-xr-x
```

The permission structure consists of three categories:

1. **Owner** – User who owns the file.
2. **Group** – Users belonging to the file's group.
3. **Others** – All other users.

### Types of Permissions

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Allows reading a file. |
| Write | `w` | Allows modifying a file. |
| Execute | `x` | Allows executing a file. |

### Symbolic Permission Method

The symbolic method uses:

- `u` – User/Owner
- `g` – Group
- `o` – Others
- `+` – Add permission
- `-` – Remove permission
- `=` – Set exact permission

**Example:**

```bash
chmod u-x file1
```

This command removes execute permission from the owner of `file1`.

### Numeric (Octal) Permission Method

Each permission has a numerical value:

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

**Example:**

```bash
chmod 744 file1
```

**Explanation:**

- Owner: 7 = 4 + 2 + 1 = Read, Write and Execute.
- Group: 4 = Read only.
- Others: 4 = Read only.

Therefore, `744` gives the owner full permissions while the group and others get read-only permission.

## 10. Terminating a Spot Instance

After completing the practical activity, it is important to clean up unused AWS resources to avoid unnecessary charges.

### Steps to Terminate

1. Open the AWS Management Console.
2. Navigate to **EC2**.
3. Open **Spot Requests**.
4. Identify the Spot Instance request.
5. Cancel the persistent request if it is no longer required.
6. Navigate to **Instances**.
7. Select the associated running instance.
8. Choose **Instance State → Terminate Instance**.
9. Confirm the termination.
10. Verify that the request is cancelled and the instance is terminated.

**Important:** Cancelling a Spot Request does not automatically terminate an already-running instance. Also, terminating an instance without cancelling an active persistent request may result in another instance being launched when capacity becomes available.
