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

The practical activities performed using the AWS Management Console will be documented in this section.

The following activities will be included:

- Exploring the default VPC.
- Creating a custom VPC.
- Configuring IPv4 CIDR blocks.
- Creating public and private subnets.
- Creating and attaching an Internet Gateway.
- Configuring route tables.
- Exploring Security Groups.
- Understanding Network ACLs.
- Examining VPC network connectivity.

*Screenshots and step-by-step practical explanations will be added after completing the activities.*

## 14. Conclusion

Amazon VPC provides the networking foundation for deploying resources securely in AWS. It allows users to design isolated networks, manage IP address ranges, configure subnets and control communication between resources. Understanding gateways, route tables, Security Groups and Network ACLs is essential for building secure and well-organized cloud infrastructure.
