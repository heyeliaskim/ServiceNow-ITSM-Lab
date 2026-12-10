# 04 — ServiceNow IT Service Management Lab
Incident Management, Service Request Fulfillment, IT Support Operations
## Overview

As the IT infrastructure of Woof Technologies expanded, a structured approach to incident management, technical support, and resource access was needed to support daily operations.

This project establishes an IT service management environment using ServiceNow, building on the Active Directory infrastructure and security monitoring capabilities implemented in previous projects.

The environment supports incident prioritization, technical investigation, escalation procedures, service level agreements, and knowledge management. Automated approval workflows and role-based access controls were also implemented to standardize service requests and maintain accountability when granting resource access.

## Project Objectives

- Establish a structured process for incident triage, investigation, escalation, and resolution.
- Define support team responsibilities and associate incidents with affected infrastructure.
- Implement service level agreements to track incident resolution times.
- Standardize resource access requests through approval workflows and least privilege access controls.
- Develop technical documentation to support consistent incident resolution and reduce unnecessary escalations.

## Tools and Technologies

- ServiceNow ITSM and Workflow Studio
- Windows Server 2022 and Windows 11 Pro
- Active Directory and RSAT
- PowerShell
- Wazuh SIEM
- VMware Workstation Pro

## Lab Environment

A ServiceNow Personal Developer Instance (PDI) was configured to support the IT operations of Woof Technologies, a simulated organization. Employee accounts, assignment groups, role-based permissions, and configuration items were established to support incident management and service request fulfillment.

Support responsibilities were divided among four teams to establish clear ownership of technical issues and resource access requests.

- **IT Service Desk:** Incident triage and end-user support.
- **IT Infrastructure:** Server, network, and infrastructure support.
- **Identity and Access Management (IAM):** Account administration and resource access management.
- **Security Operations:** Security monitoring and incident investigation.

**Configuration Management Database (CMDB)**

Configuration items were created for existing infrastructure and associated with their respective support groups. Linking incidents to configuration items helps technicians identify affected systems, determine incident ownership, and track recurring infrastructure issues.

- **DC01:** Windows Server 2022 domain controller and DNS server.
- **WIN11-01:** Domain-joined Windows 11 workstation.
- **Wazuh Server:** Ubuntu server responsible for security event collection and monitoring.

## Incident Management

Incidents were prioritized based on business impact and urgency, associated with affected configuration items, and assigned to the appropriate support teams.

Work notes were used to document technical findings, troubleshooting steps, and escalation details, allowing technicians to continue investigations without repeating previous work. Additional comments were used to keep employees informed throughout the incident lifecycle.

Saved filters were configured to help technicians identify unassigned incidents, monitor active tickets, and prioritize issues requiring immediate attention.

<img width="2541" height="428" alt="incident-queue" src="https://github.com/user-attachments/assets/5cba9e72-5f80-4fd6-8d07-7c2582c6a5ce" />
Incident queue displaying ticket priorities, assignment groups, and incident states.


### Incident 1: Forgotten Domain Password

A Sales employee reported being unable to log in to a domain workstation after forgetting their password.

Following simulated identity verification, I reset the employee's password using a helpdesk account with delegated Active Directory permissions. This allowed the password reset to be completed without requiring domain administrator privileges.

The employee was required to change the temporary password at the next logon. Successful authentication was verified before resolving the incident.

### Incident 2: Active Directory Account Lockout

An HR employee reported being unable to log in after several failed authentication attempts.

The domain account lockout policy and the employee's account status were reviewed using PowerShell. 

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADUser -Identity <username> -Properties LockedOut
```

Windows Security Event ID 4740 was then reviewed in Wazuh to confirm that the account had been locked.

data.win.system.eventID: 4740 AND agent.name: DC01


<img width="2010" height="924" alt="account-lockout-investigation" src="https://github.com/user-attachments/assets/03410e42-a3f0-42f5-a1e7-c4fd14249a4c" />
Windows Security Event ID 4740 reviewed in Wazuh to confirm a domain account lockout.


The helpdesk account had permission to reset passwords but was not authorized to unlock domain accounts. Escalating the incident to IAM allowed the account to be unlocked without granting additional administrative privileges to the helpdesk account.

This demonstrates how defined support responsibilities and delegated permissions help enforce least privilege during incident resolution. The important distinction here is that the permission restriction was not necessarily a technical problem. It was an administrative boundary that needed to be respected.

### Incident 3: DNS Resolution Failure

A Finance employee reported being unable to access domain resources from WIN11-01. To recreate the incident, WIN11-01 was configured to use an external DNS server instead of the internal DNS server hosted on DC01.

The investigation focused on determining whether the issue was related to network connectivity, DNS resolution, or domain controller availability.

The following commands were used to isolate the cause of the issue.

- ipconfig /all - Review the workstation's IP and DNS configuration.
- nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.woof.test - Verify resolution of Active Directory service records.
- nltest /dsgetdc:corp.woof.test /force - Confirm domain controller discovery.
- Test-NetConnection -ComputerName 192.168.23.100 -Port 389 - Test LDAP connectivity to the domain controller.


The investigation identified an incorrect DNS server configuration on WIN11-01. The incident was escalated to IT Infrastructure, where the DNS settings were corrected and the local DNS cache was cleared.

Testing confirmed that the workstation could resolve internal DNS records, locate the domain controller, and access domain resources.

<img width="1525" height="1094" alt="incident-escalation-workflow" src="https://github.com/user-attachments/assets/ac243aaa-854d-4658-9f3d-1aaa57c2bfe7" />
Incident activity history documenting technical investigation, escalation, and resolution.

### Incident 4: Shared Folder Access Denied

A Finance employee reported being unable to access a departmental network share.

The investigation focused on network connectivity, SMB share permissions, NTFS permissions, and Active Directory security group membership.

Troubleshooting identified that the employee was not a member of the security group required to access the Finance network share.

```powershell
Test-NetConnection -ComputerName DC01 -Port 445
Get-SmbShareAccess -Name Finance
icacls "C:\Shares\Finance"
```

The incident was escalated to IAM, where the employee's group membership was restored following simulated manager authorization.

Requiring authorization before restoring access helps prevent unauthorized changes to resource permissions during incident resolution.

## Service Level Agreements

To establish measurable incident resolution targets, a custom resolution SLA named Woof - P3 Incident was configured for Priority 3 incidents assigned to the IT Service Desk.

The SLA pauses when an incident is placed on hold while awaiting the caller, resumes when the pause conditions are no longer met, and stops when the incident is resolved or closed.

A five-minute resolution target was used to validate SLA behavior within the lab without requiring extended testing periods.

The custom SLA initially failed to attach to incidents. I reviewed the SLA configuration, deactivated a preconfigured SLA, and simplified the start conditions. The custom SLA then attached to incidents as expected.

Test incidents were used to evaluate SLA completion, pause and resume conditions, and breach behavior.

<img width="1752" height="313" alt="sla-completion-breach" src="https://github.com/user-attachments/assets/90759378-9d24-4bc9-a61f-492d3d1419a1" />
Test incidents used to validate SLA completion and breach behavior.


In production, SLA targets should reflect business impact, support availability, staffing, and agreed service requirements. SLA performance can also help support managers identify recurring delays, evaluate support processes, and determine where additional resources may be needed.

## Service Request Management

A service catalog item named Shared Folder Access Request was created to standardize employee requests for network share access.

The request form collects the employee requiring access, requested resource, access level, business justification, and approving manager.

A standardized request process helps ensure that access is authorized, documented, and assigned to the appropriate support team before permissions are granted.

**Automated Approval Workflow**

ServiceNow Workflow Studio was used to automate manager approvals and assign approved access requests to Identity and Access Management for fulfillment.

When a request is approved, a fulfillment task is automatically created and assigned to IAM. The requested item's state is updated based on the fulfillment outcome. Rejected requests are closed without creating a fulfillment task.

Separating approval from fulfillment establishes clear responsibilities for authorizing and granting resource access.

**Access Request Fulfillment**

An HR employee required read access to the Finance network share to support monthly payroll reconciliation. A service request was submitted and approved by the Finance manager, after which a fulfillment task was automatically assigned to IAM.

Rather than adding the employee to the Finance department's security group, I created a dedicated security group named Finance_Share_Read.

This provided a way to grant access to the requested resource without assigning unrelated departmental permissions.

The dedicated security group also allows access to be managed independently as employee responsibilities change.

**Troubleshooting Access Permissions**

The employee was unable to access the Finance share despite having the correct security group membership and SMB share permissions.

After confirming that the new security group was present in the employee's security token, I reviewed the SMB share configuration and NTFS permissions.

Two issues were identified:

- The SMB share was mapped to the parent directory instead of the Finance directory.
- The new security group was missing from the NTFS access control list.
  
The share path was corrected, and the new security group was assigned Read & execute permissions.

```powershell
icacls "C:\Shares\Finance" /grant "WOOF\Finance_Share_Read:(OI)(CI)(RX)"
```
Testing confirmed that the employee could access the Finance share. The troubleshooting steps, configuration changes, and test results were documented in the fulfillment task.

<img width="2486" height="1129" alt="service-request-approval" src="https://github.com/user-attachments/assets/6fd18c8e-cf3d-475b-b89c-957823a21b25" />
Access request documenting manager authorization and the fulfillment workflow.


The approval process was automated, but access was granted manually through Active Directory.

In production, requests should automatically route to the appropriate resource owner, prevent self-approval, and escalate or close requests that exceed the approval timeframe.

Access fulfillment should be logged and permissions periodically reviewed to ensure that employees retain only the access required for their responsibilities.

## Knowledge Management

To standardize helpdesk password reset procedures, I developed and published a knowledge base article titled Resetting Active Directory User Passwords.

The article documents identity verification, password resets using delegated permissions, secure credential handling, authentication validation, and escalation requirements.

<img width="1669" height="864" alt="knowledge-base-article" src="https://github.com/user-attachments/assets/d13b8b6d-5177-426a-b801-833076f3e3bf" />
Published knowledge base article documenting standardized Active Directory password reset procedures.

Standardized procedures help technicians resolve recurring incidents consistently, reduce unnecessary escalations, and minimize security risks associated with account administration.

## Project Outcomes and Production Considerations

The ServiceNow environment establishes a structured approach to IT support operations within Woof Technologies. Incident management, service level agreements, access request workflows, and knowledge management provide a foundation for consistent and accountable service delivery.

Documented troubleshooting procedures and defined escalation paths help technicians resolve incidents while maintaining appropriate administrative boundaries.

The access request workflow demonstrates how business authorization, documented fulfillment, and least privilege access controls support secure resource management.

In production, SLA targets, approval routing, access reviews, and escalation procedures would need to align with organizational policies and business requirements.

This project extends the existing identity management and security monitoring infrastructure by establishing the operational processes needed to support and maintain those systems.
