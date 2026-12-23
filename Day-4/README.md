#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 5 – Amazon VPC (Virtual Private Cloud)

## 1. Overview and Objectives

The objective of this session is to understand Amazon Virtual Private Cloud (VPC) and how networking is configured in AWS.

Amazon VPC provides a private and logically isolated network environment where AWS resources can communicate securely.

The topics covered include:

- Introduction to Amazon VPC.
- Understanding IP addresses and CIDR blocks.
- Public and private subnets.
- Internet Gateway and NAT Gateway.
- Route tables and network routing.
- Security Groups and Network ACLs.
- VPC connectivity and network security.

## 2. Introduction to Amazon VPC

Amazon Virtual Private Cloud (Amazon VPC) is an AWS service that allows users to create their own logically isolated virtual network within the AWS Cloud.

<<<<<<< HEAD
<img width="1192" height="567" alt="image" src="https://github.com/user-attachments/assets/706cfdae-b95e-407e-831b-f1767b6e4722" />


### Why is Version Control Important?
=======
It provides control over network configuration, including IP address ranges, subnets, routing and security settings.
>>>>>>> efc3bbd (Swap day-4 and day-5 folders)

AWS resources such as EC2 instances can be launched inside a VPC.

### Why do we use VPC?

- Provides an isolated networking environment.
- Allows control over incoming and outgoing traffic.
- Helps organize resources into public and private networks.
- Supports secure communication between AWS resources.
- Provides connectivity to the internet and other networks.

## 3. Important Components of VPC

A VPC consists of several networking components that work together.

| Component | Purpose |
|---|---|
| VPC | Provides an isolated virtual network. |
| Subnet | Divides a VPC into smaller network sections. |
| CIDR Block | Defines the IP address range of a network. |
| Route Table | Determines where network traffic should go. |
| Internet Gateway | Enables communication between a VPC and the internet. |
| NAT Gateway | Allows private subnet resources to initiate internet connections. |
| Security Group | Controls traffic at the resource or network interface level. |
| Network ACL | Controls traffic entering and leaving a subnet. |

## 4. IP Addressing and CIDR Blocks

An IP address is a numerical address assigned to a device or network interface to identify it within a network.

AWS VPC uses IP address ranges to manage communication between resources.

### What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

It is a method used to represent IP address ranges using an IP address followed by a prefix length.

**Example:**

```text
10.0.0.0/16
```

In this example:

- `10.0.0.0` represents the network address.
- `/16` represents the network prefix length.
- The prefix determines how many bits are reserved for the network portion.

### Common CIDR Examples

| CIDR Block | Number of IPv4 Addresses |
|---|---:|
| `10.0.0.0/16` | 65,536 |
| `10.0.0.0/24` | 256 |
| `10.0.0.0/25` | 128 |
| `10.0.0.0/26` | 64 |

For an IPv4 subnet, AWS reserves five IP addresses, so the number available for resources is lower than the total number of addresses.

## 5. Understanding Subnets

A subnet is a smaller range of IP addresses created within a VPC.

Subnets help divide a network into separate sections and organize AWS resources based on their requirements.

A subnet must belong to a single Availability Zone.

### Types of Subnets

**A. Public Subnet**

A public subnet is a subnet whose associated route table has a route to an Internet Gateway.

Characteristics:

- Can support resources that need internet connectivity.
- Commonly used for web servers and public-facing applications.
- Resources need suitable public IP addressing and security rules for direct internet communication.

**B. Private Subnet**

A private subnet does not have a direct route to an Internet Gateway.

Characteristics:

- Used for resources that should not be directly accessible from the internet.
- Commonly used for databases and backend applications.
- Can use a NAT Gateway for outbound internet connectivity when required.

### Public Subnet vs Private Subnet

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway. | Does not have a direct route to an Internet Gateway. |
| Can host internet-facing resources. | Commonly hosts internal resources. |
| Can support direct internet communication with suitable IP and security settings. | Can use a NAT Gateway for outbound internet access. |
| Suitable for public web servers. | Suitable for databases and backend services. |

## 6. Internet Gateway (IGW)

An Internet Gateway is a VPC component that allows communication between resources in a VPC and the public internet.

It acts as a connection between the VPC and the internet.

### Main Functions

- Enables internet connectivity for eligible resources.
- Supports communication between public IP addresses and the internet.
- Performs network address translation for instances using public IPv4 addresses.
- Can be attached to a VPC.

**Important:** Attaching an Internet Gateway alone does not make a subnet public. The subnet's route table must also contain a route to the Internet Gateway.

### Example Route

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         Internet Gateway
```

Here, `0.0.0.0/0` represents all IPv4 destinations outside the VPC's local network.

## 7. NAT Gateway

NAT stands for Network Address Translation.

A NAT Gateway allows resources in a private subnet to initiate connections to external networks, such as the internet, without allowing unsolicited inbound internet connections to those resources.

### Features

- Provides outbound internet connectivity to private subnet resources.
- Prevents direct inbound internet connections initiated from outside.
- Uses an Elastic IP address when configured as a public NAT Gateway.
- Helps private resources download updates and access external services.

### Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Connects a VPC to the internet. | Provides outbound internet access for private resources. |
| Used by resources in public subnets. | Commonly used by resources in private subnets. |
| Supports inbound and outbound internet communication when routing and security allow it. | Does not allow unsolicited inbound connections to private resources. |

## 8. Route Tables

A route table is a collection of rules that determines how network traffic is directed from a subnet or gateway.

Each route contains:

- **Destination:** The IP address range where traffic is intended to go.
- **Target:** The next destination through which traffic should travel.

Every subnet must be associated with a route table. If no explicit association is made, the main route table is used.

### Types of Route Tables

**1. Main Route Table**

- Automatically created with a VPC.
- Used by subnets without an explicit route table association.
- Cannot be deleted.

**2. Custom Route Table**

- Created manually by the user.
- Can be associated with specific subnets.
- Provides greater control over network traffic.

### Example

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

The local route allows communication within the VPC, while the second route directs other IPv4 traffic to the Internet Gateway.

## 9. Security Groups

A Security Group acts as a virtual firewall that controls inbound and outbound traffic for associated AWS resources.

It is commonly used to control network access to EC2 instances.

### Important Characteristics

- Operates at the resource's network interface level.
- Supports inbound and outbound rules.
- Allows rules rather than explicit deny rules.
- Is stateful, meaning response traffic is automatically allowed.
- Can be associated with multiple resources.

### Common Security Group Rules

| Protocol | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote Linux server access. |
| HTTP | 80 | Web traffic. |
| HTTPS | 443 | Secure web traffic. |
| RDP | 3389 | Remote Windows desktop access. |

**Security Note:** Avoid allowing SSH or RDP access from `0.0.0.0/0` unless there is a specific requirement. Restrict access to trusted IP addresses whenever possible.

## 10. Network Access Control Lists (NACLs)

A Network Access Control List (NACL) is a security layer used to control traffic entering and leaving a subnet.

It acts as a firewall at the subnet level.

### Characteristics

- Applies to an entire subnet.
- Supports both Allow and Deny rules.
- Is stateless, so inbound and outbound traffic must be permitted separately.
- Uses numbered rules that are evaluated in ascending order.
- Each subnet is associated with one NACL at a time.

### Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Operates at the resource/network interface level. | Operates at the subnet level. |
| Supports allow rules only. | Supports allow and deny rules. |
| Stateful. | Stateless. |
| Return traffic is automatically allowed. | Return traffic must be explicitly allowed. |
| Can be associated with multiple resources. | Can be associated with multiple subnets. |

## 11. VPC Connectivity

Amazon VPC provides different methods to connect networks and AWS resources.

Some important connectivity options include:

**1. VPC Peering**

- Connects two VPCs privately.
- Allows resources in connected VPCs to communicate using private IP addresses.
- Does not require traffic to travel through the public internet.

**2. AWS Site-to-Site VPN**

- Establishes an encrypted connection between an on-premises network and an AWS VPC.
- Uses VPN tunnels for secure communication.

**3. AWS Transit Gateway**

- Acts as a central connection point.
- Connects multiple VPCs and on-premises networks.
- Simplifies network management in larger AWS environments.

## 12. Basic VPC Network Architecture

A typical AWS network can contain both public and private subnets.

Example architecture:

```text
                 Internet
                    |
                    |
             Internet Gateway
                    |
                    |
               AWS VPC
                    |
          ---------------------
          |                   |
          |                   |
     Public Subnet       Private Subnet
          |                   |
          |                   |
      EC2 Web Server      Database Server
          |
      NAT Gateway
          |
       Internet
```

The diagram represents the major components of a VPC. In an actual architecture, a NAT Gateway is placed in a public subnet, and private subnet route tables direct outbound internet traffic through it.

## 13. Practical Implementation

### Process 1 – Creating a VPC

**Step 1:** Clicked on Create VPC and selected the VPC only option.

<img width="1756" height="870" alt="Screenshot 2026-12-14 182822" src="https://github.com/user-attachments/assets/36e422fa-3f5f-4575-a71b-37fda6ff7421" />


**Step 2:** Entered a name for the VPC and configured the IPv4 CIDR block.

<img width="1350" height="585" alt="image" src="https://github.com/user-attachments/assets/5699dd27-6053-4162-b479-cc6bbace6479" />

**Step 3:** Reviewed the remaining settings and created the VPC.

<img width="1350" height="578" alt="image" src="https://github.com/user-attachments/assets/3aa50053-a83c-4597-9513-b2cf81d504b8" />


**Step 4:** Verified that the newly created VPC was available in the VPC dashboard.

<img width="1357" height="567" alt="image" src="https://github.com/user-attachments/assets/7f90d7a1-6e29-4f0e-91a9-de56247ff087" />


### Process 2 – Creating an Internet Gateway

**Step 6:** Opened Internet Gateways from the VPC navigation panel and Selected Create Internet Gateway.

<img width="1355" height="472" alt="image" src="https://github.com/user-attachments/assets/5f01f96b-8662-4cae-a261-5804c4ad77dd" />

**Step 7:** Enter a name for Internet Gateway.

**Step 8:** Created the Internet Gateway and opened its details.

<img width="1356" height="465" alt="image" src="https://github.com/user-attachments/assets/f2859e4f-5e34-4425-9282-487009716cf7" />

**Step 9:** Selected the Attach to VPC option and chose the VPC created earlier.

<img width="1345" height="493" alt="image" src="https://github.com/user-attachments/assets/3eec3069-9be3-4f01-9023-933c9666608c" />

**Step 10:** Attached the Internet Gateway and verified its status.

<img width="1355" height="460" alt="image" src="https://github.com/user-attachments/assets/6ad160db-7383-40d0-9de0-6ae16ff87454" />


### Process 3 – Creating Subnets

**Step 11:** Navigated to the Subnets section and selected Create Subnet.

<img width="1351" height="401" alt="image" src="https://github.com/user-attachments/assets/21c81082-ecfb-4fa9-be43-46eadf13c614" />

**Step 12:** Selected the previously created VPC.

**Step 13:** Entered the subnet name, selected the Availability Zone and provided the IPv4 CIDR block.

<img width="1345" height="557" alt="image" src="https://github.com/user-attachments/assets/4ec812d4-01f5-4c50-b4ff-3c4c821daf5f" />

**Step 14:** Used Add new subnet to configure additional subnets.

<img width="1357" height="563" alt="image" src="https://github.com/user-attachments/assets/25416b53-6cc6-48fc-a75e-f7db4a0f6ca4" />

**Step 15:** Created the required public and private subnets.

<img width="1338" height="565" alt="image" src="https://github.com/user-attachments/assets/8fb9b6c9-aa91-4d33-b9b3-08ff67caa390" />

**Step 16:** Verified that all the created subnets appeared in the subnet list.

<img width="1356" height="487" alt="image" src="https://github.com/user-attachments/assets/cf829f54-3217-4035-b8d7-0cc6c1954a63" />

### Activity 4 – Creating Route Tables

**Step 17:** Opened the Route Tables section from the VPC dashboard.

<img width="1348" height="366" alt="image" src="https://github.com/user-attachments/assets/6e3fa44a-7acb-4727-a68c-9d22f672d916" />

**Step 18:** Selected Create Route Table and entered a name.

<img width="1337" height="577" alt="image" src="https://github.com/user-attachments/assets/0da54637-4414-469b-bb72-7aae42bfec73" />


**Step 19:** Associated the route table with the created VPC.

<img width="1352" height="250" alt="image" src="https://github.com/user-attachments/assets/9857c833-c172-49f9-8d3a-02d9c09d325e" />


**Step 20:** Created the route table and checked its details.

<img width="1348" height="390" alt="image" src="https://github.com/user-attachments/assets/2c27b9a7-b549-448c-9d14-5fd55715bc4d" />


### Process 5 – Configuring Routes

**Step 21:** Selected the newly created route table and opened the Routes tab.

**Step 22:** Clicked Edit Routes to modify the routing configuration.

<img width="1350" height="572" alt="image" src="https://github.com/user-attachments/assets/5c2d7e1b-eca3-45ef-b6a0-636736fe1397" />


**Step 23:** Added a route for internet traffic and selected the Internet Gateway as the target.

<img width="1345" height="480" alt="image" src="https://github.com/user-attachments/assets/2eb9da64-be68-4cb4-81a9-364c8dae5e45" />


**Step 24:** Saved the route changes and verified that the route was active.

<img width="1341" height="572" alt="image" src="https://github.com/user-attachments/assets/76eea8be-e2f1-4a4d-bde8-81f4a77c0ff3" />


### Process 6 – Subnet Associations

**Step 25:** Opened the Subnet Associations tab in the route table.

**Step 26:** Selected Edit Subnet Associations.

<img width="1368" height="528" alt="image" src="https://github.com/user-attachments/assets/57fec116-a4b2-4165-a550-6f031b8b1cb5" />


**Step 27:** Chose the required subnets from the available subnet list.

<img width="1352" height="530" alt="image" src="https://github.com/user-attachments/assets/6ad028a7-0dc3-411e-a21c-5b6033e3d0dd" />


**Step 28:** Saved the associations and checked whether the selected subnets were displayed correctly.


## 3. Launching an EC2 Instance

### Process 7 – Opening EC2

**Step 29:** Searched for EC2 in the AWS Console and opened the service.

**Step 30:** Selected Launch Instance from the EC2 dashboard.

### Process 8 – Configuring the Instance

**Step 31:** Entered a name for the EC2 instance.

**Step 32:** Selected an operating system image from the available AMIs.

<img width="1338" height="577" alt="image" src="https://github.com/user-attachments/assets/f889186a-4987-4bf4-9c68-dc2330faaa0a" />


**Step 33:** Chose the required instance type.

**Step 34:** Selected an existing key pair for connecting to the instance.

<img width="1325" height="541" alt="image" src="https://github.com/user-attachments/assets/9d32968e-d234-4f1f-983b-13d0d818f315" />


### Process 9 – Network Configuration

**Step 35:** Opened the Network Settings section and selected Edit.

**Step 36:** Selected the previously created VPC and the required subnet.

**Step 37:** Configured Auto-assign Public IP as enabled.

**Step 38:** Reviewed the security group and inbound traffic settings.

<img width="867" height="523" alt="image" src="https://github.com/user-attachments/assets/24018eae-5b06-40f0-80bf-39a4e7627587" />

### Process 10 – Storage and Launch

**Step 39:** Checked the storage configuration and reviewed the instance summary.

**Step 40:** Clicked Launch Instance to start the EC2 instance.

<img width="1322" height="475" alt="image" src="https://github.com/user-attachments/assets/543d50d6-1408-4497-97c2-ab3c7803c77e" />

**Step 41:** Verified the successful launch message and checked the instance status.


### Process 11 – Connecting to the Instance

**Step 42:** Selected the running EC2 instance and opened the Connect option.

<img width="1353" height="326" alt="image" src="https://github.com/user-attachments/assets/8d98f9b6-bfc1-407a-8e47-8184298fddfb" />

**Step 43:** Viewed the EC2 Instance Connect details and connection instructions.

<img width="1338" height="642" alt="Screenshot 2026-12-19 092431" src="https://github.com/user-attachments/assets/03f85183-fcf5-4e9b-9e68-903e1971d854" />

#

<img width="591" height="220" alt="image" src="https://github.com/user-attachments/assets/669aa181-b182-4b0e-b9a3-baad1f73b9c1" />



## 14. Conclusion

Amazon VPC provides the networking foundation for deploying resources securely in AWS. It allows users to design isolated networks, manage IP address ranges, configure subnets and control communication between resources. Understanding gateways, route tables, Security Groups and Network ACLs is essential for building secure and well-organized cloud infrastructure.
