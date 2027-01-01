# AWS VPC Infrastructure

## About this project

For this project, I have created a small AWS network using Terraform. The main idea is to keep internet-facing resources separate from internal resources. This is done by creating public and private subnets inside one Virtual Private Cloud (VPC).

I used Terraform because it lets me describe the AWS resources in code. It also makes the setup easier to repeat instead of creating every resource manually in the AWS Console.

## What I have included

- One VPC with the address range `10.0.0.0/16`
- Two public subnets
- Two private subnets
- An Internet Gateway
- A NAT Gateway with an Elastic IP
- Separate route tables for public and private subnets
- A security group with HTTP and HTTPS access rules

## How the network is arranged

The VPC is divided into four subnets:

| Subnet | CIDR range | Use |
|---|---|---|
| Public subnet 1 | 10.0.1.0/24 | Public-facing resources |
| Public subnet 2 | 10.0.2.0/24 | Public-facing resources in another Availability Zone |
| Private subnet 1 | 10.0.11.0/24 | Internal application resources |
| Private subnet 2 | 10.0.12.0/24 | Internal resources in another Availability Zone |

The public route table sends internet traffic to the Internet Gateway. The private route table sends outbound internet traffic to the NAT Gateway. This means resources in private subnets can start connections to the internet without needing public IP addresses.

## Architecture notes

1. **VPC:** The VPC is the main private network in AWS. I used `10.0.0.0/16` as its IPv4 range.
2. **Public subnets:** These subnets are configured to assign public IP addresses to resources launched in them. They use the Internet Gateway route.
3. **Private subnets:** These do not automatically assign public IP addresses. They use the NAT Gateway for outbound internet access.
4. **Internet Gateway:** It is attached to the VPC and provides the route used by public subnets to communicate with the internet.
5. **NAT Gateway:** It is placed in a public subnet. It allows private-subnet resources to make outbound connections, while preventing unsolicited inbound connections.
6. **Route tables:** Separate route tables keep the public and private subnet traffic paths clear.
7. **Security group:** The web security group allows HTTP on port 80 and HTTPS on port 443. It also allows outbound traffic. No EC2 instance is created in this project; the security group can be attached to a web server later.

## Why I chose this design

I used separate public and private subnets because not every resource should be directly reachable from the internet. A web-facing load balancer could be placed in a public subnet, while application servers or databases could stay in private subnets.

This is a basic learning setup. For a production system, I would consider using one NAT Gateway in each Availability Zone, adding VPC Flow Logs, and restricting security-group rules to only the required sources.

## Tools used

- Amazon Web Services (AWS)
- Amazon VPC
- Terraform
- HashiCorp Configuration Language (HCL)

## How to run the project

### Requirements

- An AWS account
- Terraform installed
- AWS CLI installed and configured with credentials that can create the required VPC resources

### Steps

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
terraform init
```

4. Check what Terraform plans to create:

```bash
terraform plan
```

5. Create the resources:

```bash
terraform apply
```

6. Type `yes` when Terraform asks for confirmation.
7. To see the resource IDs, run:

```bash
terraform output
```

When you have finished testing, remove the resources so that they do not continue to cost money:

```bash
terraform destroy
```

## Important cost note

A NAT Gateway and its Elastic IP can create AWS charges. This project uses one NAT Gateway to keep the learning setup simpler, but it is not a fully highly available design. Please check current AWS pricing and destroy the resources after testing.

## What I learned

While preparing this project, I learned how a VPC is divided into subnets, how route tables decide where network traffic goes, and why an Internet Gateway and NAT Gateway have different roles. I also got an introduction to Infrastructure as Code through Terraform.
