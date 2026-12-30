# Phase 8 – Suspicious Activity Identification and Container Escape Detection

## 1. Introduction

In this phase, I explored how to distinguish normal container activities from unusual or potentially suspicious activities using Tetragon runtime monitoring.

The practical implementation involved running two terminals simultaneously:

- **Terminal 1:** Monitored runtime events using Tetragon.
- **Terminal 2:** Executed normal and controlled unusual-activity scenarios inside a Docker container.

The purpose was to understand how different process executions appear in runtime monitoring and how potentially suspicious activities can be identified for further investigation.

## 2. Objectives

- Understand the difference between normal and suspicious container activities.
- Monitor process execution and termination events using Tetragon.
- Understand shell execution and nested processes.
- Observe process behaviour inside Docker containers.
- Inspect container security configurations.
- Identify potential indicators associated with container escape risks.

## 3. Concepts Covered

### 3.1 Normal Activities

Normal activities are commands and processes expected during regular container operation.

Examples:

- Checking the current user using `whoami`.
- Checking user and group information using `id`.
- Listing directories using `ls`.
- Checking the hostname using `hostname`.
- Running a process using `sleep`.

### 3.2 Unusual or Suspicious Activities

Unusual activities are behaviours that may require additional investigation depending on the container's purpose.

Examples:

- Unexpected shell execution.
- Unusual nested shell processes.
- Unexpected execution of system utilities.
- Unexpected access to sensitive host resources.

**Important:** An unusual event does not automatically indicate an attack. Its context and surrounding process activity must be analysed.

### 3.3 Container Escape Indicators

A container escape occurs when a process inside a container gains access beyond its intended isolation boundary.

Potential security indicators include:

| Indicator | Description |
|---|---|
| Privileged container | Container running with elevated privileges |
| Host PID namespace | Container sharing the host process namespace |
| Sensitive host mounts | Unexpected access to host directories |
| Docker socket exposure | Container having access to the Docker daemon socket |
| Unexpected process behaviour | Processes behaving outside the expected container workload |



## 4. Practical Implementation

### Step 1 – Verify Tetragon

Command:

```bash
sudo docker ps
```

Purpose:

Checks whether the Tetragon monitoring container is running or not.

### Step 2 – Create the Phase 8 Test Container

Command:

```bash
sudo docker run -d --name phase8-demo --security-opt=no-new-privileges ubuntu:24.04 sleep infinity
```

Explanation:

- `docker run` creates and starts a container.
- `-d` runs it in the background because whenever cointainer gets created it automitacally gets inside the cointainer to view the events to stop this we need to use '-d' .
- `--name` assigns the name `phase8-demo`.
- `--security-opt=no-new-privileges` prevents processes from gaining additional privileges through set-user-ID or set-group-ID execution whenever the comand beging with sudo it has permisions to stop from gaining the permisions we need to use this .
- `ubuntu:24.04` specifies the Ubuntu image.
- `sleep infinity` keeps the container running By default, a Docker container exits immediately as soon as its main command finishes. Because a base ubuntu:24.04 image has no background web server or application running by default, launching it without a persistent command would cause it to start and immediately shut down..

### Step 3 – Start Runtime Monitoring

Terminal 1:

```bash
sudo docker exec -it tetragon tetra getevents -o compact
```

Purpose:

Continuously displays runtime events captured by Tetragon.

Terminal 1 was kept running while different activities were performed in Terminal 2.

### Step 4 – Perform Normal Activity Tests

All commands in this section were executed inside the test container.

**Test 1 – Check the current user**

```bash
sudo docker exec phase8-demo whoami
```

Purpose: Identifies the user executing the command.

**Test 2 – Check user and group information**

```bash
sudo docker exec phase8-demo id
```

Purpose: Displays user ID, group ID and group membership.

**Test 3 – List root directory**

```bash
sudo docker exec phase8-demo ls /
```

Purpose: Displays directories available inside the container.

**Test 4 – Check hostname**

```bash
sudo docker exec phase8-demo sh -c 'hostname'
```

Purpose: Displays the container hostname.

**Test 5 – Execute a process**

```bash
sudo docker exec phase8-demo sleep 10
```

Purpose: Runs a process for 10 seconds to observe process execution and termination.

### Step 5 – Perform Controlled Unusual-Activity Tests

**Test 6 – Execute a nested shell**

```bash
sudo docker exec phase8-demo sh -c 'sh -c "id; sleep 5"'
```

Purpose:

Creates a nested shell process and executes commands through it.

This helps understand parent-child process relationships and how multiple process executions appear in runtime monitoring.

**Test 7 – Execute multiple utilities**

```bash
sudo docker exec phase8-demo sh -c 'whoami; id; uname -a; ps'
```

Purpose:

Executes multiple Linux utilities through a shell.

This helps observe multiple process executions and understand how shell commands create additional processes.

**Test 8 – Execute another nested shell**

```bash
sudo docker exec phase8-demo sh -c 'sh -c "sleep 15"'
```

Purpose:

Creates another nested shell execution and runs a process for 15 seconds.

## 6. Understanding `sh` and `-c`

`sh` sh is a command-line interpreter that provides an interface to execute commands within the Linux environment. Inside a container, spawning sh is treated as an unusual or potentially suspicious event because production containers typically run dedicated application processes rather than interactive shells. Unexpected shell execution often indicates manual reconnaissance, chained command execution, or an early attempt to probe the container environment for host-level misconfigurations and container escape paths.

`-c` instructs the shell to execute the command string supplied after it.

Example:

```bash
sh -c 'whoami; id; ls /'
```

Here:

- `sh` starts the shell.
- `-c` instructs it to execute the supplied command string.
- `;` separates multiple commands.
- The shell executes the commands sequentially.

This is useful when executing multiple commands through a single Docker execution.

## 7. Container Security Configuration Inspection

Docker inspect was used to examine the security configuration of the test container.

Command:

```bash
sudo docker inspect phase8-demo --format '{{.HostConfig.Privileged}}'
```

Purpose:

This command is a security health check for your container. Instead of printing hundreds of lines of raw technical data, it pulls out only the three most critical settings that determine whether a hacker inside the container could break out and take over your main host computer (a "container escape").

Checks whether the container is running in privileged mode.

Expected output for the test container:

```text
false
``` 

Additional inspection command:

```bash
sudo docker inspect phase8-demo --format 'Privileged={{.HostConfig.Privileged}} PIDMode={{.HostConfig.PidMode}} Mounts={{json .Mounts}}'
```


**Purpose:**

Performs a quick security check on the container's isolation boundaries to see if a process inside could escape to the host machine:

* **Privileged mode configuration (`Privileged`):** Checks if the container has full admin/hardware access to the host (`true`) or is safely restricted (`false`).
* **PID namespace configuration (`PIDMode`):** Checks if the container can see or interfere with processes running on the main host OS (`host`) or is isolated to its own processes (blank).
* **Container mount information (`Mounts`):** Checks if any sensitive folders from the host computer are shared inside the container (`[]` means no external folders are mounted).

**Safe Baseline:** A properly isolated container should return `Privileged=false PIDMode= Mounts=[]`.

These settings help identify potentially risky container configurations.

## 8. Normal vs Suspicious Activity Analysis

| Activity | Classification | Reason |
|---|---|---|
| `whoami` | Normal | Checks current user |
| `id` | Normal | Displays user and group information |
| `ls /` | Normal | Lists container directories |
| `hostname` | Normal | Checks container hostname |
| `sleep 10` | Normal | Executes a temporary process |
| Nested shell execution | Context-dependent | May require investigation if unexpected |
| Multiple utility execution | Context-dependent | Must be compared with expected workload |

## 9. Runtime Monitoring Observations

During the practical implementation, Tetragon was used to observe process activity generated inside the test container.

The important event information to examine includes:

- Process name.
- Executable path.
- Process ID (PID).
- Parent process information, when available.
- Container identity or context.
- Process execution and termination events.

The monitoring exercise demonstrated how container activities can be observed through runtime event collection.




## 10. Learning Outcomes

After completing this phase, I gained an understanding of:

- Difference between normal and unusual container activities.
- Runtime event monitoring using Tetragon.
- Process execution and termination.
- Shell execution and nested processes.
- Docker container security configurations.
- Potential indicators associated with container escape risks.
- Importance of analysing process behaviour in its execution context.

## 11. Conclusion

In Phase 8, I performed practical experiments to understand normal and unusual activities inside Docker containers.

Using Tetragon, I explored runtime process monitoring while executing different commands inside a test container. I also inspected Docker security configurations to understand potential container escape indicators.

This phase provides the foundation for developing a Python-based detection engine in Phase 9, which will analyse collected runtime events, apply detection rules, classify suspicious activities and generate security alerts.