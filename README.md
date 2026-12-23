# Introduction to Amazon VPC

A hands-on AWS Skill Builder lab exploring Amazon Virtual Private Cloud (VPC), subnet architecture, internet connectivity, routing, and network security.

## Project Overview

This project documents my practical learning experience with Amazon VPC. I created and explored a VPC environment, configured public and private subnets, examined internet and NAT gateways, and reviewed routing and security configurations.

The objective was to understand how AWS networking components work together to build a logically isolated network in the AWS Cloud.

## Technologies and Services

- Amazon Virtual Private Cloud (VPC)
- Public and Private Subnets
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Security Groups
- Network Access Control Lists (NACLs)
- AWS Management Console

## Network Architecture

| Component          | Configuration  |
| ------------------ | -------------- |
| VPC Name           | `project-vpc`  |
| IPv4 CIDR          | `10.0.0.0/16`  |
| Availability Zones | 1              |
| Public Subnet      | `10.0.25.0/24` |
| Private Subnet     | `10.0.50.0/24` |
| Internet Gateway   | `project-igw`  |
| NAT Gateway        | Configured     |
| AWS Region         | `us-west-2`    |

## Architecture Diagram

```text
                    Internet
                       |
                       |
               Internet Gateway
                       |
                       |
                Public Subnet
                 10.0.25.0/24
                       |
                  NAT Gateway
                       |
                       |
                Private Subnet
                 10.0.50.0/24
                       |
                  Private Resources
```

_Conceptual diagram of the network architecture._

## Implementation Steps

### 1. Created a VPC

- Created a VPC named `project-vpc`.
- Configured the IPv4 CIDR block.
- Explored the VPC configuration and details.

### 2. Configured Subnets

- Created a public subnet.
- Created a private subnet.
- Explored subnet configuration and availability zones.

### 3. Configured Internet Connectivity

- Created and attached an Internet Gateway.
- Examined the NAT Gateway.
- Learned how public and private subnets access external networks.

### 4. Examined Routing

- Inspected public and private route tables.
- Explored routes and subnet associations.
- Learned how routing determines network traffic destinations.

### 5. Explored Network Security

- Examined Security Groups.
- Reviewed Network Access Control Lists (NACLs).
- Learned the difference between instance-level and subnet-level traffic controls.

## Screenshots

### VPC Creation

![VPC Created](screenshots/01-vpc-creation/01-vpc-created.jpeg)

### VPC Components

![VPC Details](screenshots/02-vpc-components/02-vpc-list-and-details.jpeg)

![Internet Gateway](screenshots/02-vpc-components/03-internet-gateway.jpeg)

![NAT Gateway](screenshots/02-vpc-components/04-nat-gateway.jpeg)

### Subnets and Routing

![Public Subnet Routing](screenshots/03-subnets-and-routing/05-public-subnet-routing.jpeg)

![Private Subnet Routing](screenshots/03-subnets-and-routing/06-private-subnet-routing.jpeg)

### Network Security

![Security Group](screenshots/04-network-security/07-security-group.jpeg)

## Key Learning Outcomes

After completing this lab, I gained practical experience with:

- Understanding VPCs and IP address ranges.
- Distinguishing public and private subnets.
- Understanding Internet Gateways and NAT Gateways.
- Understanding route tables and subnet associations.
- Exploring Security Groups and Network ACLs.
- Understanding the fundamentals of AWS network isolation and connectivity.

## Lab Information

- **Platform:** AWS Skill Builder
- **Lab:** Introduction to Amazon VPC
- **Lab Code:** SPL-84
- **Version:** 2.0.22
- **Status:** Completed
- **Region:** US West (Oregon) — `us-west-2`

## Important Note

This repository documents a completed educational lab. It does not represent a production deployment. The lab environment was ended after completion to avoid unnecessary AWS resource charges.

## Author

**Kiya Yilma**

Software Engineering Student | Aspiring Cloud & DevOps Engineer

GitHub: [@kiyayilma-dev](https://github.com/kiyayilma-dev)

---

_Learning AWS one practical project at a time._
