# Active Directory Home Lab

## Project Overview
Designed and implemented a simulated enterprise Active Directory environment using Windows Server 2025 and Windows 11 Enterprise. This project demonstrates domain administration, identity and access management, Group Policy enforcement, network configuration, and IT support operations.

## Technologies Used
- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Enterprise
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Management
- PowerShell
- NTFS Permissions
- SMB File Sharing
- TCP/IP Networking

## Network Architecture
```mermaid
flowchart TD
    subgraph LAB["Oracle VirtualBox - Active Directory Lab"]
        DC["DC01 - Domain Controller<br/>Windows Server 2025<br/>192.168.50.10<br/>AD DS, DNS, GPO, SMB"]

        DC --> IT["IT OU<br/>2 Employees"]
        DC --> HR["HR OU<br/>2 Employees"]
        DC --> FIN["Finance OU<br/>2 Employees"]

        DC --- NET["AD-Lab Internal Network<br/>192.168.50.0/24"]

        NET --- WS["WS01 - Workstation<br/>Windows 11 Enterprise<br/>192.168.50.20<br/>DNS: 192.168.50.10"]
    end
```

| Device | Operating System | IP Address | Role |
|---|---|---|---|
| DC01 | Windows Server 2025 | 192.168.50.10 | Domain Controller and DNS Server |
| WS01 | Windows 11 Enterprise | 192.168.50.20 | Domain Workstation |

- Domain: corp.example.test
- NetBIOS Name: CORP
- Subnet: 192.168.50.0/24
- Virtual Network: AD-Lab
- Network Type: Isolated Internal Network

## Project Objectives
- Deploy and configure a Windows Server domain controller.
- Implement centralized user authentication.
- Organize employees into departmental organizational units.
- Configure security groups and access permissions.
- Join a Windows workstation to the domain.
- Implement and test department-specific Group Policies.
- Perform administrative account management tasks.

## Active Directory Configuration

Deployed Active Directory Domain Services and DNS on DC01. Created a new forest and configured static IP addressing to support communication between the domain controller and workstation.

![Domain Verification](screenshots/01-active-directory-domain-verification.png)

## Organizational Units

Created three organizational units representing business departments:

- IT
- Human Resources
- Finance

![Organizational Units](screenshots/02-organizational-units.png)

## User and Security Group Management

Created six simulated employee accounts and organized them into three global security groups.

| Security Group | Department | Members |
|---|---|---|
| IT-Security | IT | 2 |
| HR-Security | Human Resources | 2 |
| Finance-Security | Finance | 2 |

![User Accounts](screenshots/03-domain-user-accounts.png)

![Security Groups](screenshots/04-security-group-membership.png)

## Domain Workstation Configuration

Configured a Windows 11 Enterprise workstation with static IPv4 addressing and domain-based DNS resolution. Joined WS01 to the Active Directory domain and tested employee authentication.

![Domain Join](screenshots/05-workstation-domain-join.png)

![Domain Authentication](screenshots/06-successful-domain-authentication.png)

## Group Policy Management

Created and linked a Group Policy Object to the HR organizational unit that restricts access to Control Panel and Windows Settings.

The policy demonstrates centralized security configuration and department-specific administrative restrictions.

![Group Policy Configuration](screenshots/07-group-policy-restriction.png)

![Group Policy Enforcement](screenshots/08-group-policy-enforcement.png)

## File Sharing and Access Control

Configured an SMB network share containing separate departmental folders. Implemented NTFS permissions using security groups and the principle of least privilege.

| Folder | Authorized Group | Permission |
|---|---|---|
| IT | IT-Security | Modify |
| HR | HR-Security | Modify |
| Finance | Finance-Security | Modify |
| All Folders | Administrators | Full Control |

Network share: `\\DC01\CompanyShares`

![NTFS Permissions](screenshots/09-ntfs-folder-permissions.png)

![Network Share](screenshots/10-network-share-configuration.png)

![Access Denied](screenshots/11-unauthorized-folder-access-denied.png)

## IT Help Desk and Account Management

Practiced common identity administration responsibilities, including:

- Employee password resets
- Mandatory password changes
- Account disabling and re-enabling
- Authentication troubleshooting
- Account status verification using PowerShell

![Password Reset](screenshots/12-employee-password-reset.png)

![Disabled Account](screenshots/13-disabled-employee-account.png)

![Login Denied](screenshots/14-disabled-account-login-denied.png)

## Troubleshooting

During the deployment, I encountered and addressed several technical issues:

- Windows 11 virtual machine boot failures
- Virtual CPU allocation and installation media boot issues
- Domain administrator credential errors
- Security group membership configuration
- Virtual network and DNS configuration verification

These challenges provided practical experience with diagnosing and resolving infrastructure and authentication issues.

## Skills Demonstrated

- Windows Server Administration
- Active Directory Administration
- Identity and Access Management (IAM)
- Group-Based Access Control
- Group Policy Management
- Network Configuration
- DNS Configuration
- Virtualization
- PowerShell
- IT Help Desk Operations
- Technical Troubleshooting
- Principle of Least Privilege
- Technical Documentation

## Future Improvements

- Automate employee account provisioning using PowerShell.
- Configure DHCP services.
- Implement Windows Event Log monitoring.
- Configure account lockout and password policies.
- Expand the environment with additional workstations.

## Conclusion

This project provided hands-on experience building and administering a simulated enterprise Windows environment, reinforcing practical skills relevant to IT support, systems administration, networking, and cybersecurity.

This environment was built as an educational home lab and does not contain production systems or actual company data.
