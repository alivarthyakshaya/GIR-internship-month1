#### Name: Alivarthy Akshaya
#### Student ID: STU-00057
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# Day 2 – EC2 Pricing, Spot Instances

## EC2 Pricing Models

<img width="1012" height="527" alt="image" src="https://github.com/user-attachments/assets/60b5d08b-2f8e-4504-8c9f-90a125dfa118" />

1. **On-Demand:** No long-term commitment. Pay only for what you use. Linux/Ubuntu instances are billed per second with a 60-second minimum.
2. **Spot:** Offers up to 90% discount using spare AWS capacity. AWS can interrupt instances with a 2-minute warning.
3. **Reserved Instances:** Offers up to 72% discount with a 1-year or 3-year commitment. Payment options include All Upfront, Partial Upfront, and No Upfront.
4. **Savings Plans:** Offers up to 72% discount with a 1-year or 3-year commitment based on fixed hourly spending. Compute Plans cover EC2, Fargate, and Lambda, while EC2 Instance Plans cover only EC2.

## Steps to Launch a Spot Instance

1. Navigate to **EC2** and click **Launch Instance**.
2. Enter a name (e.g., `Spot-Instance`) and select **Ubuntu** as the AMI.
3. Choose an instance type (e.g., `t3.micro`) and select the existing `.pem` key pair.
4. Configure network settings using the existing Security Group (SSH from My IP) and enable Auto-assign Public IP.
5. Under **Advanced Details**, select **Spot** as the Purchasing Option, choose **One-time**, and leave the maximum price optional.
6. Review the configuration and click **Launch Instance**.

## Practical Implementation

### Step-1
<img width="1245" height="987" alt="WhatsApp Image 2026-12-11 at 2 48 29 PM" src="https://github.com/user-attachments/assets/eb780c72-955a-49e6-8dd3-dde5a01edf4a" />

### Step-2
<img width="1246" height="981" alt="WhatsApp Image 2026-12-11 at 2 48 30 PM" src="https://github.com/user-attachments/assets/1e6e17d1-4479-4882-9007-c4b593e802c7" />

### Step-3
<img width="1217" height="725" alt="WhatsApp Image 2026-12-11 at 2 48 30 PM (1)" src="https://github.com/user-attachments/assets/2ff06c62-037f-4ce4-bfdd-adf4f474e7f7" />

### Step-4
<img width="1600" height="859" alt="WhatsApp Image 2026-12-11 at 2 48 31 PM" src="https://github.com/user-attachments/assets/441b80f8-8f7f-46e3-82c4-cafbc54046a2" />

### Step-5
<img width="1280" height="60" alt="WhatsApp Image 2026-12-11 at 2 48 31 PM (1)" src="https://github.com/user-attachments/assets/236cb3c1-14e8-4a30-aa26-669abe14bdcb" />


## Conclusion
Learned about Amazon EC2 pricing models and their benefits. Also gained practical knowledge of launching an EC2 Spot Instance by configuring the AMI, instance type, key pair, and security group through the AWS Management Console.
