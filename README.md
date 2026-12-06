# ServiceNow IT Service Management Lab

## Overview

This project simulates the IT service management operations of Woof Technologies using ServiceNow.

The existing Active Directory infrastructure was used to recreate common IT support scenarios involving authentication, DNS, account lockouts, and resource access. Incidents were prioritized, investigated, escalated, and resolved through structured IT support workflows.

The project also covers configuration item management, service level agreements, automated service request approvals, access provisioning, and knowledge base documentation.

## Project Objectives

- Manage, investigate, and resolve incidents throughout the ticket lifecycle.
- Establish assignment groups, escalation paths, and configuration items.
- Configure and validate service level agreements (SLAs).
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

A ServiceNow Personal Developer Instance (PDI) was configured to support the IT operations of Woof Technologies. The existing Active Directory infrastructure was used to reproduce technical issues and verify incident resolutions.

### Assignment Groups

Four assignment groups were established to separate technical responsibilities and define escalation paths.

- **IT Service Desk:** Incident triage, end-user support, and initial troubleshooting.
- **IT Infrastructure:** Server, network, DNS, and infrastructure support.
- **Identity and Access Management (IAM):** Account administration and resource access management.
- **Security Operations:** Security monitoring and incident investigation.

Technician accounts were assigned to their respective groups. User impersonation was used to test workflows from the perspective of employees, technicians, and managers.

### Configuration Management Database (CMDB)

Configuration items (CIs) were created for the existing systems and associated with their respective support groups.

- **DC01:** Windows Server 2022 domain controller and DNS server.
- **WIN11-01:** Domain-joined Windows 11 workstation.
- **Wazuh Server:** Ubuntu server responsible for security event collection and monitoring.

Incidents were linked to affected configuration items to maintain a record of technical issues associated with each system.

## Incident Management

Incidents were prioritized based on impact and urgency, assigned to the appropriate support teams, and managed throughout the ticket lifecycle.

Work notes were used to document internal troubleshooting activities, while additional comments were used to communicate updates to employees.

Saved filters were created to identify active, unassigned, high-priority, and individually assigned incidents.

![Incident Queue](screenshots/incident-queue.png)

### Incident 1: Forgotten Domain Password

A Sales employee reported being unable to log in to a domain workstation after forgetting their password.

Following a simulated identity verification process, the password was reset through Active Directory Users and Computers (ADUC) using a helpdesk account with delegated permissions.

The employee was required to change the temporary password at the next logon. Successful authentication was verified before resolving the incident.

### Incident 2: Active Directory Account Lockout

An HR employee reported being unable to log in following multiple failed authentication attempts.

The domain account lockout policy and the employee's account status were reviewed using PowerShell.

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADUser -Identity <username> -Properties LockedOut
```

Windows Security Event ID 4740 was investigated in Wazuh to confirm the account lockout.

```
data.win.system.eventID: 4740 AND agent.name: DC01
```

<img width="2010" height="924" alt="account-lockout-investigation" src="https://github.com/user-attachments/assets/03410e42-a3f0-42f5-a1e7-c4fd14249a4c" />


The helpdesk account did not have permission to unlock domain accounts. The incident was escalated to Identity and Access Management, where the account was unlocked by an authorized administrator.

### Incident 3: DNS Resolution Failure

A Finance employee reported being unable to access domain resources from WIN11-01.

The workstation was configured to use an external DNS server instead of the internal DNS server hosted on DC01.

DNS resolution, domain controller discovery, and LDAP connectivity were investigated using the following commands:

```powershell
ipconfig /all
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.woof.test
nltest /dsgetdc:corp.woof.test /force
Test-NetConnection -ComputerName 192.168.23.100 -Port 389
```

The incident was escalated to IT Infrastructure after the initial investigation identified an incorrect DNS configuration. The system administrator corrected the DNS settings, cleared the local DNS cache, and verified DNS resolution, domain controller discovery, and resource access.

The following screenshot shows the incident activity history, including initial troubleshooting, escalation, assignment changes, and resolution.

<img width="1525" height="1094" alt="incident-escalation-workflow" src="https://github.com/user-attachments/assets/ac243aaa-854d-4658-9f3d-1aaa57c2bfe7" />


### Incident 4: Shared Folder Access Denied

A Finance employee reported being unable to access a departmental network share.

The investigation included checking SMB connectivity, Active Directory group membership, share permissions, and NTFS permissions.

```powershell
Test-NetConnection -ComputerName DC01 -Port 445
Get-SmbShareAccess -Name Finance
icacls "C:\Shares\Finance"
```

Missing security group membership was identified as the cause of the access issue.

The incident was escalated to Identity and Access Management, where the employee's group membership was restored following simulated manager authorization.

## Service Level Agreements (SLAs)

A custom resolution SLA named **Woof - P3 Incident** was configured with the following conditions:

- **Resolution Target:** 5 minutes (24/7).
- **Start:** Priority 3 incident assigned to the IT Service Desk.
- **Pause/Resume:** Based on whether the incident is awaiting the caller.
- **Stop:** Incident resolved or closed.
- **Cancel:** Incident canceled or changed to a different priority.

A five-minute resolution target was used to accelerate testing.

During initial testing, the custom SLA did not attach to the incident as expected. I reviewed the existing SLA definitions and simplified the start conditions. After deactivating an existing SLA definition and updating the start conditions, the custom SLA successfully attached.

Test scenarios were created to evaluate SLA completion, pause and resume conditions, and breach behavior.

<img width="1752" height="313" alt="sla-completion-breach" src="https://github.com/user-attachments/assets/90759378-9d24-4bc9-a61f-492d3d1419a1" />


## Service Request Management

A service catalog item named **Shared Folder Access Request** was created to standardize employee requests for access to departmental network shares.

The request form collected the employee's information, requested resource, access level, business justification, and approving manager.

### Automated Approval Workflow

ServiceNow Workflow Studio was used to automate the approval and fulfillment process.

1. Retrieve submitted catalog variables and route the request to the designated manager.
2. Generate and assign a fulfillment task to Identity and Access Management upon approval.
3. Wait for task completion and update the requested item based on the fulfillment outcome.
4. Close rejected requests without generating a fulfillment task.

Rejected requests are configured to close without generating a fulfillment task.

### Access Request Fulfillment

An HR employee submitted a request for read access to the Finance network share to support monthly payroll reconciliation.

Following approval from the Finance manager, a fulfillment task was automatically generated and assigned to Identity and Access Management.

Rather than adding the employee to the existing Finance departmental security group, a separate security group named `Finance_Share_Read` was created to grant access to the requested resource without expanding departmental group membership.

### Troubleshooting Access Permissions

During testing, the employee was unable to access the shared folder despite having the correct security group membership and SMB permissions.

I verified that the new security group was present in the employee's security token and reviewed the share configuration and NTFS permissions.

Two configuration issues were identified:

- The SMB share was mapped to the parent directory instead of the Finance directory.
- The new security group was missing from the NTFS access control list.

The share path was corrected, and Read & execute permissions were granted to the security group.

```powershell
icacls "C:\Shares\Finance" /grant "WOOF\Finance_Share_Read:(OI)(CI)(RX)"
```

Access was tested again using the employee's account, confirming that the Finance share was accessible.

The troubleshooting and fulfillment activities were documented in the catalog task.

<img width="2486" height="1129" alt="service-request-approval" src="https://github.com/user-attachments/assets/6fd18c8e-cf3d-475b-b89c-957823a21b25" />


### Production Considerations

The approval workflow was automated in ServiceNow, while access provisioning was performed manually through Active Directory.

In a production environment, the approver should be determined automatically based on resource ownership. Additional controls should prevent self-approval and handle approval timeouts.

## Knowledge Management

A knowledge base named **Woof Technologies - IT Support** was created to standardize technical support procedures.

A knowledge article titled **Resetting Active Directory User Passwords** was developed and published. The article covers identity verification, password resets using delegated permissions, secure credential handling, authentication verification, and escalation procedures.


<img width="1669" height="864" alt="knowledge-base-article" src="https://github.com/user-attachments/assets/d13b8b6d-5177-426a-b801-833076f3e3bf" />


## Key Takeaways

## Key Takeaways

A big takeaway from this project was the importance of documenting technical investigations and maintaining clear communication between IT support teams. Accurate work notes and defined escalation paths allow technicians to continue troubleshooting without duplicating work.

It was also valuable to apply my existing knowledge of Active Directory, access controls, and security monitoring within an IT service management environment. Configuring and testing automated approval workflows reinforced the importance of separating access authorization from fulfillment and verifying that permissions work as intended.
