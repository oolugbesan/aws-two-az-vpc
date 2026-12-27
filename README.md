<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Two-AZ AWS VPC

**Project Link:** [View Project](https://nextwork.ai/projects/2144960b-d0bb-4f10-bba5-2f250d05d0eb)

**Author:** Busola Olugbesan

---

![](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/2144960b-d0bb-4f10-bba5-2f250d05d0eb_2l11f56b)

## Planning a Secure AWS Network

### Project goals and routing concepts

I'm building a two-AZ VPC with public and private subnets to understand how routing and traffic controls work.

### Verifying safe AWS access

In this step, I'm verifying my AWS account is eligible for this lab so I can complete all the steps cost-free and smoothly.

![Planning a Secure AWS Network](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/2144960b-d0bb-4f10-bba5-2f250d05d0eb_amu9sk6a)

## Building a Four-Subnet VPC Foundation

### Creating the VPC network layout

In this step, I'm setting up a custom VPC so that I can build four subnets across two Availability Zones, with a public and private subnet in each, so I can see how routing controls which resources can reach the internet and which stay private.

### Confirming the initial subnet routing

I observed all four subnets linked to the VPC's main route table in the Resource map, which shows they are still using the VPC's initial routing with only the local route and no internet route yet.

![Building a Four-Subnet VPC Foundation](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/img_1798172809515_ce885ffc.png)

## Making the Public Tier Internet-Routable

### Configuring public routing with an internet gateway

In this step, I'm configuring an internet gateway for the VPC so that I can create a public pathway for the public subnets, while preserving the private subnets' isolation.

![Making the Public Tier Internet-Routable](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/2144960b-d0bb-4f10-bba5-2f250d05d0eb_dx947vp6)

## Testing a Blocked Web Server Connection

### Launching a protected web server

In this step, I'm setting up security groups and launching a web server in the public subnet so that I can prove it stays unreachable until I open the correct HTTP rule.

![Testing a Blocked Web Server Connection](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/2144960b-d0bb-4f10-bba5-2f250d05d0eb_gpcda1jl)

### Understanding the timed-out HTTP request

I observed that routing works, since the server has a public route to the internet, but the security group blocks the request because there is no inbound rule allowing HTTP on port 80 yet.

![Testing a Blocked Web Server Connection](https://nextwork.ai/sparkling_brown_shy_kaka/uploads/2144960b-d0bb-4f10-bba5-2f250d05d0eb_h0po94l8)

## Opening the Correct Path to the Web Server

### Enabling the intended network path

In this step, I'm adding one inbound rule allowing HTTP on port 80 to the web server's security group so that the Apache page can load, while the private subnets stay private.

### How routing and security rules enabled HTTP access

The route table decided which subnets could reach the internet: public subnets got a route through the internet gateway, private subnets stayed local only. The security group decided whether HTTP traffic on port 80 was allowed to reach the server. Before the rule, the page timed out. After I added it, Apache responded and the page loaded.

## Reflecting on Network Security Skills

### Key AWS tools and networking concepts

The key tools I used include Amazon VPC, EC2, route tables, an internet gateway, security groups, and Apache HTTP Server. Key concepts I learnt include how routing decides which subnets can reach the internet, how security groups control which traffic can reach a server, and why a public subnet alone does not make a server reachable without the correct inbound rule.

### Project duration and challenges

This project took me approximately 1 hr 30 mins. The most challenging part was filling in the instance instructions correctly.

### Next learning goals

I did this project today to learn how to build and troubleshoot a two-AZ VPC with public and private subnets. Another skill I want to learn is how to detect and alert on security changes in AWS.
