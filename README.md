# Active-Directory-Lab
Windows Server &amp; Active Directory Administration Lab
# Windows Server & Active Directory Administration Lab

## Project Overview

This project documents my hands-on experience deploying and configuring a Windows Server environment using virtualization, installing Active Directory Domain Services (AD DS), and managing Windows user accounts through Active Directory.

The objective was to understand how organizations manage users, authenticate employees, and centrally administer resources within a Windows domain environment.

Through this lab, I explored Windows Server administration, domain controller configuration, user account management, and fundamental Active Directory concepts.

## Objectives

- Deploy a Windows Server virtual machine.
- Configure the Windows Server operating environment.
- Install and configure Active Directory Domain Services (AD DS).
- Promote the server to a Domain Controller.
- Configure an Active Directory domain.
- Create and manage domain user accounts.
- Understand the difference between local Windows accounts and domain accounts.
- Verify successful account creation and authentication.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | VMware Workstation |
| Operating System | Windows Server [Version] |
| Server Role | Domain Controller |
| Directory Service | Active Directory Domain Services |
| DNS | [Configuration] |
| Domain Name | [Your Domain Name] |
| Client Operating System | [If applicable] |

## Implementation Process

### 1. Windows Server Deployment

I began by creating a virtual machine using VMware Workstation and installing Windows Server.

After installation, I accessed the server environment and completed the initial configuration required to prepare the machine for Active Directory deployment.

### 2. Installing Active Directory Domain Services

Using Server Manager, I navigated to Add Roles and Features and selected Active Directory Domain Services (AD DS).

I installed the required role services and prepared the server for promotion to a Domain Controller.

### 3. Configuring the Domain Controller

After installing AD DS, I promoted the Windows Server machine to a Domain Controller.

I configured a new Active Directory forest and established the domain:

**Domain:** [Insert Domain Name]

The configuration established the foundation for centralized identity and user account management.

### 4. Creating Active Directory User Accounts

After setting up Active Directory, I accessed Active Directory Users and Computers (ADUC).

I used the management console to create user accounts within the domain.

The process involved:

- Navigating to the appropriate Organizational Unit (OU).
- Creating new user objects.
- Assigning usernames and initial passwords.
- Configuring account properties.
- Reviewing account status and management options.

### 5. Windows User Account Management

I also explored Windows user account management and the distinction between local user accounts and domain user accounts.

Local accounts are managed independently on individual machines, while domain accounts are centrally managed through Active Directory.

### 6. Testing and Verification

I verified the configuration by reviewing the Active Directory Users and Computers console and confirming that the created user accounts appeared within the domain.

[Add details of any successful domain login or client authentication tests performed.]

## Screenshots and Evidence

Screenshots documenting the implementation process are available in the `screenshots/` directory.

They include:

- Windows Server installation.
- Server Manager configuration.
- AD DS role installation.
- Domain Controller configuration.
- Active Directory Users and Computers.
- User account creation.

## Skills Demonstrated

- Windows Server Administration
- Active Directory Domain Services (AD DS)
- Domain Controller Configuration
- Identity and Access Management (IAM)
- Windows User Account Management
- DNS Fundamentals
- Virtual Machine Deployment
- Basic PowerShell Administration

## Conclusion

This project provided practical exposure to Windows Server administration and centralized identity management using Active Directory.

It strengthened my understanding of how Windows-based enterprise environments manage user identities, authentication, and administrative access.

The lab serves as a foundation for further exploration of Group Policy, organizational units, security groups, access control, and enterprise identity management.

---

**Author:** [Your Name]  
**Project:** Windows Server & Active Directory Administration Lab
