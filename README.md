\# Introduction to Amazon VPC



\*\*AWS Skill Builder | Hands-on Networking Lab\*\*



\## Project Overview



This repository documents my practical completion of the AWS Skill Builder lab: Introduction to Amazon Virtual Private Cloud (VPC).



The lab focused on creating a VPC and understanding AWS networking components, subnet design, routing, and network security.



\## Lab Configuration



| Property | Configuration |

|---|---|

| Cloud Provider | Amazon Web Services |

| Service | Amazon VPC |

| VPC Name | project-vpc |

| Region | us-west-2 |

| VPC CIDR | 10.0.0.0/16 |

| Availability Zones | 1 |

| Public Subnets | 1 |

| Private Subnets | 1 |

| NAT Gateways | 1 |



\## Architecture



```text

&#x20;                 INTERNET

&#x20;                    |

&#x20;             Internet Gateway

&#x20;                    |

&#x20;         +----------------------+

&#x20;         |      project-vpc     |

&#x20;         |    10.0.0.0/16       |

&#x20;         |                      |

&#x20;         |   PUBLIC SUBNET      |

&#x20;         |   10.0.25.0/24       |

&#x20;         |        |             |

&#x20;         |    NAT Gateway       |

&#x20;         |        |             |

&#x20;         |   PRIVATE SUBNET     |

&#x20;         |   10.0.50.0/24       |

&#x20;         +----------------------+

```



\## AWS Services and Concepts Explored



1\. \*\*Amazon VPC:\*\* Created an isolated virtual network.

2\. \*\*Subnets:\*\* Explored public and private subnet organization.

3\. \*\*Internet Gateway:\*\* Studied internet connectivity for public subnet resources.

4\. \*\*NAT Gateway:\*\* Studied outbound internet connectivity for private subnet resources.

5\. \*\*Route Tables:\*\* Explored local routes and default routes.

6\. \*\*Network ACLs:\*\* Studied subnet-level stateless traffic filtering.

7\. \*\*Security Groups:\*\* Explored stateful resource-level traffic filtering.



\## Practical Evidence



\### VPC Creation

!\[VPC Created](screenshots/01-vpc-creation/01-vpc-created.jpeg)



\### VPC Components

!\[VPC Details](screenshots/02-vpc-components/02-vpc-list-and-details.jpeg)



!\[Internet Gateway](screenshots/02-vpc-components/03-internet-gateway.jpeg)



!\[NAT Gateway](screenshots/02-vpc-components/04-nat-gateway.jpeg)



\### Subnet Routing

!\[Public Subnet Routing](screenshots/03-subnets-and-routing/05-public-subnet-routing.jpeg)



!\[Private Subnet Routing](screenshots/03-subnets-and-routing/06-private-subnet-routing.jpeg)



\### Network Security

!\[Security Group](screenshots/04-network-security/07-security-group.jpeg)



\## Learning Outcomes



\- Creating and exploring an AWS VPC.

\- Understanding IPv4 CIDR addressing.

\- Differentiating public and private subnets.

\- Understanding Internet Gateway and NAT Gateway.

\- Reading and interpreting route tables.

\- Understanding Network ACLs and Security Groups.

\- Differentiating stateful and stateless filtering.



\## Completion



\- Lab: Introduction to Amazon VPC

\- Practical work: Completed

\- Certificate: Earned

\- Lab environment: Ended



\*\*Certificate link:\*\* To be added.



\## Repository Structure



```text

Introduction-to-Amazon-VPC/

├── screenshots/

│   ├── 01-vpc-creation/

│   ├── 02-vpc-components/

│   ├── 03-subnets-and-routing/

│   ├── 04-network-security/

│   └── 05-completion/

├── notes/

│   └── vpc-lab-notes.txt

└── README.md

```



\## Scope



This repository documents a guided learning lab, not a production deployment. No EC2 application workload was deployed during this exercise.

