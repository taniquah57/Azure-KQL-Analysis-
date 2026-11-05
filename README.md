# Azure-KQL-Analysis-
Azure Network Analytics allows you to view network traffic within a Virtual Network (VNet) over a selected timeframe. The query results show allowed and denied traffic, inbound and outbound communication, source and destination IP addresses, ports, packets, and bytes transferred. This information helps identify unusual or potentially malicious network activity.
You can use KQL filters such as "| where" to narrow query results by IP address, port, or traffic type. If you identify a suspicious IP address, you can investigate its reputation using VirusTotal to determine whether it has been associated with malicious activity.
Network Security Groups (NSGs) control traffic entering and leaving Azure resources. Inbound rules manage incoming traffic, while outbound rules manage outgoing traffic. To block a suspicious IP address, you can add a security rule, enter the IP address, select Deny, assign a priority, and save the rule.
Key takeaway: Queries help monitor traffic, KQL filters results, VirusTotal investigates suspicious IP addresses, and NSGs control which network traffic is allowed or blocked.<img width="975" height="425" alt="image" src="https://github.com/user-attachments/assets/99abdaf0-d5e8-441c-b60c-25c5e05ce30a" />
<img width="975" height="427" alt="image" src="https://github.com/user-attachments/assets/abacd066-2ebf-473c-aa23-b3bdc698fa14" />

<img width="719" height="658" alt="image" src="https://github.com/user-attachments/assets/4f82ed51-7dab-4dfe-a0f8-baf126e6bf67" />
<img width="813" height="190" alt="image" src="https://github.com/user-attachments/assets/afe7faa7-6be4-4be2-92f9-447825877c3b" />
