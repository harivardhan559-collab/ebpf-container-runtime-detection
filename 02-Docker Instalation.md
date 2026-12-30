# Phase 2 : Docker Instalation

## 1. Introduction 


- Docker is a containerization platform used to build, run, and manage containers. Containers provide isolated environments for running applications while sharing
 the host operating system's kernel.

- In this project, Docker is used to create and manage containers so that their runtime activities can be monitored using eBPF-based security tools such
as Tetragon.

## 2. Objective

- Install Docker Engine on the Ubuntu virtual machine.
- Configure and start the Docker service.
- Verify that Docker is installed correctly.
- Run a test container using the official Hello World image.
- Prepare Docker for runtime monitoring in the next project phases.

## 3. System Requirements

- Operating System: Ubuntu 26.04 LTS
- Architecture: x86_64 (AMD64)
- Kernel: 7.0.0-28-generic
- Containerization Platform: Docker Engine
- Virtualization Software: Oracle VirtualBox 7.2.8
- Internet Connection: Required for downloading Docker packages and images.

## 4. Commands and Explanations

### 4.1 Checking Existing Docker Installation

**Command:** 
```bash
dpkg -l | grep -i docker
```
**Purpose:** Checks whether Docker-related packages are already installed in a particular system or not.

**Explanation:**
- `dpkg` is a package management tool in Ubuntu.
- `-l` lists installed packages in ubuntu.
- `|` (pipe) passes the output of one command to another.
- `grep` searches for matching text present in the system.
- `-i` makes the search case-insensitive(its uesd to search the word docker it  will successfully find docker, Docker, DOCKER, or even DoCkEr etc..).
- `docker` is the text being searched.

**Learning:** Learned how to check whether Docker packages are already installed before starting a new installation.

### 4.2 Updating Package Lists

**Command:**
```bash
sudo apt update
```

**Purpose:** Updates the package information available to Ubuntu.

**Explanation:**
- `sudo` runs a command with administrator privileges.
- `apt` is Ubuntu's package management tool.(generally its used for installing an software)
- `update` refreshes the list of available packages and their versions from configured repositories.

**Learning:** Understood why package lists should be updated before installing new software.

### 4.3 Installing Required Dependencies

**Command:**
```bash
sudo apt install ca-certificates curl
```

**Purpose:** Installs the required tools for downloading Docker's repository key securely.

**Explanation:**
- `apt install` installs software packages.
- `ca-certificates` provides trusted certificate authorities for verifying secure connections.(A CA (Certificate Authority) certificate is used to verify the identity of a server so the system knows it is talking to the genuine service (like Docker's download server) and not an imposter. Once that verification succeeds, your system trusts the server, allowing curl)
- `curl` is a command-line tool used to download data from URLs. 
(A command-line tool used to transfer data to or from a server.Why it's needed: When you want to download a file, a package, or a security key directly from a web link straight into your terminal without opening a web browser, curl is the utility that makes the request and grabs it for the actual usuage)

**Learning:** Learned about the basic dependencies required before adding an external software repository.

### 4.4 Recovering from Package Installation Issues

During installation, a network interruption caused some package configuration work to remain incomplete.

**Command 1:**
```bash
sudo dpkg --configure -a
```

**Purpose:** Configures packages that were unpacked but not fully configured.

**Command 2:**
```bash
sudo apt --fix-broken install
```

**Purpose:** Attempts to fix broken package dependencies.

**Command 3:**
```bash
sudo apt install ca-certificates curl
```

**Purpose:** Reattempts installation of the required dependencies.

**Learning:** Learned basic Ubuntu package troubleshooting and how to recover from interrupted installations.

### 4.5 Verifying Dependencies

**Command 1:**
```bash
curl --version
```

**Purpose:** Checks whether curl is installed and displays its version.

**Command 2:**
```bash
dpkg -s ca-certificates
```

**Purpose:** Checks the installation status of the ca-certificates package.

**Learning:** Learned how to verify that required packages are installed before proceeding.

### 4.6 Creating the APT Keyrings Directory

**Command:**
```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

**Purpose:** Creates a directory to store repository signing keys.

**Explanation:**
- `install` can create directories and set permissions.
- `-m 0755` sets directory permissions.(its an permission where only root user has an entire permission)
- `-d` tells the command to create a directory.
- `/etc/apt/keyrings` is the directory used to store repository keys.
- `Keyrings` is simply a secure folder or database used to store cryptographic GPG public keys.



**Learning:** Understood how Linux stores trusted repository signing keys.

### 4.7 Downloading the Docker GPG Key

**Command:**
```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

**Purpose:** Downloads Docker's official repository signing key.

**Explanation:**
- `curl` downloads data from the internet.
- `-f` fails on HTTP errors.
- `-s` runs silently.
- `-S` displays errors even in silent mode.
- `-L` follows redirects.
- `-o` saves the downloaded file to the specified location.
- `docker.asc` stores the downloaded signing key.

**Learning:** Learned how repository signing keys help verify the authenticity of packages.(its an GNU Privacy Guard)
How do you know whether that package is genuinely from the expected publisher?
A digital signature helps verify its authenticity.
Docker provides a public GPG key. We downloaded that key so APT could verify packages signed by Docker's corresponding private key.
Remember:
Public key: Used to verify signatures.
Private key: Used by the publisher to sign packages.
A signing key is a cryptographic digital key pair (consisting of a private key kept secretly by the software publisher, and a public key distributed to users) used to cryptographically sign software packages so that systems like Ubuntu can verify their origin and integrity before installation.

### 4.8 Setting Key Permissions

**Command:**
```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**Purpose:** Gives all users read permission for the Docker signing key.

**Explanation:**
- `chmod` changes file permissions.
- `a` means all users.
- `+r` adds read permission.

**Learning:** Understood basic Linux file permissions and why APT needs to read the repository key.

### 4.9 Adding the Official Docker Repository

**Command:**
```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

**Purpose:** Adds Docker's official Ubuntu software repository to the system.

**Explanation:**
- `tee` writes the supplied text into a file.
- `/etc/apt/sources.list.d/docker.sources` is the repository configuration file.
- `<<EOF` starts a multi-line input block.
- `Types: deb` specifies Debian package repository format.
- `URIs` specifies the Docker repository address.
- `Suites` identifies the Ubuntu release codename.
- `Architectures` identifies the system's package architecture.
- `Components: stable` selects the stable package channel.
- `Signed-By` identifies the key used to verify repository packages.
- `EOF` ends the input block.

**Learning:** Learned how to add an official third-party software repository to Ubuntu.

### 4.10 Refreshing Package Information Again

**Command:**
```bash
sudo apt update
```

**Purpose:** Refreshes package information after adding Docker's repository.

**Learning:** Understood that Ubuntu must retrieve package information from a newly added repository before installing its software.

### 4.11 Installing Docker Packages

**Command:**
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Purpose:** Installs Docker Engine and its supporting components.

**Explanation:**
- `docker-ce` – Docker Community Edition Engine.
- `docker-ce-cli` – Docker command-line interface.
- `containerd.io` – Container runtime used by Docker.
- `docker-buildx-plugin` – Provides advanced image-building functionality.
- `docker-compose-plugin` – Allows management of multi-container applications.

**Learning:** Learned the main components required to install and operate Docker.

### 4.12 Verifying Docker Version

**Command:**
```bash
docker --version
```

**Purpose:** Checks whether Docker is installed and displays its version.

**Observed output:**
```text
Docker version 29.9.2, build a82e528
```

**Learning:** Verified that Docker was successfully installed.

### 4.13 Checking Docker Service Status

**Command:**
```bash
sudo systemctl status docker
```

**Purpose:** Checks whether the Docker background service is running.

**Explanation:**
- `systemctl` manages system services.(systemctl is used for managing how that software runs in the background.)
- `status` displays the current service state.
- `docker` is the service being checked.

**Learning:** Understood that installing Docker and running its background service are two separate things.

### 4.14 Starting Docker Service

**Command:**
```bash
sudo systemctl start docker
```

**Purpose:** Starts the Docker background service.

**Learning:** Learned how to start a Linux service manually when it is not running.

### 4.15 Running the First Test Container

**Command:**
```bash
sudo docker run hello-world
```

**Purpose:** Tests whether Docker can successfully download an image, create a container, and run it.

**Explanation:**
- `docker` accesses the Docker command-line interface.
- `run` creates and starts a container.
- `hello-world` is the name of the test image.
- `sudo` provides the required administrator permissions.

**Observed result:**

The terminal displayed:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Learning:** Successfully verified Docker by running the official Hello World test container.



## 5. Execution and Screenshots

The following practical activities were completed:

1. Installed Docker Engine and its supporting packages.
2. Started the Docker service.
3. Verified the Docker version.
4. Downloaded and executed the Hello World image.
5. Confirmed that Docker could successfully run a container.



## 6. Challenges and Troubleshooting

During installation, a network interruption affected package installation and configuration.

The issue was handled using:

- `sudo dpkg --configure -a`
- `sudo apt --fix-broken install`

After resolving the package issue, the installation process continued successfully.

## 7. Learning Outcomes

After completing this phase, I learned:

- How to install Docker Engine on Ubuntu.
- How to use APT to install and manage software packages.
- How to add an official software repository and verify its signing key.
- How to check Docker installation and service status.
- How to start and manage a Linux background service.
- The basic purpose of Docker Engine, Docker CLI and containerd.
- How to download an image and run a container using Docker.
- How to troubleshoot interrupted package installations.

**Phase 2 Result:** Docker was successfully installed and verified by executing the Hello World container.
