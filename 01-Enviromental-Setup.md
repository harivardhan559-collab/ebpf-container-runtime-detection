# Phase 1 : Enviromental Setup

## 1. Introduction 
This phase focuses on preparing the Linux environment required for developing an eBPF-based runtime security monitoring system. Ubuntu is used as the primary development environment to install, configure, and execute the necessary security tools.
## 2. Objective
- Prepare a Linux environment for eBPF development.
- Understand the basic Linux environment and system configuration.
- Install and verify the required dependencies.
- Prepare the environment for container runtime monitoring.
- Establish a foundation for implementing runtime security mechanisms. 
## 3. System Requirements
Hardware Requirements

- Processor: Intel/AMD 64-bit processor.
- RAM: Minimum 4 GB (8 GB recommended).
- Storage: Minimum 20 GB free space.
- Virtualization support enabled.

Software Requirements

- Host OS: Windows.
- Virtualization Platform: Oracle VirtualBox.
- Guest OS: Ubuntu Linux.
- Terminal: Ubuntu Terminal.
- Container Platform: Docker (for subsequent implementation).
## 4. Environment Configuration

The project environment was configured using Ubuntu Linux running as a virtual machine through Oracle VirtualBox.

The following configurations were performed:

- Created and configured an Ubuntu virtual machine.
- Allocated the required memory and storage.
- Started the Ubuntu operating system.
- Accessed the Linux terminal.
- Verified the operating system and system information.
- Prepared the environment for installing project dependencies.


## 4. Commands & Explations

The following Linux commands were used to inspect and verify the environment.

Command 1:
"uname -a"

- Explanation - Displays kernel information, including the Linux kernel version and system architecture.

Command 2:
"lsb_release -a"

- Explanation - Displays Ubuntu distribution information and its version.

Command 3:
"whoami"

- Explanation: Displays the username of the currently logged-in user.

Command 4 :
"pwd"

- Explanation: Displays the current working directory.

Command 5 :
"df -h"

- Explanation : Displays available disk space(physical storage capacity of avaliable hardwares) and filesystem usage(how the physical device is organized and how much the device is currently taken up by the folders, the labels, and the index guides.) in a human-readable format.

Command 6 :
"free -h"

- Explanation : it is used for showing an  system's memory usage and avaliable and used RAM.


## 5. Execution
- The Ubuntu virtual machine was successfully started using Oracle VirtualBox.
- The Linux terminal was accessed, and the necessary system information was checked using basic Linux commands.
- The environment was prepared for the installation and configuration of eBPF-related tools and container security components.
## 6. Learning Outcomes
Through this phase, the following concepts were understood:

- Basic Linux environment configuration.
- Working with the Ubuntu terminal.
- Understanding Linux kernel and operating system information.
- Executing basic Linux commands.
- Preparing a Linux environment for eBPF-based security monitoring.


