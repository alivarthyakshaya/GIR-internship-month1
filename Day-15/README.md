

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 15 – AWS Identity and Access Management (IAM)

## 1. Introduction

AWS Identity and Access Management (IAM) is a security service that helps control access to AWS resources. It allows administrators to create and manage identities and define the permissions required to access different AWS services.

IAM determines **who can access AWS resources and what actions they are permitted to perform**. It helps organizations manage access securely and prevent unauthorized activities within their AWS accounts.

## 2. IAM Users

An IAM User represents an individual person or application that requires access to AWS resources.

Key features:

- Every IAM user has a unique identity within an AWS account.
- Permissions can be assigned directly to users or through groups.
- Users can access AWS through the Management Console or programmatic credentials, depending on their configuration.
- IAM policies determine which AWS actions a user can perform.

## 3. IAM Groups

An IAM Group is a collection of IAM users who require similar permissions.

Advantages of IAM groups:

- Simplifies permission management for multiple users.
- Allows administrators to attach a policy to a group instead of configuring each user separately.
- All members receive the permissions assigned to the group.
- A user can belong to multiple groups.

**Example:** A Developers group can contain several developers who need access to similar AWS services.

## 4. IAM Policies

IAM Policies are documents that define permissions for IAM users, groups, and roles. They specify which actions are allowed or denied on particular AWS resources.

### Main elements of an IAM policy

- **Effect:** Specifies whether an action is allowed or denied.
- **Action:** Defines the AWS operations that an identity can perform.
- **Resource:** Identifies the AWS resources to which the policy applies.
- **Condition:** Specifies additional requirements that must be satisfied for a permission to apply.

### Types of IAM Policies

1. **AWS Managed Policies:** Policies created and maintained by AWS.
2. **Customer Managed Policies:** Policies created and maintained by administrators within an AWS account.
3. **Inline Policies:** Policies directly embedded into a particular user, group, or role.

## 5. IAM Roles

An IAM Role is an identity that provides temporary permissions to trusted users, applications, or AWS services.

Important characteristics:

- Roles provide temporary security credentials.
- They do not use permanent passwords or access keys in the same way as IAM users.
- Roles can be assigned to AWS services such as EC2.
- They allow applications to access other AWS services without storing long-term credentials.

**Example:** An EC2 instance can use an IAM Role to access an S3 bucket without storing AWS access keys inside the instance.

## 6. Principle of Least Privilege

The Principle of Least Privilege is a security practice in which users and services receive only the permissions required to perform their assigned tasks.

Important practices include:

- Avoid granting unnecessary permissions.
- Use specific policies instead of broad permissions.
- Review access permissions regularly.
- Remove permissions that are no longer required.
- Restrict access to only the necessary AWS resources.

Following this principle reduces security risks and helps protect AWS resources from unauthorized access.

## 7. Difference Between IAM Components

| Component | Description |
|---|---|
| IAM User | Represents an individual identity that requires AWS access. |
| IAM Group | Organizes multiple users and manages their permissions together. |
| IAM Role | Provides temporary permissions to trusted identities or services. |
| IAM Policy | Defines which actions are allowed or denied on AWS resources. |

## 8. Practical Implementation of AWS IAM

In this practical session, an IAM user and an IAM role were created. An inline policy was also configured to allow the IAM user to assume the created role.

### Step 1: Open the IAM Dashboard

- Log in to the AWS Management Console.
- Search for **IAM** in the AWS services search bar.
- Open the IAM Dashboard.
- Navigate to the **Users** section.
- Select the option to create a new IAM user.

<img width="1357" height="446" alt="Screenshot 2026-12-21 194521" src="https://github.com/user-attachments/assets/74669251-de46-4ae9-83cf-3593f5f301e7" />


### Step 2: Enter User Details

- Enter the required username.
- Proceed to the next configuration page.

<img width="1358" height="437" alt="image" src="https://github.com/user-attachments/assets/169d80d3-4b22-4d3a-aad8-935e58c5eb00" />


### Step 3: Configure User Permissions

- Select the option to attach policies directly.
- Choose the required permission policy.
- Continue to the next step.

<img width="1352" height="610" alt="image" src="https://github.com/user-attachments/assets/f2e1558e-a450-4abf-8105-52cc01a28a9f" />


### Step 4: Create the IAM User

- Review the entered user details.
- Select **Create user** to complete the process.

<img width="1342" height="587" alt="image" src="https://github.com/user-attachments/assets/7ce0a10c-2632-4169-a675-5da4113330a6" />


### Step 5: Verify User Creation

- Navigate to the IAM Users list.
- Verify that the newly created user named `test` is displayed.

<img width="1357" height="482" alt="image" src="https://github.com/user-attachments/assets/d134bd50-c61b-480f-94f6-b3534958b1ec" />


### Step 6: Start Creating an IAM Role

- Navigate to the **Roles** section in IAM.
- Select **Create role** to begin creating a new role.

<img width="1330" height="578" alt="image" src="https://github.com/user-attachments/assets/55fab61c-64fa-4019-9678-6f4dbdef0390" />


### Step 7: Select the Trusted Entity

- Select **AWS account** as the trusted entity type.
- Choose the appropriate AWS account configuration.
- Proceed to the next step.

<img width="1347" height="535" alt="image" src="https://github.com/user-attachments/assets/d67b5eb3-4010-4926-bc75-041ab17f67f2" />


### Step 8: Attach an Existing Policy

- Select the option to use existing policies.
- Search for `AmazonS3FullAccess`.
- Select the policy and proceed.

<img width="1352" height="497" alt="image" src="https://github.com/user-attachments/assets/4a90dafc-a712-4c31-a405-92bf0a11c26b" />


### Step 9: Provide the Role Name

- Enter a suitable name for the IAM role.
- Review the selected permissions.
- Select **Create role**.

<img width="1340" height="582" alt="image" src="https://github.com/user-attachments/assets/112bebb4-1d84-4e64-bd65-22abb2a0fe07" />


### Step 10: Open the Created Role

- Navigate to the IAM Roles section.
- Locate the newly created role.
- Select the role to view its details.

<img width="1358" height="518" alt="image" src="https://github.com/user-attachments/assets/8ab3a121-f65e-4ea9-8de8-da03b6698576" />


### Step 11: Review Role Details

- Examine the created role and its configuration.
- Verify the attached permissions and role information.

<img width="1365" height="510" alt="image" src="https://github.com/user-attachments/assets/34306fb9-9a90-4b1b-bb3e-98d91bf2360f" />


### Step 12: Create an Inline Policy for the IAM User

- Navigate back to the IAM Users section.
- Open the previously created user.
- Select the **Permissions** tab.
- Choose **Add permissions**.
- Select **Create inline policy**.

<img width="1362" height="472" alt="image" src="https://github.com/user-attachments/assets/98e460d9-7b12-4309-944e-390042ef50bf" />


### Step 13: Configure the Policy Using JSON

- Select the **JSON** policy editor.
- Search for the AWS Security Token Service (STS) permission.
- Configure the policy to allow the required role-assumption operation.

<img width="1357" height="577" alt="image" src="https://github.com/user-attachments/assets/8255875a-31fd-473f-9318-a1345a1f3754" />

### Step 14: Select the AssumeRole Permission

- Locate the `AssumeRole` action under STS permissions.
- Select the required action.
- Choose **Add a resource** to specify the role on which the permission will apply.

<img width="1353" height="582" alt="image" src="https://github.com/user-attachments/assets/e1ad7954-a508-4b7c-8052-f3f2ec8d27ac" />


### Step 15: Specify the IAM Role Resource

- Select **Role** as the resource type.
- Copy the ARN (Amazon Resource Name) of the created IAM role.
- Paste the ARN into the resource configuration.
- Add the resource to the policy.

<img width="446" height="272" alt="image" src="https://github.com/user-attachments/assets/85fb621f-e320-48f0-b085-997cc398a462" />


### Step 16: Review and Create the Policy

- Navigate to the **Review and create** section.
- Enter a suitable name for the inline policy.
- Review the configured permissions.
- Select **Create policy**.

<img width="1348" height="560" alt="image" src="https://github.com/user-attachments/assets/e799d0a0-c650-419f-8c76-44af345e713b" />


### Step 17: Verify Policy Creation

- Return to the IAM user's permissions section.
- Confirm that the newly created inline policy is displayed.
- Verify that the policy is attached to the intended IAM user.

<img width="1362" height="511" alt="image" src="https://github.com/user-attachments/assets/9ed9e285-b01d-4cbe-90eb-176209e0edb7" />


### Step 18: Provide Access Through IAM

IAM allows administrators to provide other users with access to AWS resources by assigning suitable permissions.

Users can perform only the actions permitted by their assigned policies and roles. This helps administrators control access while maintaining security.

## 9. Important Security Considerations

- Follow the Principle of Least Privilege when assigning permissions.
- Avoid granting full access to services unless it is genuinely required.
- The `AmazonS3FullAccess` policy provides broad S3 permissions; use a more restrictive policy when possible.
- For role assumption to work, the role's trust policy must also trust the IAM user or its AWS account.
- Never share passwords, secret access keys, or other confidential credentials.

## 10. Conclusion

AWS IAM is an essential service for managing identities and controlling access to cloud resources. It provides different components such as users, groups, roles, and policies to manage permissions effectively.

Through this practical implementation, an IAM user and role were created, and an inline policy was configured to grant the user permission to assume the role. Understanding IAM and following secure permission-management practices helps protect AWS resources and maintain controlled access.

