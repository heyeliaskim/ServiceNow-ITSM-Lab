# ServiceNow IT Service Management Lab

## Overview

My background in technical instruction and instructional management involved troubleshooting technical issues, supporting staff and learners, documenting procedures, and coordinating escalations. This project applies that experience within a structured IT service management environment using ServiceNow.

Using the Active Directory infrastructure from my previous projects, I recreated common IT support incidents involving authentication, DNS, account lockouts, and resource access.

The project focuses on incident prioritization, technical investigation, escalation procedures, service level agreements, and knowledge management. It also demonstrates how automated approval workflows and role-based access controls support consistent and secure IT operations.

## Project Objectives

- Manage and resolve incidents throughout the ticket lifecycle.
- Configure assignment groups, escalation paths, and configuration items.
- Configure and test service level agreements.
- Automate service request approvals and manage resource access based on least privilege.
- Develop and publish technical knowledge base documentation.

## Tools and Technologies

- ServiceNow ITSM and Workflow Studio
- Windows Server 2022 and Windows 11 Pro
- Active Directory and RSAT
- PowerShell
- Wazuh SIEM
- VMware Workstation Pro

## Lab Environment

A ServiceNow Personal Developer Instance (PDI) was configured with employee accounts, assignment groups, role-based permissions, and configuration items representing the existing IT infrastructure.

**Assignment Groups**

- **IT Service Desk:** Incident triage and end-user support.
- **IT Infrastructure:** Server, network, and infrastructure support.
- **Identity and Access Management (IAM):** Account administration and resource access management.
- **Security Operations:** Security monitoring and incident investigation.

**Configuration Management Database (CMDB)**

Configuration items were created for the following systems and linked to their support groups.

- **DC01:** Windows Server 2022 domain controller and DNS server.
- **WIN11-01:** Domain-joined Windows 11 workstation.
- **Wazuh Server:** Ubuntu server responsible for security event collection and monitoring.

## Incident Management

Incidents were prioritized based on impact and urgency, linked to affected configuration items, and assigned to the appropriate support teams.

Work notes were used to document troubleshooting, and additional comments were used to communicate updates to employees. Saved filters were created for active, unassigned, and high-priority incidents.

<img width="2541" height="428" alt="incident-queue" src="https://github.com/user-attachments/assets/5cba9e72-5f80-4fd6-8d07-7c2582c6a5ce" />

### Incident 1: Forgotten Domain Password

A Sales employee reported being unable to log in to a domain workstation after forgetting their password.

After simulating identity verification, the employee's password was reset through Active Directory Users and Computers (ADUC) using a helpdesk account with delegated permissions.

The employee was required to change their password at the next logon. The incident was resolved after confirming the employee could log in.

### Incident 2: Active Directory Account Lockout

An HR employee reported being unable to log in after several failed authentication attempts.

The domain account lockout policy and the employee's account status were checked using PowerShell.

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADUser -Identity <username> -Properties LockedOut
```

To confirm the account lockout, Wazuh was used to search for Windows Security Event ID 4740 on the domain controller.

```
data.win.system.eventID: 4740 AND agent.name: DC01
```

<img width="2010" height="924" alt="account-lockout-investigation" src="https://github.com/user-attachments/assets/03410e42-a3f0-42f5-a1e7-c4fd14249a4c" />

The helpdesk account did not have permission to unlock domain accounts. The incident was escalated to IAM, where an authorized administrator unlocked the account.

### Incident 3: DNS Resolution Failure

A Finance employee reported being unable to access domain resources from WIN11-01.

To simulate the issue, WIN11-01 was configured to use an external DNS server (8.8.8.8) instead of the internal DNS server hosted on DC01.

The following commands were used to check the workstation's network configuration, DNS resolution, domain controller discovery, and LDAP connectivity.

```powershell
ipconfig /all
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.woof.test
nltest /dsgetdc:corp.woof.test /force
Test-NetConnection -ComputerName 192.168.23.100 -Port 389
```

The incident was escalated to IT Infrastructure after identifying the incorrect DNS configuration. The system administrator corrected the DNS settings and cleared the local DNS cache.

Testing confirmed that the workstation could resolve internal DNS records, locate the domain controller, and access domain resources.

<img width="1525" height="1094" alt="incident-escalation-workflow" src="https://github.com/user-attachments/assets/ac243aaa-854d-4658-9f3d-1aaa57c2bfe7" />

### Incident 4: Shared Folder Access Denied

A Finance employee stated they were unable to access a departmental network share.

Troubleshooting involved checking SMB connectivity, Active Directory group membership, share permissions, and NTFS permissions.

```powershell
Test-NetConnection -ComputerName DC01 -Port 445
Get-SmbShareAccess -Name Finance
icacls "C:\Shares\Finance"
```

The employee was not a member of the required security group in order to access the Finance shared resource.

The incident was escalated to Identity and Access Management, where the employee's group membership was restored following a simulated manager's authorization.

## Service Level Agreements

A custom resolution SLA named **Woof - P3 Incident** was then configured to track Priority 3 incidents assigned to the IT Service Desk.

The SLA pauses when an incident is placed on hold while awaiting the caller, resumes when the pause conditions are no longer met, and stops when the incident is resolved or closed.

A five-minute resolution target was used for testing.

During testing, I noticed that the custom SLA was not attaching to incidents. After deactivating a preconfigured SLA and simplifying the start conditions, the custom SLA attached as expected.

Test incidents were created to evaluate SLA completion, pause and resume conditions, and breach behavior.

<img width="1752" height="313" alt="sla-completion-breach" src="https://github.com/user-attachments/assets/90759378-9d24-4bc9-a61f-492d3d1419a1" />

## Service Request Management

A service catalog item named **Shared Folder Access Request** was created for employees to request access to network shares. A service catalog is where users can browse and request IT services and resources such as hardware, software licenses, and VPN access.

The request form collects the employee requiring access, requested resource, access level, business justification, and approving manager.

**Automated Approval Workflow**

ServiceNow Workflow Studio was used to automate manager approvals.

When a request is approved, a fulfillment task is automatically created and assigned to Identity and Access Management. The requested item’s state is updated to reflect whether the task was completed successfully. If the request is rejected, it is closed without creating a fulfillment task.

**Access Request Fulfillment**

To test the workflow, an HR employee submitted a request for read access to the Finance network share to support monthly payroll reconciliation.

After the Finance manager approved the request, a fulfillment task was automatically generated and assigned to Identity and Access Management.

To maintain least privilege, I created a separate security group named **Finance_Share_Read** instead of adding the employee to the Finance department's security group.

**Troubleshooting Access Permissions**

During testing, the employee was unable to access the Finance share despite having the correct security group membership and SMB share permissions.

After confirming that the new security group was present in the employee's security token, the SMB share configuration and NTFS permissions were reviewed.

Two issues were identified:

- The SMB share was mapped to the parent directory instead of the Finance directory.
- The new security group was missing from the NTFS access control list.

The share path was corrected, and the new security group was assigned Read & execute permissions.

```powershell
icacls "C:\Shares\Finance" /grant "WOOF\Finance_Share_Read:(OI)(CI)(RX)"
```

Testing confirmed that the employee could access the Finance share. The troubleshooting steps and results were documented in the fulfillment task.

<img width="2486" height="1129" alt="service-request-approval" src="https://github.com/user-attachments/assets/6fd18c8e-cf3d-475b-b89c-957823a21b25" />

The approval process was automated, but an administrator still had to manually grant access through Active Directory. In a production environment, the workflow should automatically route each request to the appropriate resource owner for approval, prevent users from approving their own requests, and escalate or close requests that are not approved within a specified timeframe.

## Knowledge Management

A knowledge article titled Resetting Active Directory User Passwords was published in the Woof Technologies IT Support knowledge base to standardize password reset procedures.

The article covers identity verification, password resets using delegated permissions, secure credential handling, authentication verification, and escalation procedures.

<img width="1669" height="864" alt="knowledge-base-article" src="https://github.com/user-attachments/assets/d13b8b6d-5177-426a-b801-833076f3e3bf" />

## Key Takeaways

A big takeaway from this project was the importance of documenting technical investigations. Accurate work notes allow technicians to pick up where others left off without repeating troubleshooting steps.

Working with ServiceNow also helped me better understand how incident management, access management, and security monitoring fit into IT operations. The access request workflow was a good example of why granting access and authorizing access should be treated as separate responsibilities.
