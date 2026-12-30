# Phase 9: Python-Based Runtime Detection Engine

## 1. Overview

Phase 9 focuses on developing a Python-based runtime detection engine that analyses process execution events collected by **Tetragon** from Docker containers.

The detection engine monitors container activities, evaluates process events against predefined security rules, classifies potentially suspicious behaviour, and generates security alerts for further investigation.

The main objective is to identify possible indicators of container escape attempts and privilege-related activities at runtime.

## 2. Objectives

- Integrate Tetragon runtime events with a Python detection engine.
- Monitor process execution activities inside Docker containers.
- Identify suspicious commands and sensitive resource references.
- Apply rule-based detection to classify runtime activities.
- Reduce false positives by considering command context.
- Record runtime events and security alerts for further analysis.


## 3. System Architecture

The Phase 9 detection workflow is:

```text
Docker Container
       |
       v
Tetragon Runtime Monitoring
       |
       v
Process Execution Events
       |
       v
Python Detection Engine
       |
       v
Rule-Based Analysis
       |
       v
Event Classification
       |
       +----------------------+
       |                      |
       v                      v
Runtime Event Logs      Security Alerts
      
        
```

## 4. Technologies Used

| Technology | Purpose                             |
| ---------- | ----------------------------------- |
| Python     | Detection engine development        |
| Tetragon   | Runtime process monitoring          |
| eBPF       | Kernel-level event observation      |
| Docker     | Container environment               |
| JSONL      | Structured event and alert storage  |
| Ubuntu     | Development and testing environment |

## 5. Detection Rules

The engine uses predefined rules to identify potentially suspicious runtime activities.

### Rule 1: Sensitive Resource References

Identifies process arguments containing references to sensitive system resources, such as:

- `/etc/shadow`
- `/etc/sudoers`
- `/root/.ssh`
- `/var/run/docker.sock`
- `/proc/1/root`
- `/var/run/secrets`

**Purpose:** Identify possible attempts to interact with sensitive system resources.

### Rule 2: Privilege and Namespace-Related Commands

Monitors commands associated with privilege changes and namespace manipulation, including:

- `sudo`
- `su`
- `nsenter`
- `unshare`
- `chroot`
- `setcap`
- `mount`
- `modprobe`

**Purpose:** Detect activities that may indicate privilege escalation or attempts to access resources outside the expected container environment.

### Rule 3: Identity Enumeration

Monitors commands such as:

- `id`
- `whoami`
- `groups`

**Purpose:** Identify identity and permission discovery activities that may be relevant when combined with other suspicious behaviour.

### Rule 4: Permission Modification

Monitors commands such as:

- `chmod`
- `chown`

**Purpose:** Identify potentially unusual permission modifications based on the applicable detection conditions.

**Note:** A command match is an indicator for investigation, not proof of malicious activity or a successful container escape.

## 6. Event Classification

Runtime events are evaluated and classified according to their detection results.

| Classification | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| Normal         | No configured suspicious condition matched                  |
| Needs Review   | Activity requires additional context or investigation       |
| Suspicious     | Activity matched configured suspicious detection conditions |

The engine also uses severity levels:

- **HIGH:** Stronger indicators involving sensitive resources or potentially dangerous operations.
- **MEDIUM:** Privilege or namespace-related activities requiring investigation.
- **LOW:** Lower-risk activities that may be relevant when correlated with other events.

The classification considers the command and available event context. Administrative activity is not automatically treated as malicious, and administrator privileges alone do not guarantee that an operation is safe.

## 7. Logging and Alert Generation

The detection engine maintains structured records of runtime activities and detected alerts.

The expected output files are:

**`runtime_events.jsonl`**

Stores captured runtime process events for monitoring and analysis.

**`security_alerts.jsonl`**

Stores events that match the configured detection conditions, along with their classification and severity information.

JSON Lines (JSONL) format allows each event to be stored as an individual JSON record, making it suitable for further processing and dashboard integration.

## 8. Implementation and Execution



### Step 1: Navigate to the project directory

```bash
cd ~/ebpf-phase9
```

### Step 2: Activate the Python virtual environment

```bash
source phase10-env/bin/activate
```

### Step 3: Run the detection engine

```bash
python3 detection_engine.py
```

The engine connects to the Tetragon event stream and processes incoming runtime events.

### Step 4: Generate test activities

Use another terminal to execute harmless commands inside the test container.

```bash
sudo docker exec phase8-demo whoami
sudo docker exec phase8-demo id
sudo docker exec phase8-demo ls /
```

Test selected detection indicators:

```bash
sudo docker exec phase8-demo nsenter --help
sudo docker exec phase8-demo sudo --help
sudo docker exec phase8-demo sh -c 'echo /etc/shadow'
```

These commands are intended to generate process execution events for testing. They do not perform a container escape or read sensitive files.

### Step 5: Verify generated logs

```bash
ls -lh runtime_events.jsonl security_alerts.jsonl
```

Check the number of recorded events:

```bash
wc -l runtime_events.jsonl security_alerts.jsonl
```

Display the latest security alerts:

```bash
tail -n 10 security_alerts.jsonl
```

## 9. Testing and Validation

The detection engine can be tested using both normal container activities and selected suspicious indicators.

| Test Activity      | Expected Purpose                    |
| ------------------ | ----------------------------------- |
| `whoami`           | Identity enumeration                |
| `id`               | User and group information          |
| `ls /`             | Normal filesystem listing           |
| `nsenter --help`   | Namespace-related command detection |
| `sudo --help`      | Privilege-related command detection |
| `echo /etc/shadow` | Sensitive path reference detection  |

Actual classification depends on the implemented detection rules and available event context.

A sensitive path appearing in process arguments does not establish that the file was successfully accessed. Similarly, a suspicious command does not establish that container escape occurred.

## 10. Outcome

The Phase 9 implementation establishes a Python-based rule-driven runtime detection layer that:

- Processes runtime events collected through Tetragon.
- Identifies selected suspicious process activities.
- Classifies events according to configured rules.
- Generates structured runtime logs and security alerts.
- Provides output that can be consumed by the Phase 10 dashboard.

This phase connects kernel-level runtime monitoring with application-level security analysis.

