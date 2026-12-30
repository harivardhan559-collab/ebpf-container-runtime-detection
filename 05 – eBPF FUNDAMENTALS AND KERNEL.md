# PHASE 5 – eBPF FUNDAMENTALS AND KERNEL-LEVEL MONITORING

## 1. Introduction

Extended Berkeley Packet Filter (eBPF) is a Linux kernel technology that allows small, verified programs to execute within the kernel.

It provides capabilities for observing system activities, monitoring processes, analysing network events and implementing runtime security mechanisms.

This phase focuses on understanding eBPF architecture, Linux kernel fundamentals, monitoring tools and practical process tracing.

The knowledge gained in this phase will be used in the project **"eBPF-Driven Runtime Defense Against Container Escape Attacks."**

## 2. Objectives

- Understand Linux kernel architecture.
- Differentiate user space and kernel space.
- Understand system calls and process execution.
- Study eBPF architecture and its components.
- Understand eBPF programs, maps, hooks and verifiers.
- Install and explore eBPF monitoring tools.
- Execute basic eBPF tracing programs.
- Monitor Linux process execution.
- Understand the application of eBPF in runtime security.


## 3. Linux Kernel Fundamentals

### 3.1 Linux Kernel

The Linux kernel is the core component of the operating system. It manages system resources such as CPU, memory, processes, devices and network communication.

### 3.2 User Space and Kernel Space

User space is where normal applications execute, whereas kernel space is where the Linux kernel manages privileged system operations.

Applications communicate with the kernel through system calls.

### 3.3 System Calls

System calls provide an interface through which applications request services from the kernel.

Examples include:

- execve() – Executes a program.
- openat() – Opens a file.
- read() – Reads data.
- write() – Writes data.
- clone() – Creates a process or thread.

### 3.4 Commands Used

```bash
uname -r
```
Displays the running Linux kernel version.

```bash
uname -a
```
Displays detailed system and kernel information.

```bash
ps aux
```
Displays running processes.

```bash
cat /proc/version
```
Displays Linux kernel build information.

```bash
ls /proc
```
Explores the process and kernel information exposed through the proc filesystem.

## 4. Introduction to eBPF

eBPF stands for Extended Berkeley Packet Filter.

It enables verified programs to execute in the Linux kernel and observe or influence selected system operations.

### Applications of eBPF

- Process monitoring.
- System call tracing.
- Network monitoring.
- File access monitoring.
- Runtime security.
- Performance analysis.
- Container activity monitoring.

### Importance in Cybersecurity

eBPF provides visibility into selected kernel-level activities. Security tools can use this information to identify suspicious behaviour and generate security events.

## 5. eBPF Architecture

The important components of eBPF architecture are:

### 5.1 eBPF Programs

Small programs that execute when a particular event or hook is triggered.

### 5.2 eBPF Maps

Data structures used to store information and share data between eBPF programs and user-space applications.

### 5.3 eBPF Hooks

Attachment points that allow eBPF programs to observe or act on selected kernel events.(A hook is the exact checkpoint that alert the kernel: "Whenever this specific event takes place, turn my eBPF program and run it.")

Examples include tracepoints, kprobes and LSM hooks.

### 5.4 eBPF Verifier

Checks eBPF programs before they are loaded into the kernel to help ensure safe execution.

### 5.5 JIT Compiler

Just-In-Time compilation can translate verified eBPF bytecode into native machine instructions.

## 6. Tools Used

| Tool | Purpose |
|---|---|
| bpftool | Inspect eBPF programs, maps and kernel capabilities |
| bpftrace | Write and execute tracing programs |
| Clang | Compile eBPF-related programs |
| LLVM | Provides compiler infrastructure |
| libbpf | Provides libraries for eBPF development |

## 7. Installation and Verification

### 7.1 Update package information

```bash
sudo apt update
```

Refreshes Ubuntu package information.

### 7.2 Install required tools

```bash
sudo apt install bpftool bpftrace clang llvm libbpf-dev build-essential
```

Installs the tools and supporting development packages required for eBPF exploration.

- **bpftool** - is used to monitor and determine which ebpf programing is running inside an kernel. It inspects loaded eBPF programs and maps, and checks what eBPF features your kernel supports.

- **bpftracer** - its an spy which let you to inspects(tracing) what exactly an kernel is working with single line of code rather than complex code. It acts as  quick, one-line tracer to observe kernel events live without writing full C programs.

- **Clang & LLVM** - they work together as a two-part compiler pipeline. Clang acts as the front-end that reads and checks your C code, and LLVM acts as the back-end that translates it into eBPF bytecode (rather than regular x86 CPU machine code).

 - **libbpf** -    the delivery library that loads the bytecode from user space into the kernel via the bpf() system call and attaches it to hooks. The kernel itself runs the eBPF Verifier during that loading step to make sure the bytecode is safe before accepting it.


### 7.3 Verify installations

```bash
sudo bpftool version
```

Displays the bpftool version.

```bash
bpftrace --version
```

Displays the bpftrace version.

```bash
clang --version
```

Displays Clang compiler information.

## 8. Exploring eBPF Capabilities

### 8.1 Check kernel features

```bash
sudo bpftool feature probe
```

- Checks the eBPF-related capabilities supported by the running kernel.

- feature – The specific eBPF capabilities inside the kernel (such as certain program types, map types, or helper functions).

- probe – Test/inspect to see what is actually available on this machine


### 8.2 List loaded eBPF programs

```bash
sudo bpftool prog show
```

Displays currently loaded eBPF programs.

### 8.3 List eBPF maps

```bash
sudo bpftool map show
```

Displays available eBPF maps.

### 8.4 Explore system call tracepoints

```bash
sudo bpftrace -l 'tracepoint:syscalls:sys_enter_*'
```

- Lists available syscall-entry tracepoints.

-  it is used for Discovery before monitoring Before writing a monitoring rule (like watching execve), you run this command to verify the exact spelling and availability of that kernel tracepoint on your Ubuntu 26.04 VM. 

- -l — List Flag (--list): Tells bpftrace not to run a live monitoring program yet, but simply to search and print out matching probe names.

- 'tracepoint:syscalls:sys_enter_*' : The Probe Filter Pattern tracepoint (Probe Type): sys_enter_* (Event Name + Wildcard): Matches every event that fires at the entry (enter) of a system cal

## 9. Practical Implementation

### 9.1 First eBPF tracing program

```bash
sudo bpftrace -e 'BEGIN { printf("Hello! eBPF is working\n"); }'
```

This program uses the BEGIN probe to print a message when the tracing program starts.(-e: Stands for execute—tells bpftrace to run the inline script inside the single quotes rather than reading from a file.

- BEGIN: A built-in special probe (hook) that triggers once the exact moment your tracing session starts. in simple notifies to ebpf trace to lookafter the pargram has started.
 
 - { printf(...); }: The action block that prints your confirmation message to the terminal.)

### 9.2 Process execution monitoring

```bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("Process: %s | PID: %d\n", comm, pid); }'
```

This program monitors the execve system call and displays the process name and process ID whenever the selected tracepoint is triggered.

- What it does: Acts as a live security camera watching every time any program on your system (or inside a Docker container) tries to launch a new command.
- tracepoint:syscalls:sys_enter_execve: The hook (checkpoint). Whenever any application invokes the execve system call to execute a binary, the kernel hits this entry point and triggers your script.

- comm: A built-in bpftrace variable that grabs the command name (e.g., ls, whoami, bash).

- pid: A built-in bpftrace variable that grabs the Process ID of the task triggering the syscall.

- printf("Process: %s | PID: %d\n", comm, pid);: Formats and prints both values live to your screen (%s for the string name, %d for the integer PID).
### 9.3 Testing process monitoring

Execute commands such as:

```bash
whoami
```

```bash
ls
```

```bash
sudo docker ps
```

Observe the output in the terminal running bpftrace.

Stop the tracing program using:

```bash
Ctrl + C
```

## 10. Execution and Observations

Record the actual results obtained during practical implementation.

Suggested observations:

1. Linux kernel information was examined.
2. User-space and kernel-space concepts were studied.
3. eBPF architecture and its components were explored.
4. eBPF monitoring tools were installed and verified.
5. Kernel eBPF capabilities were inspected.
6. Loaded eBPF programs and maps were examined.
7. System call tracepoints were explored.
8. A basic bpftrace program was executed.
9. Process execution monitoring was tested.

## 11. Learning Outcomes

After completing this phase, the following concepts and practical skills were covered:

- Understanding Linux kernel architecture.
- Understanding system calls and process execution.
- Understanding eBPF architecture.
- Identifying the functions of eBPF programs, maps, hooks and verifiers.
- Exploring eBPF capabilities using bpftool.
- Writing basic tracing programs using bpftrace.
- Observing Linux process execution events.
- Understanding the role of eBPF in runtime security monitoring.

## 12. Relevance to the Main Project

- This phase establishes the technical foundation for implementing runtime security monitoring.

- Docker provides the container environment, while eBPF provides kernel-level monitoring capabilities.

- These capabilities will be used with Tetragon in the upcoming phases to observe process execution, monitor suspicious runtime activities, generate security events and investigate potential container escape attempts.



## 13. Conclusion

- This phase introduced the fundamentals of eBPF and Linux kernel-level monitoring. The practical exercises provided an understanding of how eBPF tools can observe selected system activities and process execution events.

- The concepts and skills developed in this phase provide the foundation for the upcoming implementation of Tetragon-based runtime monitoring and container security mechanisms.