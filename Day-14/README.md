

#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Internship: DevSecOps
#### Organization: GIR Technologies

# Day 14 – AWS NAT Gateway and Network Configuration

## 1. Introduction to NAT Gateway

A NAT (Network Address Translation) Gateway is an AWS networking service that enables instances in a private subnet to establish outbound connections to the internet without being directly exposed to incoming internet traffic.

It is useful when private resources need to download software updates, access external websites, or communicate with online services while remaining inaccessible through direct internet connections.

## 2. AWS Networking Components

### Virtual Private Cloud (VPC)

A VPC is an isolated virtual network in AWS where cloud resources such as EC2 instances can be deployed. It provides control over IP address ranges, subnet creation, routing, and network connectivity.

### Public Subnet

A public subnet is a subnet whose associated route table contains a route to an Internet Gateway. Resources in this subnet can communicate with the internet when the required public IP address and network permissions are configured.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway. Resources placed inside it are not directly reachable from the public internet. A NAT Gateway can provide these resources with outbound internet connectivity.

### Internet Gateway (IGW)

An Internet Gateway connects a VPC to the public internet. It is attached to the VPC and is commonly used to provide internet connectivity to resources in public subnets.

### NAT Gateway

A NAT Gateway enables resources in private subnets to initiate connections to external internet services. It is deployed in a public subnet and uses an Elastic IP address for internet communication.

### Elastic IP Address

An Elastic IP is a static public IPv4 address provided by AWS. It can be allocated and associated with a NAT Gateway to provide a consistent public address for outbound traffic.

### Route Tables

Route tables contain routing rules that determine where network traffic should be sent.

Two route tables were used in this practical:

- **Public Route Table:** Directs internet-bound traffic through the Internet Gateway.
- **Private Route Table:** Directs internet-bound traffic through the NAT Gateway.

## 3. Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Connects a VPC to the internet. | Provides outbound internet access to private resources. |
| Commonly used by public subnets. | Commonly used by private subnets. |
| Attached directly to a VPC. | Created inside a public subnet. |
| Supports internet communication in both directions when routing and security rules permit it. | Allows private instances to initiate outbound connections without accepting unsolicited inbound connections. |

## 4. Practical Implementation

### Step 1: Creating a VPC

Opened the AWS VPC console and created a new Virtual Private Cloud. This VPC served as the network environment for configuring the public and private subnets.

<img width="1182" height="962" alt="1" src="https://github.com/user-attachments/assets/6ab71b32-529d-4df3-b14e-8aad54ae9e53" />

#

<img width="1897" height="841" alt="2" src="https://github.com/user-attachments/assets/576f0415-f060-4837-97c3-ee8249e6a1ab" />

#

<img width="1912" height="836" alt="3" src="https://github.com/user-attachments/assets/6a0f6047-916b-4522-8942-38754a6988c0" />

#

<img width="1837" height="917" alt="4" src="https://github.com/user-attachments/assets/88f5b518-c1cf-4832-9061-95f0f4ed03d8" />

#

<img width="1577" height="367" alt="5" src="https://github.com/user-attachments/assets/187497dc-f948-4034-a627-e2af0b51265f" />


### Step 2: Setting Up an Internet Gateway

Navigated to the Internet Gateways section in the VPC console and created a new Internet Gateway.

This component was required to establish communication between the VPC and the public internet.

<img width="1916" height="842" alt="Screenshot 2026-12-21 135055" src="https://github.com/user-attachments/assets/e1690264-9e3a-474b-8560-5078f581f572" />


### Step 3: Connecting the Internet Gateway to the VPC

Selected the newly created Internet Gateway and attached it to the VPC. This established the gateway connection required for public subnet internet access.

<img width="1912" height="668" alt="Screenshot 2026-12-21 135123" src="https://github.com/user-attachments/assets/ecff3e8c-03f9-4651-a687-c821e4929b46" />


### Step 4: Adding a Public Subnet

Created a subnet within the VPC to accommodate resources that require direct internet connectivity.

This subnet was designated as the public subnet.

<img width="1677" height="918" alt="Screenshot 2026-12-21 135344" src="https://github.com/user-attachments/assets/e9d61aac-8d67-438e-bc11-b807373b46ff" />


### Step 5: Adding a Private Subnet

Created another subnet in the same VPC for resources that should not have direct internet access.

This subnet was designated as the private subnet.

<img width="1353" height="546" alt="image" src="https://github.com/user-attachments/assets/01e3fb0f-86e9-471d-8e06-bb4453c4665e" />


### Step 6: Creating the Public Route Table

Created a separate route table to manage the traffic originating from the public subnet.

This route table was used to define the internet connectivity path for public resources.

<img width="1890" height="698" alt="Screenshot 2026-12-21 140329" src="https://github.com/user-attachments/assets/af12d92d-07b6-4902-9179-b39a95fa2020" />


### Step 7: Adding the Internet Gateway Route

Opened the public route table and added an internet-bound route with the Internet Gateway as its target.

The route directs traffic destined for external networks through the Internet Gateway.

<img width="1917" height="971" alt="Screenshot 2026-12-21 140519" src="https://github.com/user-attachments/assets/13ee1fe2-726d-4a17-b590-16fd13c8226f" />

#

<img width="1911" height="590" alt="Screenshot 2026-12-21 140543" src="https://github.com/user-attachments/assets/9113b59c-3ba0-4751-9a90-1f75623f9622" />


### Step 8: Associating the Public Subnet

Associated the public subnet with the newly configured public route table.

This ensured that resources in the public subnet used the route configured for Internet Gateway connectivity.

<img width="1916" height="967" alt="Screenshot 2026-12-21 140608" src="https://github.com/user-attachments/assets/10ef5d62-e862-4fe8-8527-aa15fc876c8b" />

#

<img width="1911" height="717" alt="Screenshot 2026-12-21 140624" src="https://github.com/user-attachments/assets/acf7f2e3-792d-4221-8bb4-5cedf9a8e745" />


### Step 9: Creating the Private Route Table

Created another route table specifically for the private subnet.

It was kept separate from the public route table so that private network traffic could follow a different routing path.

<img width="1897" height="876" alt="Screenshot 2026-12-21 140704" src="https://github.com/user-attachments/assets/8886bd41-eed9-4153-89db-5cc3dc098eeb" />


### Step 10: Deploying a NAT Gateway

Created a NAT Gateway and selected the public subnet as its location. Allocated an Elastic IP address and associated it with the NAT Gateway.

This gateway acts as the outbound internet access point for resources in the private subnet.

<img width="1908" height="767" alt="Screenshot 2026-12-21 140737" src="https://github.com/user-attachments/assets/3aeb43d3-bac5-40e9-82e9-bb7d12fd5d0a" />

#

<img width="1917" height="932" alt="Screenshot 2026-12-21 140826" src="https://github.com/user-attachments/assets/f47cffce-ae83-4f87-9715-67609c9fe776" />



### Step 11: Configuring the Private Route Table

Updated the private route table by adding an internet-bound route with the NAT Gateway as the target.

This configuration allows private instances to send external traffic through the NAT Gateway.

<img width="1917" height="570" alt="Screenshot 2026-12-21 140914" src="https://github.com/user-attachments/assets/a4b96eef-b20a-4794-b661-c7749cfa67c1" />


### Step 12: Associating the Private Subnet

Associated the private subnet with the private route table.

After this association, resources inside the private subnet could use the NAT Gateway route for outbound internet connectivity.

<img width="1911" height="940" alt="Screenshot 2026-12-21 140935" src="https://github.com/user-attachments/assets/73b53d6a-f3b8-4d42-b88b-491646f936c4" />

#

<img width="1902" height="600" alt="Screenshot 2026-12-21 140952" src="https://github.com/user-attachments/assets/c4c7f365-c102-4123-a586-633720e745f0" />


### Step 13: Launching an EC2 Instance in the Public Subnet

Created an EC2 instance and selected the public subnet during network configuration.

This instance was used to verify public internet connectivity and provide a connection point for accessing the private instance.

<img width="1887" height="921" alt="Screenshot 2026-12-21 141033" src="https://github.com/user-attachments/assets/af6869e4-b39c-4231-bbdc-cba1086891e4" />

#

<img width="1857" height="842" alt="Screenshot 2026-12-21 141116" src="https://github.com/user-attachments/assets/117fe573-b633-45db-8a9b-d574a855071c" />


### Step 14: Launching an EC2 Instance in the Private Subnet

Launched another EC2 instance inside the private subnet.

This instance was configured to use the NAT Gateway for outbound internet communication rather than connecting directly to an Internet Gateway.

<img width="1905" height="892" alt="Screenshot 2026-12-21 141213" src="https://github.com/user-attachments/assets/23a03de9-2d0b-41ad-9cc2-64b2b6e2b592" />

#

<img width="1885" height="940" alt="Screenshot 2026-12-21 141251" src="https://github.com/user-attachments/assets/2aded787-4d14-477e-9e3a-dbca5cb0a597" />



### Step 15: Connecting to the Public EC2 Instance

Opened Git Bash and established an SSH connection to the public EC2 instance using the required PEM key.

After connecting, the Ubuntu terminal displayed the instance's private IP address:

```text
10.0.0.124
```

<img width="1316" height="1143" alt="Screenshot 2026-12-21 141810" src="https://github.com/user-attachments/assets/9858ace4-6452-4e38-b1a0-7cea37ac4c2e" />


### Step 16: Checking Internet Connectivity from the Public Instance

Executed the ping command to test whether the public EC2 instance could communicate with an external internet host.

```bash
ping google.com
```

Received successful responses, confirming that the public instance had internet connectivity.

<img width="1316" height="1143" alt="Screenshot 2026-12-21 141810" src="https://github.com/user-attachments/assets/4d3f96eb-541f-4fd9-9d27-5c91e0ef130f" />


### Step 17: Preparing the PEM Key for Private Instance Access

Opened another Git Bash terminal and prepared the PEM key file required to connect to the private EC2 instance.

Used the following commands to inspect, create or edit, and verify the key file:

```bash
cat AWS.pem
nano AWS.pem
ls -l AWS.pem
```

The key content was placed in the file so it could be used for the SSH connection to the private instance.

**Security note:** Never upload a private PEM key to GitHub or share its contents publicly. Use secure file transfer or SSH agent forwarding where appropriate instead of copying private key contents into public locations.

<img width="765" height="638" alt="Screenshot 2026-12-21 141857" src="https://github.com/user-attachments/assets/70f5a990-abb8-4000-a7f7-46d8b7d9825e" />


### Step 18: Connecting to the Private EC2 Instance

Used the prepared PEM key to establish an SSH connection to the private EC2 instance.

After the connection was successful, the Ubuntu terminal displayed the private IP address:

```text
10.0.0.140
```

<img width="947" height="381" alt="Screenshot 2026-12-21 143137" src="https://github.com/user-attachments/assets/b179ad5b-d41a-49da-88a7-9bbce8e77e10" />


### Step 19: Verifying Internet Access from the Private Instance

Finally, executed the same connectivity test from the private EC2 instance.

```bash
ping google.com
```

The successful responses demonstrated that the private instance could access the internet through the NAT Gateway.

<img width="1003" height="1063" alt="Screenshot 2026-12-21 143217" src="https://github.com/user-attachments/assets/77f291f8-e26a-41a1-900e-ff1bb7d0fb80" />


## 5. Network Traffic Flow

The network configuration can be understood through the following communication paths.

### Public EC2 Instance

```text
Public EC2 Instance
        |
        v
Public Route Table
        |
        v
Internet Gateway
        |
        v
Internet
```

### Private EC2 Instance

```text
Private EC2 Instance
        |
        v
Private Route Table
        |
        v
NAT Gateway
        |
        v
Internet Gateway
        |
        v
Internet
```

The public instance communicates through the Internet Gateway. The private instance sends its outbound traffic through the NAT Gateway, which allows it to access external services without providing direct inbound internet access.

## 6. Important Configuration Summary

| AWS Component | Role in the Practical |
|---|---|
| VPC | Provides the isolated network environment. |
| Public Subnet | Hosts the public EC2 instance and NAT Gateway. |
| Private Subnet | Hosts the private EC2 instance. |
| Internet Gateway | Provides internet connectivity to the VPC. |
| NAT Gateway | Enables outbound internet access for the private instance. |
| Elastic IP | Provides a static public IPv4 address to the NAT Gateway. |
| Public Route Table | Directs internet-bound traffic to the Internet Gateway. |
| Private Route Table | Directs internet-bound traffic to the NAT Gateway. |

## 7. Conclusion

This practical session covered the configuration of AWS networking using a VPC, public and private subnets, Internet Gateway, NAT Gateway, Elastic IP address, and route tables.

Created separate EC2 instances in the public and private subnets and tested their internet connectivity using the ping command. The tests demonstrated how the public instance accesses the internet through the Internet Gateway, while the private instance uses the NAT Gateway for outbound communication.

The exercise provided practical understanding of subnet isolation, traffic routing, and secure internet connectivity for private AWS resources.

