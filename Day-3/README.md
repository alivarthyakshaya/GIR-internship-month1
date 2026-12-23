#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 3 – Introduction to Amazon S3

## 1. Learning Objectives

The main objective of this session is to understand Amazon Simple Storage Service (S3) and how it is used to store and manage data in the AWS cloud environment.

Topics covered in this session:

- Introduction to Amazon S3.
- Understanding buckets and objects.
- Exploring S3 namespace concepts.
- Understanding WORM and Object Lock.
- Learning about Access Control Lists (ACLs).
- Exploring security and data protection.
- Understanding S3 storage classes and lifecycle management.

## 2. What is Amazon S3?

Amazon Simple Storage Service (Amazon S3) is an object storage service offered by Amazon Web Services (AWS).

It allows users to store and retrieve data over the internet whenever required. It is designed to provide high durability, scalability, availability and security.

S3 can be used to store different kinds of files, including:

- Images, audio and video files.
- Documents and PDF files.
- Application data and log files.
- Database backups.
- Website resources.
- Archived data.

## 3. Key Features of Amazon S3

Amazon S3 provides several features that make cloud storage reliable and efficient.

| Feature | Explanation |
|---|---|
| High Durability | Designed to provide 99.999999999% (11 nines) durability. |
| Scalability | Supports storage requirements ranging from small files to large datasets. |
| Availability | Provides access to stored objects according to the selected storage class. |
| Security | Offers encryption, access policies and permission controls. |
| Versioning | Keeps multiple versions of an object. |
| Lifecycle Rules | Automates object transition and deletion. |
| Cost Optimization | Provides different storage classes based on access requirements. |

## 4. Understanding Buckets and Objects

Amazon S3 organizes stored data using two main components: **Buckets** and **Objects**.

### A. Buckets

A bucket is a logical container in which objects are stored.

Important characteristics:

- Each bucket has a unique name within its AWS partition.
- A bucket is created in a selected AWS Region.
- It can contain a large number of objects.
- Bucket policies can be used to control access.
- Buckets help organize data based on requirements.

### B. Objects

Objects are the actual files stored inside an S3 bucket.

Each object contains the following components:

1. **Key:** The name used to identify the object.
2. **Value:** The actual content or data of the file.
3. **Metadata:** Additional information about the object.
4. **Version ID:** Identifies a particular version when versioning is enabled.

**Example:**

Consider a bucket named `akshaya-cloud-storage`.

It may contain objects such as:

- `photos/profile.jpg`
- `reports/internship.pdf`
- `videos/aws-session.mp4`

Here, `akshaya-cloud-storage` is the bucket name, and the files are the objects stored inside it.

## 5. S3 Namespace Concepts

A namespace refers to the naming system used to identify and organize resources.

Amazon S3 supports different bucket types.

### General Purpose Buckets

- Bucket names must be globally unique within an AWS partition.
- Suitable for general-purpose object storage.
- Support different S3 storage classes.
- Used for backups, application data and website content.

### Directory Buckets

- Designed for high-performance applications.
- Organize objects using a hierarchical directory structure.
- Associated with a specific Availability Zone or Local Zone.
- Suitable for workloads requiring low-latency data access.

## 6. WORM – Write Once, Read Many

WORM stands for **Write Once, Read Many**.

It is a data protection method that allows information to be written once and accessed multiple times without modification or deletion during a specified retention period.

Amazon S3 provides this functionality through **S3 Object Lock**.

### Why is WORM important?

- Protects important records from accidental deletion.
- Prevents unauthorized modification during retention.
- Supports regulatory and compliance requirements.
- Helps maintain the integrity of stored information.

### Object Lock Modes

| Mode | Function |
|---|---|
| Governance Mode | Prevents objects from being deleted or modified during retention unless a user has special permissions to override the protection. |
| Compliance Mode | Prevents deletion or shortening of the retention period, including by the AWS account root user, during the retention period. |

**Legal Hold:** A legal hold protects an object from deletion until the hold is removed. It does not require a predefined expiration date.

## 7. Access Control Lists (ACLs)

Access Control Lists are used to define permissions for accessing S3 buckets and objects.

They specify which AWS accounts or predefined groups can perform particular operations.

### Types of ACL Permissions

| Permission | Purpose |
|---|---|
| READ | Allows reading an object or listing bucket contents, depending on the resource. |
| WRITE | Allows creating, overwriting or deleting objects in a bucket. |
| READ_ACP | Allows viewing ACL permissions. |
| WRITE_ACP | Allows modifying ACL permissions. |
| FULL_CONTROL | Provides all ACL-related permissions. |

**Note:** AWS recommends using IAM policies and bucket policies for most modern access-control requirements. New S3 buckets have ACLs disabled by default through the Bucket owner enforced setting.

## 8. Security Mechanisms in Amazon S3

Protecting stored information is an important part of cloud storage. Amazon S3 provides multiple security mechanisms.

### 8.1 Bucket Policies

- Bucket policies are JSON-based access policies.
- They are attached directly to an S3 bucket.
- They specify which users or services can access resources.
- They can allow or deny specific operations.

### 8.2 IAM Permissions

AWS Identity and Access Management (IAM) controls access to AWS resources.

IAM policies help administrators define what actions users, groups and roles are permitted to perform.

### 8.3 Data Encryption

Encryption protects information from unauthorized access.

Amazon S3 supports:

- **Encryption at Rest:** Protects data while it is stored.
- **Encryption in Transit:** Protects data while it is transferred over a network.

Server-side encryption options include SSE-S3 and SSE-KMS.

### 8.4 Block Public Access

- Prevents accidental public exposure of buckets and objects.
- Provides settings to block public access.
- Helps reduce the risk of unauthorized access.

### 8.5 Versioning

Versioning allows multiple versions of the same object to be maintained in a bucket.

Benefits include:

- Recovery of accidentally deleted objects.
- Restoration of earlier versions.
- Protection against accidental overwriting.

## 9. Different S3 Storage Classes

Amazon S3 provides multiple storage classes to meet different data storage and access requirements.

| Storage Class | Suitable For |
|---|---|
| S3 Standard | Frequently accessed data. |
| S3 Intelligent-Tiering | Data with changing or unpredictable access patterns. |
| S3 Standard-IA | Infrequently accessed data requiring rapid retrieval. |
| S3 One Zone-IA | Infrequently accessed data stored in a single Availability Zone. |
| S3 Glacier Instant Retrieval | Archive data requiring millisecond retrieval. |
| S3 Glacier Flexible Retrieval | Long-term data storage where retrieval can take longer. |
| S3 Glacier Deep Archive | Long-term archival data that is rarely accessed. |

Choosing the appropriate storage class helps balance storage costs and data retrieval requirements.

## 10. S3 Lifecycle Management

S3 Lifecycle Management is used to automate the movement and deletion of objects based on predefined rules.

### Main Operations

1. **Transition:** Moves objects from one storage class to another.
2. **Expiration:** Automatically deletes objects after a specified period.
3. **Archival:** Moves older data into lower-cost archival storage.
4. **Version Management:** Helps manage older versions of objects.

Lifecycle rules reduce manual effort and help optimize storage expenses.

## 11. Practical Implementation

The practical activities performed using the AWS Management Console will be documented in this section.

The following activities will be included:

1. Creating an S3 bucket.

<img width="1407" height="815" alt="image" src="https://github.com/user-attachments/assets/e180ab12-1f7b-40a7-b29d-798a82918e7a" />

#

<img width="1450" height="571" alt="image" src="https://github.com/user-attachments/assets/630f4e7d-305b-4df1-af00-602902e9fae9" />

#

<img width="1415" height="758" alt="image" src="https://github.com/user-attachments/assets/68883c2d-fc22-41fb-a26a-5e2e2421d2d7" />

#

<img width="1408" height="725" alt="image" src="https://github.com/user-attachments/assets/50a464b0-dc97-4055-98f2-3b9f66625072" />

#

<img width="1442" height="722" alt="image" src="https://github.com/user-attachments/assets/64817db9-e4ab-441d-a55e-f4323599e010" />

2. Uploading files into the bucket.

<img width="1445" height="540" alt="image" src="https://github.com/user-attachments/assets/89fea62d-12a8-4314-883d-ee533c6e3ec1" />

#

<img width="1440" height="718" alt="image" src="https://github.com/user-attachments/assets/2b857144-a3b7-41a3-a532-9e90df558777" />

#

<img width="1447" height="655" alt="image" src="https://github.com/user-attachments/assets/dda10365-073d-475a-ab32-add2c6e6297f" />

#

<img width="1430" height="727" alt="image" src="https://github.com/user-attachments/assets/1ba75089-f7ec-4f00-9e1d-c209d8d99a62" />

#

<img width="1446" height="652" alt="image" src="https://github.com/user-attachments/assets/dd690c01-0af8-40f8-912c-d293426d9935" />

3. Viewing stored objects.
4. Exploring bucket properties and permissions.

<img width="1440" height="422" alt="image" src="https://github.com/user-attachments/assets/71355508-8901-4f9c-9e8c-73c07b99c1c8" />

#
<img width="1433" height="657" alt="image" src="https://github.com/user-attachments/assets/dfaf6832-e4e2-4230-81a7-041a54021eca" />

#

<img width="1447" height="535" alt="image" src="https://github.com/user-attachments/assets/0bf0d8f8-ea56-450e-b34c-7dc9eaa7eb33" />

#

<img width="1448" height="572" alt="image" src="https://github.com/user-attachments/assets/0d4726f3-1eaf-4649-b2bf-61795036b4cd" />

5. Understanding access settings.

<img width="1048" height="483" alt="image" src="https://github.com/user-attachments/assets/134e0abc-ce2c-4ed7-8d1d-f61f6ea0a886" />

#

<img width="1433" height="387" alt="image" src="https://github.com/user-attachments/assets/2758c075-da6b-4f2c-a5ea-a113f5ecf340" />

#

<img width="1441" height="665" alt="image" src="https://github.com/user-attachments/assets/46ecb048-adaa-41b5-9b6f-83720d9356ef" />

6. Emptying and deleting the bucket.


## 12. Key Takeaways

Through this session, I learned:

- The purpose and working of Amazon S3.
- How buckets and objects are used to organize data.
- The basic concepts of S3 namespaces.
- How WORM and Object Lock protect stored information.
- How ACLs and policies manage access.
- The importance of encryption and public access restrictions.
- Different storage classes offered by S3.
- How lifecycle rules help automate storage management.

## 13. Conclusion

Amazon S3 is an important AWS service that provides scalable and durable cloud storage. It offers several features for organizing, protecting and managing data efficiently. Understanding buckets, objects, access permissions, storage classes and lifecycle management provides a strong foundation for working with cloud storage and securing data in AWS.
