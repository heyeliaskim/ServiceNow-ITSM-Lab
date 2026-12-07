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

A ServiceNow Personal Developer Instance (PDI) was configured to represent the IT support environment for Woof Technologies. Employee accounts, assignment groups, role-based permissions, and configuration items were established to support incident management and service request fulfillment.

**Assignment Groups**

- **IT Service Desk:** Incident triage and end-user support.
- **IT Infrastructure:** Server, network, and infrastructure support.
- **Identity and Access Management (IAM):** Account administration and resource access management.
- **Security Operations:** Security monitoring and incident investigation.

**Configuration Management Database (CMDB)**

Configuration items were created for the following systems and linked to their support groups.
Associating incidents with configuration items helps technicians identify affected systems, determine the appropriate support team, and maintain a record of recurring infrastructure issues.

- **DC01:** Windows Server 2022 domain controller and DNS server.
- **WIN11-01:** Domain-joined Windows 11 workstation.
- **Wazuh Server:** Ubuntu server responsible for security event collection and monitoring.

## Incident Management

Incidents were prioritized based on business impact and urgency, linked to affected configuration items, and assigned to the appropriate support teams.

Work notes document technical findings, troubleshooting steps, and escalation details. Additional comments provide updates to employees without exposing internal troubleshooting information.

Saved filters provide visibility into active, unassigned, and high-priority incidents.

<img width="2541" height="428" alt="incident-queue" src="https://github.com/user-attachments/assets/5cba9e72-5f80-4fd6-8d07-7c2582c6a5ce" />


### Incident 1: Forgotten Domain Password

A Sales employee reported being unable to log in to a domain workstation after forgetting their password.

Following simulated identity verification, the employee's password was reset using a helpdesk account with delegated permissions in Active Directory.

The employee was required to change the temporary password at the next logon. Successful authentication was verified before resolving the incident.

### Incident 2: Active Directory Account Lockout

An HR employee reported being unable to log in after several failed authentication attempts.

The domain account lockout policy and the employee's account status were reviewed using PowerShell. 

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADUser -Identity <username> -Properties LockedOut
```

Windows Security Event ID 4740 was then reviewed in Wazuh to confirm that the account had been locked.

```
data.win.system.eventID: 4740 AND agent.name: DC01
```

<img width="2010" height="924" alt="account-lockout-investigation" src="https://github.com/user-attachments/assets/03410e42-a3f0-42f5-a1e7-c4fd14249a4c" />

The helpdesk account did not have permission to unlock domain accounts. The incident was escalated to IAM, where an authorized administrator unlocked the account.

### Incident 3: DNS Resolution Failure

A Finance employee reported being unable to access domain resources from WIN11-01.

To simulate the issue, WIN11-01 was configured to use an external DNS server (8.8.8.8) instead of the internal DNS server hosted on DC01.

The following commands were used to check the workstation's network configuration, DNS resolution, domain controller discovery, and LDAP connectivity.

- ipconfig /all - Review the workstation's IP and DNS configuration.
- nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.woof.test - Verify resolution of Active Directory service records.
- nltest /dsgetdc:corp.woof.test /force - Confirm domain controller discovery.
- Test-NetConnection -ComputerName 192.168.23.100 -Port 389 - Test LDAP connectivity to the domain controller.


Troubleshooting identified an incorrect DNS server configuration on WIN11-01. The incident was escalated to IT Infrastructure, where the DNS settings were corrected and the local DNS cache was cleared.

Testing confirmed that the workstation could resolve internal DNS records, locate the domain controller, and access domain resources.

<img width="1525" height="1094" alt="incident-escalation-workflow" src="https://github.com/user-attachments/assets/ac243aaa-854d-4658-9f3d-1aaa57c2bfe7" />

### Incident 4: Shared Folder Access Denied

A Finance employee stated they were unable to access a departmental network share.

Troubleshooting identified that the employee was not a member of the security group required to access the Finance network share.

```powershell
Test-NetConnection -ComputerName DC01 -Port 445
Get-SmbShareAccess -Name Finance
icacls "C:\Shares\Finance"
```

The incident was escalated to IAM, where the employee's group membership was restored following simulated manager authorization.

## Service Level Agreements

A custom resolution SLA named Woof - P3 Incident was configured to track resolution times for Priority 3 incidents assigned to the IT Service Desk.

The SLA pauses when an incident is placed on hold while awaiting the caller, resumes when the pause conditions are no longer met, and stops when the incident is resolved or closed.

A five-minute resolution target was used to validate SLA behavior within the lab.

The custom SLA initially failed to attach to incidents. I deactivated a preconfigured SLA and simplified the start conditions, after which the custom SLA attached as expected.

Test incidents were used to evaluate SLA completion, pause and resume conditions, and breach behavior.

<img width="1752" height="313" alt="sla-completion-breach" src="https://github.com/user-attachments/assets/90759378-9d24-4bc9-a61f-492d3d1419a1" />

In production, SLA targets should be established based on business impact, support availability, staffing, and agreed service requirements.

## Service Request Management

A service catalog item named **Shared Folder Access Request** was created to standardize employee requests for network share access.

The request form collects the employee requiring access, requested resource, access level, business justification, and approving manager.

Standardizing these requests ensures that the information needed for authorization and fulfillment is available before access is granted.

**Automated Approval Workflow**

ServiceNow Workflow Studio was used to automate manager approvals.

When a request is approved, a fulfillment task is automatically created and assigned to Identity and Access Management. The requested item’s state is updated to reflect whether the task was completed successfully. If the request is rejected, it is closed without creating a fulfillment task.

**Access Request Fulfillment**

To test the workflow, an HR employee submitted a request for read access to the Finance network share to support monthly payroll reconciliation.

After the Finance manager approved the request, a fulfillment task was automatically generated and assigned to Identity and Access Management.

To enforce least privilege, I created a dedicated security group named **Finance_Share_Read** rather than adding the employee to the Finance department's security group.

This allows the employee to access the requested resource without receiving unrelated departmental permissions.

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

Access fulfillment should also be logged and periodically reviewed to ensure that permissions remain appropriate as employees change roles or no longer require access.

## Knowledge Management

Drawing on my experience developing technical training materials and supporting users, I published a knowledge base article titled Resetting Active Directory User Passwords to standardize helpdesk password reset procedures.

The article documents identity verification, password resets using delegated permissions, secure credential handling, authentication validation, and escalation requirements.

<img width="1669" height="864" alt="knowledge-base-article" src="https://github.com/user-attachments/assets/d13b8b6d-5177-426a-b801-833076f3e3bf" />

Standardized procedures help technicians resolve recurring issues consistently while reducing unnecessary escalations and security risks.

## Project Outcomes and Production Considerations

This project applies my experience in technical support, instructional management, and technical documentation to a structured IT service management environment.

The environment demonstrates how incident management, service level agreements, access approvals, and knowledge management support consistent IT operations.

Accurate work notes and documented troubleshooting procedures allow technicians to continue investigations without repeating previous work. Defined escalation paths help ensure that incidents are assigned to personnel with the appropriate responsibilities and permissions.

The access request workflow also demonstrates the importance of separating access authorization from access fulfillment to maintain accountability and enforce least privilege.

In a production environment, approval routing, service level targets, access reviews, and escalation procedures would need to be aligned with organizational policies and business requirements.
