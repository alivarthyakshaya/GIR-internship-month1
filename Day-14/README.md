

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

**Screenshot:** VPC creation.

### Step 2: Setting Up an Internet Gateway

Navigated to the Internet Gateways section in the VPC console and created a new Internet Gateway.

This component was required to establish communication between the VPC and the public internet.

**Screenshot:** Internet Gateway creation.

### Step 3: Connecting the Internet Gateway to the VPC

Selected the newly created Internet Gateway and attached it to the VPC. This established the gateway connection required for public subnet internet access.

**Screenshot:** Internet Gateway attachment.

### Step 4: Adding a Public Subnet

Created a subnet within the VPC to accommodate resources that require direct internet connectivity.

This subnet was designated as the public subnet.

**Screenshot:** Public subnet configuration.

### Step 5: Adding a Private Subnet

Created another subnet in the same VPC for resources that should not have direct internet access.

This subnet was designated as the private subnet.

**Screenshot:** Private subnet configuration.

### Step 6: Creating the Public Route Table

Created a separate route table to manage the traffic originating from the public subnet.

This route table was used to define the internet connectivity path for public resources.

**Screenshot:** Public route table creation.

### Step 7: Adding the Internet Gateway Route

Opened the public route table and added an internet-bound route with the Internet Gateway as its target.

The route directs traffic destined for external networks through the Internet Gateway.

**Screenshot:** Public route configuration.

### Step 8: Associating the Public Subnet

Associated the public subnet with the newly configured public route table.

This ensured that resources in the public subnet used the route configured for Internet Gateway connectivity.

**Screenshot:** Public subnet route table association.

### Step 9: Creating the Private Route Table

Created another route table specifically for the private subnet.

It was kept separate from the public route table so that private network traffic could follow a different routing path.

**Screenshot:** Private route table creation.

### Step 10: Deploying a NAT Gateway

Created a NAT Gateway and selected the public subnet as its location. Allocated an Elastic IP address and associated it with the NAT Gateway.

This gateway acts as the outbound internet access point for resources in the private subnet.

**Screenshot:** NAT Gateway and Elastic IP configuration.

### Step 11: Configuring the Private Route Table

Updated the private route table by adding an internet-bound route with the NAT Gateway as the target.

This configuration allows private instances to send external traffic through the NAT Gateway.

**Screenshot:** Private route table NAT Gateway route.

### Step 12: Associating the Private Subnet

Associated the private subnet with the private route table.

After this association, resources inside the private subnet could use the NAT Gateway route for outbound internet connectivity.

**Screenshot:** Private subnet route table association.

### Step 13: Launching an EC2 Instance in the Public Subnet

Created an EC2 instance and selected the public subnet during network configuration.

This instance was used to verify public internet connectivity and provide a connection point for accessing the private instance.

**Screenshots:** Public EC2 instance configuration and launch.

### Step 14: Launching an EC2 Instance in the Private Subnet

Launched another EC2 instance inside the private subnet.

This instance was configured to use the NAT Gateway for outbound internet communication rather than connecting directly to an Internet Gateway.

**Screenshots:** Private EC2 instance configuration and launch.

### Step 15: Connecting to the Public EC2 Instance

Opened Git Bash and established an SSH connection to the public EC2 instance using the required PEM key.

After connecting, the Ubuntu terminal displayed the instance's private IP address:

```text
10.0.0.124
```

**Screenshot:** SSH connection to public EC2.

### Step 16: Checking Internet Connectivity from the Public Instance

Executed the ping command to test whether the public EC2 instance could communicate with an external internet host.

```bash
ping google.com
```

Received successful responses, confirming that the public instance had internet connectivity.

**Screenshot:** Successful ping from public EC2.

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

**Screenshots:** PEM key file preparation and file permissions.

### Step 18: Connecting to the Private EC2 Instance

Used the prepared PEM key to establish an SSH connection to the private EC2 instance.

After the connection was successful, the Ubuntu terminal displayed the private IP address:

```text
10.0.0.140
```

**Screenshot:** SSH connection to private EC2.

### Step 19: Verifying Internet Access from the Private Instance

Finally, executed the same connectivity test from the private EC2 instance.

```bash
ping google.com
```

The successful responses demonstrated that the private instance could access the internet through the NAT Gateway.

**Screenshot:** Successful ping from private EC2.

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

