# Week 2 Lab Notes: Ubuntu Server VM Installation

## 1. Virtual Machine Specifications
- **Operating System:** Ubuntu Server 22.04 LTS (64-bit)
- **Allocated Memory (RAM):** 2048 MB
- **Allocated Processors (CPU):** 2 Cores
- **Virtual Hard Disk:** 30 GB (VDI, Dynamically Allocated)
- **Network Mode:** NAT (IP Address: 10.0.2.15)
- **Snapshot Name:** `Clean Install – Ubuntu Server`

---

## 2. Installation Summary
1. Created a new VM in VirtualBox named `Ubuntu_Server` with Linux / Ubuntu (64-bit) profile.
2. Allocated 2048 MB RAM and 2 vCPU cores.
3. Created a 30 GB dynamically allocated VDI hard disk.
4. Attached the Ubuntu Server ISO image to the optical storage drive.
5. Completed OS setup (Language: English, configured user `sysadmin`, and enabled OpenSSH Server).
6. Logged in via the TTY console and verified network connectivity.
7. Created the clean install snapshot in VirtualBox.

---

## 3. Screenshots

### VM Settings
![Ubuntu Server Settings](ubuntu_settings.jpg)

### Successful OS Login
![Ubuntu Server Login](ubuntu_login.jpg)