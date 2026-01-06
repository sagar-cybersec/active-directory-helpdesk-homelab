# Active Directory Helpdesk Home Lab

## Overview
This project demonstrates the setup and administration of a Windows Active Directory
environment focused on Helpdesk and IT Support operations.

The lab simulates a small enterprise where users are centrally managed using
Active Directory, security policies are enforced using Group Policy Objects (GPOs),
and common helpdesk scenarios such as password resets, account lockouts, and
policy troubleshooting are performed.

---

## Objectives
- Gain hands-on experience with Active Directory Domain Services (AD DS)
- Perform common Helpdesk tasks such as user and group management
- Implement and troubleshoot Group Policy Objects (GPOs)
- Configure DNS and DHCP for domain-joined systems
- Document a professional, interview-ready IT project

---

## Lab Environment

### Virtualization Platform
- Oracle VirtualBox

### Server
- **Windows Server 2016**
  - Roles Installed:
    - Active Directory Domain Services (AD DS)
    - DNS
    - DHCP
  - Domain Controller Name: `TestDC01`

### Clients
- **Windows 11 Pro**
  - Domain-joined client machines

### Domain Information
- Domain Name: `homelab.com`

---

## Network Configuration

### Design Overview
- The Domain Controller is configured with **two network adapters**:
  - **Internal Network:** Used for Active Directory, DNS, and DHCP services
  - **NAT Adapter:** Used to provide internet access to the internal network

- Client machines:
  - Connected only to the Internal Network
  - Receive IP configuration via DHCP
  - Use the Domain Controller for:
    - DNS resolution
    - Default gateway (lab design)

This design allows domain-joined systems to remain isolated while still accessing
the internet through the server.

> Note: In production environments, routing and gateway services are handled by
dedicated network devices. This configuration is used strictly for lab and learning purposes.

---

## Active Directory Structure

### Organizational Units (OUs)
- **IT**
- **Sales**

Users are placed into department-based OUs to allow targeted policy enforcement
and simplified administration.

---

## Group Policy Implementation

Several Group Policy Objects (GPOs) were created to simulate real-world
Helpdesk-driven endpoint restrictions.

### Sales Department Policies
The following GPOs are applied to the **Sales OU**:
- Block Control Panel access
- Block Command Prompt access
- Disable Registry Editor
- Disable USB storage

These restrictions help prevent unauthorized system changes and reduce
support incidents.

### Domain-Wide Security Policy
- Password complexity enforced
- Account lockout policy configured to protect against repeated failed login attempts

---

## DHCP and DNS Configuration

### DHCP
- Centralized IP address assignment for domain-joined clients
- Ensures consistent network configuration across systems

### DNS
- Active Directory–integrated DNS
- Clients use the Domain Controller for name resolution
- DNS forwarding used for internet name resolution

This configuration ensures proper authentication, Group Policy processing,
and domain functionality.

---

## Helpdesk Scenarios Practiced

### User Account Management
- Creating new users
- Resetting passwords
- Disabling accounts for terminated users

### Account Lockout Troubleshooting
- Triggering account lockouts using failed login attempts
- Identifying lockouts using Windows Event Viewer
- Unlocking accounts using Active Directory tools

### Group Policy Troubleshooting
- Verifying policy application using `gpresult`
- Resolving issues related to incorrect OU placement

---

## Key Skills Demonstrated
- Active Directory user and group administration
- DNS and DHCP configuration
- Group Policy management and troubleshooting
- Helpdesk-level incident resolution
- Windows Server administration
- Technical documentation

---

## Screenshots
Supporting screenshots are available in the `/screenshots` folder and include:
- Active Directory OU structure
- Group Policy configuration
- Network adapter configuration
- Account lockout events

---

## Future Enhancements
- Introduce a dedicated firewall (pfSense)
- Separate routing from the Domain Controller
- Expand the lab into security monitoring
