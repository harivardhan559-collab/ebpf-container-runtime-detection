# PHASE 4 – DOCKER FUNDAMENTALS AND CONTAINER MANAGEMENT

## 1. Introduction

Docker is an open-source platform used to develop, package, and run applications inside isolated environments called containers.

A container provides an isolated environment in which an application and its dependencies can run independently of the host system.

In this phase, Docker was introduced as a fundamental technology for the project **"eBPF-Driven Runtime Defense Against Container Escape Attacks."**

Understanding Docker is important because our project focuses on monitoring container activities, identifying suspicious behaviour, and detecting potential container escape attempts using eBPF-based security tools.

## 2. Objective

The main objectives of this phase are:

- To understand Docker and its importance in containerization.
- To learn the difference between Docker images and containers.
- To install and verify Docker Engine on Ubuntu.
- To create and execute Docker containers.
- To understand container lifecycle and status.
- To inspect container information and analyse container logs.
- To establish a basic container environment for future security monitoring.



## 3. Commands Used and Their Explanations

### 3.1 Checking Docker Version

**Command:**
```bash
sudo docker --version
```

**Explanation:**

This command displays the installed Docker version. It helps verify whether Docker has been successfully installed on the Ubuntu system.

### 3.2 Checking Docker Engine Information

**Command:**
```bash
sudo docker info
```

**Explanation:**

This command displays detailed information about Docker Engine, including the number of containers, images, storage drivers, server configuration, and other system details. It also helps verify communication between the Docker client and Docker daemon.(client is the pesron who is currently making use of the docker and daemon is the software which maintaains the revelent docker software)

### 3.3 Listing Docker Images

**Command:**
```bash
sudo docker images
```

**Explanation:**

This command displays all Docker images available locally.

A Docker image acts as a template used to create containers. It contains the application and the necessary dependencies required to run it.(docker image is an script which is used to create an cointainer.Basically it acts as an blueprint for creating cointainer.)

### 3.4 Listing Running Containers

**Command:**
```bash
sudo docker ps
```

**Explanation:**

This command displays all currently running Docker containers.

If the output is empty, it indicates that no containers are currently running.(ps - its used to dispaly the process status)

### 3.5 Listing All Containers

**Command:**
```bash
sudo docker ps -a
```

**Explanation:**

This command displays all Docker containers, including both running and stopped containers.

The STATUS column indicates the current state of each container.

For example:
- Up – Container is currently running.
- Exited – Container has stopped.
- Created – Container has been created but has not started.

### 3.6 Creating and Running an Ubuntu Container

**Command:**
```bash
sudo docker run -it ubuntu bash
```

**Explanation:**

This command creates and starts an interactive Ubuntu container.

- `docker run` creates and starts a container.
- `-i` keeps standard input open.(it generally used for interacting purpose with the cointainer)
- `-t` provides an interactive terminal.(it provides an terminal for the bash scripting purpose)
- `ubuntu` specifies the Docker image.(name of the docker image)
- `bash` opens a Bash shell inside the container.

This allows us to interact directly with the Ubuntu environment running inside Docker.

### 3.7 Executing Basic Linux Commands Inside the Container

**Commands:**
```bash
whoami
```

Displays the current user inside the container.

```bash
ps aux
```

Displays the processes running inside the container.(a is for dispalying all the processes and u is for in the user readable form amd  x is for displaying the background processes.)

```bash
cat /etc/os-release
```

Displays information about the operating system installed inside the container.

These commands help understand the internal environment and process behaviour of a Docker container.

### 3.8 Exiting the Container

**Command:**
```bash
exit
```

**Explanation:**

This command exits the interactive Bash shell.

When the shell is the container's main process, exiting it also stops the container.

The container remains available and can be viewed later using `docker ps -a`.

### 3.9 Inspecting Container Information

**Command:**
```bash
sudo docker inspect <container_id>
```

**Explanation:**

This command displays detailed information about a particular container in JSON format.

It provides details such as:
- Container ID and configuration.
- Network settings.
- Mount information.
- Runtime state.
- Process and execution configuration.

It is useful for understanding the internal configuration of containers.

### 3.10 Checking Container Logs

**Command:**
```bash
sudo docker logs <container_id>
```

**Explanation:**

This command displays the logs generated by a container.

Container logs help identify application output, errors, and other information generated during execution.

They are useful when troubleshooting containers that have stopped unexpectedly.
### 3.11 Checking Container Logs

**Command:**
```bash
sudo docker logs -f <container_id>
```

**Explanation:**
where -f is basically used for displayinr the current logs which takes palce at a time.

## 4. Execution and Observations

During this phase, Docker was verified and basic container-management operations were performed.

The following observations were made:

1. Docker version information was successfully displayed.
2. Docker Engine information was retrieved using `sudo docker info`.
3. Local Docker images were checked.
4. Running containers were checked using `sudo docker ps`.
5. All available containers were displayed using `sudo docker ps -a`.
6. Some containers showed an `Exited` status, indicating that their main processes had stopped.
7. Container information and logs were explored to understand container behaviour.

**Observation:**

An `Exited` status does not necessarily indicate a Docker installation failure. It means that the main process inside the container has terminated. The exit code and logs can help determine the reason.

## 5. Learning Outcomes

After completing this phase, I gained knowledge about:

- Understanding Docker architecture and containerization.
- Differentiating Docker images and containers.
- Verifying Docker installation and Docker Engine status.
- Creating and running interactive containers.
- Executing Linux commands inside containers.
- Understanding container lifecycle and execution status.
- Inspecting container configurations and analysing logs.
- Understanding the importance of containers in modern application deployment and security.

## 6. Relevance to the Main Project

This phase establishes the foundation for the project **"eBPF-Driven Runtime Defense Against Container Escape Attacks."**

Docker provides the container environment in which applications execute. Understanding its functionality and internal behaviour is necessary before implementing runtime security monitoring.

In the upcoming phases, eBPF-based security tools such as Tetragon will be explored to monitor runtime activities, identify suspicious system behaviour, generate security alerts, and support the detection of potential container escape attacks.



## 7. Conclusion

In this phase, Docker fundamentals and container-management operations were explored successfully. The practical exercises provided an understanding of container creation, execution, monitoring, and troubleshooting.

This knowledge establishes the necessary foundation for the upcoming implementation of eBPF-based runtime monitoring and container security mechanisms.