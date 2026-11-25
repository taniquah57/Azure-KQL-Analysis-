# Azure Network Analytics – Traffic Monitoring & Threat Investigation

## Project Overview

This hands-on lab explored Azure Network Analytics and its capabilities for monitoring virtual network traffic, identifying unusual communication patterns, and investigating potentially malicious activity.

### What I Did
- Monitored Azure Virtual Network traffic, reviewing inbound/outbound connections and allowed/denied activity.
- Used KQL to filter network traffic by IP address, port, and traffic type.
- Investigated suspicious IP addresses using VirusTotal.
- Explored NSG security rules to manage network traffic and block specified IP addresses.

## Project Objectives
- Understand inbound and outbound network traffic within an Azure Virtual Network (VNet).
- Analyze network connections, source and destination IP addresses, and data transfers.
- Apply KQL filters to investigate network activity.
- Explore IP reputation analysis and network access controls.

## Tools & Technologies
- Microsoft Azure
- Azure Network Analytics
- Network Security Groups (NSGs)
- Kusto Query Language (KQL)
- VirusTotal

## Investigation & Activities

### 1. Network Traffic Monitoring
Reviewed network traffic over a selected timeframe, examining allowed and denied connections, inbound and outbound communication, IP addresses, ports, and data transfers.

### 2. KQL Query Analysis
Used KQL filtering techniques, including the `where` operator, to narrow results and investigate specific IP addresses, ports, and traffic types.

Queried NTANetAnalytics where SrcPublicIps contains "121.37.128.117"

<img width="975" height="425" alt="image" src="https://github.com/user-attachments/assets/99abdaf0-d5e8-441c-b60c-25c5e05ce30a" />

### 3. IP Address Investigation
Explored VirusTotal to research suspicious IP addresses and assess their reputation for potential malicious activity.

<img width="1867" height="752" alt="image" src="https://github.com/user-attachments/assets/ee0dd756-c93d-4829-8d54-ad2b027633a7" />


### 4. Network Security Group Configuration
Reviewed inbound and outbound NSG security rules. Practiced configuring Deny rules for specified IP addresses and assigning rule priorities to restrict unwanted traffic.

<img width="719" height="658" alt="image" src="https://github.com/user-attachments/assets/4f82ed51-7dab-4dfe-a0f8-baf126e6bf67" />

## Skills Demonstrated

Azure Network Security | Network Traffic Analysis | KQL | Threat Investigation | IP Reputation Analysis | NSG Configuration | Inbound & Outbound Traffic Management

## What I learned 

- Analyze inbound and outbound network traffic to understand communication between systems.

- Use KQL queries to filter network activity and investigate specific source IP addresses.

- Identify allowed and denied network connections and understand how they relate to network security.

- Investigate unfamiliar IP addresses using VirusTotal to assess their reputation.

- Understand how Network Security Groups (NSGs) control network access through inbound and outbound security rules.

- Configure deny rules and apply rule priorities to restrict unwanted network traffic.

- Recognize the importance of monitoring network activity and identifying unusual communication patterns.

