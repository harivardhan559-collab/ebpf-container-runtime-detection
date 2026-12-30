# Phase 3: Linux Fundamentals

## 1. Introduction

Linux is an open-source operating system widely used in servers, cloud environments, and cybersecurity. Understanding Linux fundamentals is important for monitoring system activities, investigating processes, checking permissions, and analysing system logs.

This phase covers the basic Linux concepts required for runtime security monitoring and SOC investigations.

## 2. Objective

- Understand the Linux file system structure.
- Learn how to identify and inspect running processes.
- Understand process IDs and parent process IDs.
- Learn Linux users and file permissions.
- Understand Linux services and system logs.
- Practise basic commands used during security investigations.


## 4. Linux File System

Linux uses a hierarchical file system structure.

Important directories:

| Directory | Purpose                                                      |
| --------- | ------------------------------------------------------------ |
| `/home`   | Stores normal users' personal files.                         |
| `/etc`    | Contains system configuration files.                         |
| `/var`    | Stores variable data, including logs.                        |
| `/bin`    | Contains essential command binaries.                         |
| `/root`   | Home directory of the root user.                             |
| `/tmp`    | Stores temporary files.                                      |
| `/proc`   | Provides information about running processes and the kernel. |

## 5. Process Management

A process is an instance of a running program.

Important concepts:

- **PID:** Process ID, a unique identifier assigned to a process.
- **PPID:** Parent Process ID, which identifies the process that started another process.
- **Process Tree:** Represents parent-child relationships between processes.

Commands practised:

```bash
ps aux
```

Displays running processes with details such as user, PID, CPU usage, memory usage, and command.

```bash
ps -ef
```

Displays running processes, including PID and PPID.

```bash
pstree -p
```

Displays processes in a tree structure with their PIDs.

```bash
ps -p 1600 -o pid,ppid,user,args
```

Displays selected information about a particular process. Replace `1600` with an actual PID.

**SOC Relevance:** Process information helps analysts investigate suspicious programs, identify parent-child relationships, and understand which user started a process.

## 6. Users and File Permissions

Linux supports multiple users and permission levels.

Basic permissions:

- `r` – Read
- `w` – Write
- `x` – Execute

Example:

```text
-rwxr-xr--
```

Permission values:

| Permission  | Numeric value |
| ----------- | ------------: |
| Read (r)    |             4 |
| Write (w)   |             2 |
| Execute (x) |             1 |

Commands practised:

```bash
ls -l
```

Displays file permissions, ownership, and other file details.

```bash
chmod 755 script.sh
```

Changes the file permissions so the owner has full permissions and the group and others have read and execute permissions.

**SOC Relevance:** File permissions help analysts identify unusual access rights and understand which users can read, modify, or execute files.

## 7. Linux Services

A service is a background program that provides a particular system function.

Examples include Docker, SSH, and cron.

Commands practised:

```bash
sudo systemctl status docker
```

Checks the current status of the Docker service.

```bash
sudo systemctl start docker
```

Starts the Docker service.

```bash
sudo systemctl stop docker
```

Stops the Docker service.

```bash
sudo systemctl restart docker
```

Restarts the Docker service.

**SOC Relevance:** Monitoring services helps identify unexpected service failures, restarts, and suspicious changes in system behaviour.

## 8. System Logs

System logs record activities and events occurring within the operating system.

Important log locations:

| Log                 | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| `/var/log/syslog`   | General system messages (where configured).       |
| `/var/log/auth.log` | Authentication-related events (where configured). |
| `/var/log/kern.log` | Kernel-related messages (where configured).       |

Commands practised:

```bash
sudo journalctl -n 20
```

Displays the latest 20 system journal entries.

```bash
sudo journalctl -u docker
```

Displays journal entries related to the Docker service.


**SOC Relevance:** Logs help security analysts investigate authentication activity, service failures, and other system events.

- systemd is the system and service manager that initializes, manages, and coordinates everything running on the operating system after the Linux kernel boots up.
- journalctl is the command-line tool used to query, view, and filter the logs (called the journal) collected by systemd. Instead of reading traditional plain-text log files line-by-line (like /var/log/syslog), systemd captures logs directly from the kernel, startup scripts, and system services, storing them in a binary, indexed format.


## 9. Learning Outcomes

After completing this phase, I gained practical knowledge of:

- Linux file system structure and important directories.
- Process management and parent-child process relationships.
- Linux users and file permissions.
- Managing and checking system services.
- Examining system logs using `journalctl`.
- Basic Linux investigation techniques relevant to SOC operations and runtime security monitoring.

## 10. Conclusion

This phase established the Linux fundamentals required for the project. Understanding processes, permissions, services, and logs will help in the upcoming phases involving Docker, eBPF, and Tetragon-based runtime monitoring.
