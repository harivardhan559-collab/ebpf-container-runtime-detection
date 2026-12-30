# PHASE 6 – TETRAGON INSTALLATION AND CONFIGURATION

## 1. Introduction

This phase focuses on installing and configuring Tetragon, an eBPF-based runtime security observability and enforcement tool.

Tetragon monitors selected Linux kernel and runtime activities and provides security event information that can help analysts investigate suspicious behaviour.

In this project, Tetragon is used as the runtime monitoring component of an eBPF-driven container security system.

## 2. Objectives

- Understand Tetragon architecture and its relationship with eBPF.
- Verify Linux kernel and BTF prerequisites.
- Deploy Tetragon on the Ubuntu virtual machine.
- Verify that the Tetragon container is running.
- Inspect startup logs and runtime events.
- Prepare the environment for container-focused detection policies.



## 3. Tetragon Overview

Tetragon is an eBPF-based security observability and runtime enforcement tool.

It uses eBPF programs to observe selected kernel-level activities(the activities which takes inside the systemsuch as handling systemcalls,memory managements etc..) and provides information about processes, files, network activity and other runtime events.

### Role in this project

- Observe runtime activity.
- Collect relevant process and container context.
- Export events for security analysis.
- Support policy-based detection and enforcement in later phases.

## 4. Environment Verification

### Check Linux kernel

```bash
uname -r
```

Purpose: Verify the active Linux kernel version.

Actual output:

`[Add your output here]`

### Check BTF availability

```bash
ls -l /sys/kernel/btf/vmlinux
```

- Purpose: Verify that kernel BTF metadata is available.

- Why mount /sys/kernel/btf/vmlinux? (The "Translator Map")
-  To provide kernel BTF type metadata needed by Tetragon's BPF programs

- The Problem: Every version of Linux organizes its internal memory slightly differently. When Tetragon attaches to the Linux kernel to watch what's happening, it needs to know the exact layout of your specific kernel's data (like where a process name or user ID is stored in memory).

- The Solution: The /sys/kernel/btf/vmlinux file on your host machine is a built-in blueprint (BTF = BPF Type Format) of your exact kernel's memory layout.

- What mounting does: By sharing that file into the container (-v /sys/kernel/btf/vmlinux:/var/lib/tetragon/btf), Tetragon gets an instant map of your host kernel so its eBPF sensors can read data accurately without crashing or needing to be rebuilt from scratch.



Actual output:

`[Add your output here]`

### Check CPU architecture

```bash
uname -m
```

- Purpose: Identify the system architecture for selecting the appropriate deployment.
- prints your computer's CPU architecture (hardware platform)—essentially telling you what "language" your processor speaks so you download compatible software and container images.
Actual output:

`[Add your output here]`

### Check Docker

```bash
sudo docker --version
sudo docker info
```

Purpose: Verify Docker installation and engine availability.

Actual output:

`[Add your output here]`

## 6. Tetragon Installation

Tetragon was deployed using the official standalone Docker image.

```bash
sudo docker run -d --name tetragon --rm --pull always \
  --pid=host --cgroupns=host --privileged \
  -v /sys/kernel/btf/vmlinux:/var/lib/tetragon/btf \
  quay.io/cilium/tetragon:v1.8.0
```

### Command explanation

- `docker run`: Creates and starts a container.
- `-d`: Runs the container in the background.
- `--name tetragon`: Assigns a container name.
- `--rm`: automatically Removes the container when it stops.
- `--pull always`: Checks for the requested image.
- `--pid=host`: Shares the host process namespace.   eg:--pid=host tells Tetragon: "Process 4512 just ran cat /etc/shadow."
- `--cgroupns=host`: Shares the host cgroup namespace. eg: --cgroupns=host tells Tetragon: "And Process 4512 belongs to the web-app Docker container."
- `--privileged`: Provides the required elevated permissions.
- `-v`: Mounts the host BTF file inside the container.
- `quay.io/cilium/tetragon:v1.8.0`: Specifies the Tetragon image.(in this location where the exact image is persent we use this location to make use of the image.)

Installation output:

`[Add actual output here]`

## 7. Installation Verification

### Check running containers

```bash
sudo docker ps
```

Purpose: Verify that the Tetragon container is running.

Output:

`[Add actual output here]`

### Inspect Tetragon logs

```bash
sudo docker logs tetragon
```

Purpose: Inspect startup messages and identify errors.

Output:

`[Add relevant output here]`

### Follow live logs

```bash
sudo docker logs -f tetragon
```

Purpose: Observe new log entries while Tetragon is running.

Output:

`[Add relevant observations here]`

### Inspect container configuration

```bash
sudo docker inspect tetragon
```

Purpose: Examine the container's configuration and runtime state.

Output:

`[Add relevant observations here]`

## 8. Runtime Event Monitoring

Tetragon provides runtime event information that can help security analysts investigate system activity.

Events may include:

- Process execution.
- Process relationships.
- File activity.
- Network activity.
- Container-related context.

Actual event observations:

`[Add your verified observations here]`

## 9. Troubleshooting

Potential issues encountered during deployment include:

- Docker daemon connection errors.
- Missing kernel BTF metadata.
- Permission-related errors.
- Container startup failures.
- Image download failures.
- Missing or filtered event output.

Record the actual error and the resolution, if any:

`[Add your troubleshooting notes here]`

## 10. Learning Outcomes

After completing this phase, the following concepts should be understood:

- Tetragon's role in runtime security monitoring.
- The relationship between Tetragon and eBPF.
- Kernel prerequisites for Tetragon.
- Standalone deployment using Docker.
- Container and log verification.
- Runtime event visibility and its relevance to security analysis.

## 11. Project Relevance

Tetragon serves as the runtime monitoring component in the project, helping observe selected process and kernel activities.

The information collected can support the next stages of the project, where detection policies will be configured to identify suspicious container behaviour and support security investigation.



## 12. Conclusion

This phase establishes the Tetragon runtime monitoring environment on Ubuntu using Docker. It prepares the project for subsequent implementation of container-focused runtime monitoring, detection policies and security event analysis.
