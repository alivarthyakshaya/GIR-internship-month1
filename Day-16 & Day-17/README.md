#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 16 & Day 17 – AWS IAM Assume Role and AWS KMS

## 1. Introduction

In this session, we learned about two important AWS services used for access management and data protection: AWS Identity and Access Management (IAM) and AWS Key Management Service (KMS).

On Day 16, we focused on how an IAM user can assume a role within the same AWS account and obtain temporary credentials using AWS Security Token Service (STS).

On Day 17, we studied encryption, decryption, cryptographic keys, AWS KMS, key policies, AWS managed keys and customer managed keys.

Both services play an important role in maintaining security within AWS environments by controlling access to resources and protecting sensitive information.

---

# Day 16 – AWS IAM Assume Role (Same Account)

## 2. What is IAM Assume Role?

IAM Assume Role is a mechanism that allows an authorized user or service to temporarily use the permissions associated with an IAM role.

Instead of permanently assigning additional permissions to an IAM user, AWS allows the user to assume a role for a limited period.

Once the session expires, the temporary credentials are no longer valid.

In this practical, we studied how an IAM user can assume a role within the same AWS account using AWS STS.

## 3. What is an IAM Role?

An IAM role is an AWS identity that contains a set of permissions.

Unlike an IAM user, a role is not associated with one permanent individual. It can be assumed by trusted users, applications or AWS services.

Roles are useful when temporary access to AWS resources is required.

For example, an organization may provide temporary access to an employee who needs to perform a particular task without permanently changing their existing permissions.

## 4. What is a Trust Policy?

A trust policy defines who is allowed to assume an IAM role.

It establishes a trust relationship between the role and an authorized user, service or other AWS identity.

In the same-account example, the trust policy identifies the IAM user that is trusted to assume the role.

## 5. What is a Permission Policy?

A permission policy defines which actions an identity is allowed or denied to perform.

In the role assumption process, there are two important permission considerations:

- The IAM user's permissions determine whether the user can request to assume the target role.
- The role's permissions determine which AWS actions are available during the assumed-role session.

The trust policy and permission policy serve different purposes but work together in the role assumption process.

## 6. AWS Security Token Service (STS)

AWS Security Token Service (STS) is an AWS service that provides temporary security credentials.

When an authorized IAM user assumes a role, AWS STS can issue temporary credentials for that session.

The response contains:

- Access Key ID
- Secret Access Key
- Session Token
- Expiration time

Unlike long-term credentials, these credentials expire after a limited period.

## 7. What is sts:AssumeRole?

`sts:AssumeRole` is the AWS action associated with requesting a role session through AWS STS.

It allows an authorized identity to obtain temporary credentials for a specified role.

The resulting session operates with the permissions available to that role, subject to applicable restrictions.

## 8. Same-Account Role Assumption Flow

The basic process of assuming a role within the same AWS account can be represented as follows:

```text
IAM User
   |
   v
Role Assumption Request
   |
   v
AWS STS <---- Role Trust Policy
   |
   v
Temporary Credentials
   |
   v
Assumed Role Session
   |
   v
Authorized AWS Resources
```

The role's trust relationship and applicable permissions determine whether the request is authorized.

An applicable explicit deny can also prevent the role assumption request.

---

## 9. Practical Implementation – AWS IAM Assume Role

In this practical, we configured an IAM role within the same AWS account and allowed an IAM user to assume that role using AWS STS.

The implementation includes:

- Identifying the IAM user.
- Creating an IAM role.
- Configuring the trust policy.
- Assigning permission to assume the role.
- Requesting temporary credentials using AWS STS.
- Verifying the assumed-role identity.

## 10. Step-by-Step Implementation

### Step 1 – Open the IAM Dashboard

1. Log in to the AWS Management Console.
2. Search for **IAM** in the search bar.
3. Open the IAM dashboard.
4. Navigate to **Users** and identify the IAM user that will assume the role.

Note the user ARN and AWS account ID for configuring the policies.

![IAM Dashboard](screenshots/ss1.png)

### Step 2 – Create an IAM Role

1. Navigate to **IAM → Roles**.
2. Click on **Create role**.
3. Select **AWS account** as the trusted entity type.
4. Select **This account** for same-account role assumption.
5. Continue to the permissions section.
6. Select only the permissions required for the practical.
7. Enter the role name.
8. Review the configuration and click **Create role**.

<img width="1307" height="512" alt="image" src="https://github.com/user-attachments/assets/97f2e548-3ba2-4ee5-8e4c-0cbb1032c9ed" />

#

<img width="1307" height="647" alt="image" src="https://github.com/user-attachments/assets/d13b9dbd-9312-4141-8bb6-af413fda06da" />

#

<img width="1301" height="307" alt="image" src="https://github.com/user-attachments/assets/168742d8-c4cd-456d-96a9-950d46a157c3" />

#

### Step 3 – Configure the Trust Policy

After creating the role, we need to define which IAM user is trusted to assume it.

1. Open the newly created IAM role.
2. Select the **Trust relationships** tab.
3. Click **Edit trust policy**.
4. Enter the required trust policy in JSON format.
5. Replace the sample account ID and username with the actual lab values.
6. Save the policy.

#### Trust Policy JSON

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:user/day16-trainee"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

In this policy:

- **Version:** Specifies the policy language version.
- **Effect:** Allows the specified action.
- **Principal:** Identifies the trusted IAM user.
- **Action:** Specifies the role assumption action.

The account ID and username shown above are examples and must be replaced with the actual values.

![Trust Relationships](screenshots/ss3.png)

![Trust Policy](screenshots/ss4.png)

### Step 4 – Grant Permission to the IAM User

Next, we configure the IAM user's permission to request the role.

1. Navigate to **IAM → Users**.
2. Select the required IAM user.
3. Open the **Permissions** tab.
4. Click **Add permissions**.
5. Create an inline policy using the JSON editor.
6. Specify the `sts:AssumeRole` action and the target role ARN.
7. Review and save the policy.

#### Permission Policy JSON

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole"
        }
    ]
}
```

This policy allows the IAM user to request the specified role without directly assigning all the role's permissions to the user.

![User Permissions](screenshots/ss5.png)

![Assume Role Permission Policy](screenshots/ss6.png)

### Step 5 – Review the Role Permissions

1. Open the created role under **IAM → Roles**.
2. Select the **Permissions** tab.
3. Review the attached permissions.
4. Confirm that the role has only the permissions required for the exercise.
5. Verify that the trust relationship and user permission policy refer to the correct identities and role ARN.

For an identity-verification exercise, additional service permissions may not be required.

![Role Permissions](screenshots/ss7.png)

### Step 6 – Verify the Current Identity Using AWS CLI

Open the terminal with the approved AWS CLI credentials configured.

Run the following command:

```bash
aws sts get-caller-identity
```

This command displays information about the identity currently being used by the AWS CLI, including:

- User ID
- AWS account ID
- ARN

This helps confirm that the correct IAM user is being used before requesting the role.

![Current IAM Identity](screenshots/ss8.png)

### Step 7 – Assume the IAM Role Using AWS STS

Run the following command in the terminal:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole \
  --role-session-name Day16PracticeSession
```

Replace the sample account ID and role name with the actual role ARN.

The `assume-role` command requests a temporary session for the specified IAM role.

The response contains temporary credentials, including:

- Access Key ID
- Secret Access Key
- Session Token
- Expiration time

These credentials are valid only for the duration of the session.

**Important:** Do not upload actual credentials or session tokens to GitHub. Hide sensitive values before adding screenshots.

![Assume Role Command](screenshots/ss9.png)

### Step 8 – Configure the Assumed Role Profile

The AWS CLI can also be configured to assume the role using a named profile.

Open the AWS CLI configuration file:

```text
~/.aws/config
```

Add the following configuration using the actual lab values:

```ini
[profile day16-user]
region = ap-south-1

[profile day16-assumed-role]
role_arn = arn:aws:iam::123456789012:role/Day16-SameAccount-AssumeRole
source_profile = day16-user
role_session_name = Day16PracticeSession
region = ap-south-1
```

The source profile must already be securely configured with the approved credentials.

The assumed-role profile uses the source profile to request temporary credentials for the specified role.

Do not place secret access keys in the configuration file.

![AWS CLI Profile Configuration](screenshots/ss10.png)

### Step 9 – Verify the Assumed Role Identity

Run the following command:

```bash
aws sts get-caller-identity --profile day16-assumed-role
```

The returned ARN should contain the assumed role name and session name.

Example:

```text
arn:aws:sts::123456789012:assumed-role/Day16-SameAccount-AssumeRole/Day16PracticeSession
```

This confirms that the AWS CLI is operating using the assumed-role session rather than the original IAM user identity.

![Assumed Role Identity](screenshots/ss11.png)

## 11. Trust Policy vs Permission Policy

| Feature | Trust Policy | Permission Policy |
|---|---|---|
| Purpose | Defines who can assume the role | Defines permitted actions |
| Focus | Trusted identities | AWS actions and resources |
| Role assumption | Establishes trust | Grants applicable permissions |
| Example | Trusted IAM user | Permission to access an AWS resource |

## 12. Common Errors and Troubleshooting

| Error | Possible reason |
|---|---|
| AccessDenied | Required AssumeRole permission is missing. |
| Trust relationship error | The role does not trust the intended IAM user. |
| Incorrect role ARN | The account ID or role name is incorrect. |
| Expired token | The temporary session has expired. |
| Incorrect identity | The wrong AWS CLI profile is being used. |

An applicable explicit deny or other permission restriction can also prevent role assumption.

## 13. Security Precautions

- Grant only the permissions required for the task.
- Trust only the intended IAM users or services.
- Avoid wildcard principals in the trust policy.
- Never share access keys, secret keys or session tokens.
- Use meaningful role-session names.
- Review trust relationships and permissions regularly.
- Hide sensitive information before uploading screenshots.

---

# Day 17 – AWS Key Management Service (KMS)

## 14. Introduction to AWS KMS

AWS Key Management Service (AWS KMS) is a managed AWS service used to create and manage cryptographic keys.

These keys are used to protect data through cryptographic operations such as encryption and decryption.

AWS KMS helps organizations manage encryption keys centrally and control which identities can use them.

It is commonly integrated with AWS services that store and process data.

## 15. What is Encryption?

Encryption is the process of converting readable information into an unreadable format using a cryptographic algorithm and a key.

The original readable information is called plaintext, while the encrypted information is called ciphertext.

Encryption helps protect data from being directly understood by unauthorized parties.

### Encryption Process

```text
Plaintext
    |
    v
Encryption Algorithm + Key
    |
    v
Ciphertext
```

## 16. What is Decryption?

Decryption is the reverse process of encryption.

It converts encrypted information back into its original readable format using the appropriate cryptographic key and algorithm.

```text
Ciphertext
    |
    v
Decryption Algorithm + Appropriate Key
    |
    v
Plaintext
```

## 17. Types of Encryption

### Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

It is commonly used for protecting large amounts of data because it is efficient.

```text
Plaintext
    |
    v
Secret Key (Encryption)
    |
    v
Ciphertext
    |
    v
Same Secret Key (Decryption)
    |
    v
Plaintext
```

### Asymmetric Encryption

Asymmetric encryption uses a pair of related keys:

- Public key
- Private key

The public key can be shared, while the private key must remain protected.

For asymmetric encryption, data can be encrypted using the public key and decrypted using the corresponding private key.

## 18. What is a Cryptographic Key?

A cryptographic key is a value used by a cryptographic algorithm to perform operations such as encryption and decryption.

Keys are important because the protection of encrypted information depends on the appropriate management of those keys.

AWS KMS provides a managed environment for working with cryptographic keys.

## 19. Types of AWS KMS Keys

### AWS Managed Keys

AWS managed keys are created and managed by AWS on behalf of a customer for supported AWS services.

They simplify encryption key management because AWS handles the key's management.

Customers can view these keys but have limited control over their configuration.

### Customer Managed Keys

Customer managed keys are created and controlled by the customer within AWS KMS.

They provide greater control over key management, including permissions, policies and key lifecycle settings.

Customers can configure these keys according to their organizational requirements.

### AWS Owned Keys

AWS owned keys are keys owned and managed by AWS services.

Customers do not directly manage these keys.

## 20. AWS Managed Keys vs Customer Managed Keys

| Feature | AWS Managed Keys | Customer Managed Keys |
|---|---|---|
| Management | Managed by AWS | Managed by the customer |
| Creation | Created by AWS services | Created by the customer |
| Key policies | AWS controlled | Customer controlled |
| Configuration | Limited customer control | Greater customer control |
| Key lifecycle | Managed by AWS | Managed by the customer |

## 21. What is a Key Policy?

A key policy is a resource-based policy associated with a KMS key.

It defines which identities are authorized to use or manage the key and which operations are permitted.

Key policies are important because access to encrypted data may depend on access to the corresponding encryption key.

For example, an IAM user may have permission to access an S3 object but still require permission to use the KMS key protecting that object.

## 22. KMS Key Permissions

Different permissions can be associated with a KMS key depending on the responsibilities of the user or role.

These include permissions related to:

- Encrypting data.
- Decrypting data.
- Describing key information.
- Managing key policies.
- Managing the key lifecycle.

Key usage and key administration are different responsibilities.

For example, a user who needs to decrypt data does not necessarily need permission to modify the key policy.

## 23. Envelope Encryption

Envelope encryption is a method of protecting data using two levels of keys.

A data key encrypts the actual information, while a KMS key protects the data key.

This approach allows encryption of large amounts of data while keeping the data key protected.

```text
Original Data
     |
     v
Encrypted using a Data Key
     |
     v
Encrypted Data

Data Key
     |
     v
Protected using a KMS Key
     |
     v
Encrypted Data Key
```

## 24. Applications of AWS KMS

AWS KMS can be used with various AWS services for data protection.

### Amazon S3

KMS can be used to encrypt objects stored in S3 buckets.

### Amazon EBS

KMS can be used to protect data stored in EBS volumes and snapshots.

### Amazon RDS

KMS helps protect database storage through encryption.

### AWS Lambda

KMS can be used to protect supported encrypted configuration data, such as environment variables.

### AWS Secrets Manager

KMS helps protect sensitive information stored in Secrets Manager.

## 25. Benefits of AWS KMS

- Centralized management of cryptographic keys.
- Protection of sensitive information.
- Integration with AWS services.
- Controlled key usage.
- Visibility into key-related activities through AWS logging services.
- Reduced need to manage encryption infrastructure independently.
- Support for customer-controlled key permissions.

---

## 26. Practical Implementation – AWS KMS

In this practical, we explore how to create and manage a customer managed key using AWS Key Management Service (KMS).

We also understand how key policies control access to the key and how the key can be used to encrypt data stored in Amazon S3.

The practical includes:

- Opening the AWS KMS dashboard.
- Creating a customer managed key.
- Configuring the key type and usage.
- Assigning an alias to the key.
- Configuring key administrators and users.
- Reviewing the key policy.
- Using the KMS key for S3 encryption.
- Verifying the encryption configuration.

## 27. Step-by-Step Implementation

### Step 1 – Open the AWS KMS Dashboard

1. Log in to the AWS Management Console.
2. Search for **KMS** in the search bar.
3. Open **Key Management Service**.
4. Select the required AWS region.
5. Navigate to **Customer managed keys**.

The dashboard allows us to view and manage customer managed keys within the selected region.

![AWS KMS Dashboard](screenshots/ss12.png)

### Step 2 – Create a Customer Managed Key

1. Click on **Create key**.
2. Select **Symmetric** as the key type.
3. Select **Encrypt and decrypt** as the key usage.
4. Continue to the next step.

Symmetric keys are commonly used for encrypting data through integrated AWS services such as Amazon S3.

![Create KMS Key](screenshots/ss13.png)

### Step 3 – Add an Alias and Description

An alias is a user-friendly name assigned to a KMS key.

1. Enter an alias for the key.
2. Add a description explaining the purpose of the key.
3. Add tags if required.
4. Continue to the key permissions section.

Example alias:

`alias/day17-kms-key`

Example description:

`Customer managed key for the Day 17 AWS KMS practical.`

Using an alias makes it easier to identify the key instead of referring only to its key ID.

![KMS Key Alias](screenshots/ss14.png)

### Step 4 – Configure Key Administrators

Key administrators are identities that can manage the KMS key according to their assigned permissions.

1. Select the approved IAM user or role as the key administrator.
2. Review the administrative permissions.
3. Review the option related to key deletion.
4. Continue to the key usage permissions.

Key administrators manage the key configuration and lifecycle. Administrative access is different from permission to use the key for cryptographic operations.

![Key Administrators](screenshots/ss15.png)

### Step 5 – Configure Key Usage Permissions

Key users are identities that are authorized to perform permitted cryptographic operations using the key.

1. Select the approved IAM user or role that requires key usage.
2. Review the selected identities.
3. Continue to the key policy review.
4. Review the key configuration.
5. Click on **Finish** to create the key.

Depending on the permissions granted, key users may perform operations such as encryption, decryption and data key generation.

![Key Usage Permissions](screenshots/ss16.png)

### Step 6 – Verify the Created KMS Key

After creating the key, we can view its details in the customer managed keys section.

The key details include:

- Key ID
- Alias
- Key ARN
- Key status
- Creation date
- Key type
- Key usage

Verify that the key is enabled and that the alias matches the key created during the practical.

![Created KMS Key](screenshots/ss17.png)

### Step 7 – Review the Key Policy

A key policy is a resource-based policy that controls access to a KMS key.

1. Open the newly created KMS key.
2. Navigate to the **Key policy** section.
3. Review the policy statements.
4. Identify the principals and their permitted actions.
5. Confirm that the intended identities have the required access.

Some commonly used KMS actions are:

| Action | Purpose |
|---|---|
| `kms:Encrypt` | Encrypt data using the key. |
| `kms:Decrypt` | Decrypt supported ciphertext. |
| `kms:DescribeKey` | View key information. |
| `kms:GenerateDataKey` | Generate a data key for encryption. |
| `kms:GetKeyPolicy` | Retrieve the key policy. |

The actual operations available depend on the key policy and other applicable permissions.

![KMS Key Policy](screenshots/ss18.png)

### Step 8 – Enable KMS Encryption in Amazon S3

Amazon S3 supports server-side encryption using AWS KMS keys, known as SSE-KMS.

For this example, use an approved training bucket.

1. Open the Amazon S3 console.
2. Select the training bucket.
3. Navigate to the **Properties** tab.
4. Locate **Default encryption**.
5. Click on **Edit**.
6. Select **SSE-KMS** as the encryption type.
7. Choose the customer managed KMS key created earlier.
8. Save the changes.

The S3 bucket and KMS key must be in the same AWS region.

The default encryption setting applies to new objects uploaded without an overriding encryption setting. It does not automatically re-encrypt existing objects.

![S3 Default Encryption](screenshots/ss19.png)

### Step 9 – Upload a Sample File

To verify the encryption configuration, upload a non-sensitive sample file to the training bucket.

1. Open the S3 bucket.
2. Select the **Objects** tab.
3. Click on **Upload**.
4. Select a sample file.
5. Review the upload settings.
6. Upload the file.

![Upload Sample File](screenshots/ss20.png)

### Step 10 – Verify Object Encryption

After uploading the sample file:

1. Open the uploaded object.
2. Navigate to **Properties**.
3. Locate the server-side encryption details.
4. Confirm that the encryption type is SSE-KMS.
5. Verify the KMS key ARN or identifier.

This confirms that the uploaded object is encrypted using the selected KMS key.

![Verify Object Encryption](screenshots/ss21.png)

## 28. Working of KMS Encryption with Amazon S3

The basic encryption process can be represented as follows:

```text
User Uploads a File
        |
        v
Amazon S3
        |
        v
AWS KMS Key
        |
        v
Data Key Generation
        |
        v
S3 Encrypts the File Using the Data Key
        |
        v
Encrypted Object Stored in S3
```

The data key is protected by the KMS key, and the encrypted data key is stored with the encrypted object.

When an authorized user requests the object, S3 can use KMS to decrypt the data key and then decrypt the object.

## 29. Security Precautions

- Use customer managed keys when additional control over key permissions is required.
- Grant only the permissions necessary for each user or role.
- Separate key administration from key usage where appropriate.
- Do not share sensitive information in screenshots.
- Avoid disabling or scheduling deletion of keys that protect required data.
- Use non-sensitive sample files for training.
- Remove unnecessary lab resources when the exercise is complete, following the trainer's instructions.

## 30. Conclusion

The Day 17 practical demonstrates how AWS KMS can be used to create and manage encryption keys.

We explored customer managed keys, key aliases, key administrators, key users and key policies. We also examined how a KMS key can be integrated with Amazon S3 to protect uploaded objects using server-side encryption.

Together with the Day 16 IAM role practical, this helped explain the relationship between access permissions and data protection in AWS.
