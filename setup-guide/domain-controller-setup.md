# Domain Controller Setup Guide

## Overview

This guide documents the setup of a basic Active Directory home lab using a Windows Server virtual machine as the Domain Controller and a Windows client machine joined to the domain.

## Environment

- VirtualBox
- Windows Server
- Windows 10 or Windows 11 client
- Internal lab network

## Steps

### 1. Install Windows Server
Install Windows Server in a virtual machine and assign a static IP address.

### 2. Rename the Server
Rename the server to something identifiable, such as:

`DC01`

Restart after renaming.

### 3. Install Active Directory Domain Services
Use Server Manager to install:

- Active Directory Domain Services
- DNS Server

### 4. Promote Server to Domain Controller
Promote the server and create a new forest.

Example domain name:

`lab.local`

### 5. Verify AD and DNS
After restart, verify:

- Active Directory Users and Computers opens correctly
- DNS Manager shows the new zone
- Domain services are running

### 6. Join Client Machine to Domain
On the Windows client machine:

- Set DNS to point to the Domain Controller IP
- Join the machine to the `lab.local` domain
- Restart the client
- Log in using a domain user account

## Outcome

The environment simulates a basic enterprise domain where users, groups, permissions, and workstation logins can be tested.

## Notes

This setup provides a safe lab for practicing common help desk and system administration tasks such as password resets, user provisioning, and account troubleshooting.