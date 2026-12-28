# Project Penguin Bridge

## Phase 1: Debian Linux Administration and Secure Remote Networking

### Project Overview

Project Penguin Bridge is a hands-on home laboratory project focused on Linux system administration, networking fundamentals, and secure remote access between Linux and Windows systems.
The project was developed as part of my practical learning journey towards the Cisco Certified Network Associate (CCNA) certification and a career in network engineering.
Using a Dell Latitude 3190 running Debian 13 with the XFCE desktop environment and a Minisforum UM890 Pro running Windows 11 Pro, I configured secure bidirectional remote access using OpenSSH, Ed25519 SSH keys, and Tailscale.
The project also provided practical experience with Linux terminal commands, firewall configuration, SSH authentication, system services, and troubleshooting.


### Project Objectives

- Install and configure Debian Linux.

- Develop practical Linux command-line skills.

- Understand basic Linux networking and system administration.

- Configure secure SSH access between Linux and Windows.

- Implement SSH key-based authentication.

- Configure SSH agents for managing encrypted private keys.

- Establish secure remote connectivity using Tailscale.

- Troubleshoot authentication and connectivity issues.

- Document configurations, verification methods, and lessons learned.


### Project Status


**Phase 1: Completed**

Secure bidirectional SSH connectivity has been successfully established between both systems, including remote access over Tailscale.

**Phase 2: Planned**

Further Linux networking experiments covering IP addressing, routing tables, DNS, packet analysis, firewall management, and virtual networking.

## Lab Environment

Project Penguin Bridge was developed using two physical computers running different operating systems.
The objective was to establish secure remote communication between Linux and Windows while gaining practical experience with system administration, networking, and SSH authentication.

### Hardware and Operating Systems


| Device | Operating System | Role |

|--------|------------------|------|

| Dell Latitude 3190 | Debian 13 (XFCE) | Linux administration and networking laboratory |

| Minisforum UM890 Pro | Windows 11 Pro | Windows workstation and remote SSH endpoint |


### Dell Latitude 3190

The Dell Latitude 3190 serves as the primary Linux learning environment.

Key responsibilities include:
- Practising Linux terminal commands.

- Managing Linux system services.

- Configuring and troubleshooting network connectivity.

- Managing firewall rules.

- Running OpenSSH client and server services.

- Establishing secure remote connections to Windows.

- Developing practical Linux administration skills.


### Minisforum UM890 Pro

The Minisforum UM890 Pro serves as the Windows-based system in the laboratory.

Hardware specifications:
- Processor: AMD Ryzen 9 8945HS

- Memory: 32 GB RAM

- Storage: 1 TB SSD

- Operating System: Windows 11 Pro

Key responsibilities include:
- Providing a Windows environment for cross-platform networking.

- Running OpenSSH client and server services.

- Supporting bidirectional SSH communication.

- Providing a remote system for Linux networking experiments.

- Hosting additional networking laboratories and virtual machines.


### Network Connectivity

Both systems use Tailscale to establish secure connectivity across networks.
OpenSSH enables encrypted remote terminal sessions between the computers.
SSH key-based authentication is configured in both directions:

- Debian to Windows: `ssh um890`

- Windows to Debian: `ssh dell`

This configuration enables remote administration without requiring both devices to be connected to the same local network.
## Debian Installation and Initial Configuration


### Operating System Installation


Debian 13 was installed on the Dell Latitude 3190 to provide a dedicated environment for learning Linux administration and networking.


The XFCE desktop environment was selected to provide a lightweight graphical interface suitable for the laptop's hardware.


The completed installation provides:


- Debian 13 with the XFCE desktop environment.

- A dedicated Linux user account (`kel`).

- Terminal access for system administration.

- Network connectivity for software installation and remote access.

- A platform for practical networking experiments.


### Initial System Administration


Following installation, I began learning Linux command-line administration.


Commands practised include:


| Command | Purpose |

|---------|---------|

| `pwd` | Display the current working directory |

| `ls` | List files and directories |

| `cd` | Navigate between directories |

| `mkdir` | Create directories |

| `cp` | Copy files |

| `cat` | Display file contents |

| `nano` | Edit configuration and documentation files |

| `sudo` | Execute commands with elevated

| `apt update` | Refresh Package information |

| `apt install` | Install software packages |

| `systemctl` | Inspect and manage system services |

These exercises helped developed familiarity with the Linux filesystem, package management, user permissions, and system administration.

### Package Management

Debian's APT package manager was used to update package information and install additional software.

Example commands:

```bash

sudo apt update

sudo apt install git

```

## Secure Remote Access: OpenSSH and Tailscale


### Overview


The main objective of Project Penguin Bridge was to establish secure, bidirectional remote administration between Debian 13 and Windows 11 Pro.


This was achieved using OpenSSH for encrypted remote terminal sessions and Tailscale for connectivity between the two devices, including when connected to different networks.


### OpenSSH Configuration


OpenSSH client and server components were configured on both operating systems.


| Component | Debian 13 | Windows 11 Pro |

|-----------|-----------|----------------|

| SSH Client | Configured | Configured |

| SSH Server | Configured | Configured |

| SSH Key Authentication | Enabled | Enabled |

| SSH Agent | Configured | Configured |

| Remote Access | Tailscale | Tailscale |


Both systems can initiate and receive SSH connections.


### SSH Key Authentication


Ed25519 SSH key pairs were generated to support key-based authentication.


Private keys are protected with passphrases and remain on their respective client machines.


The corresponding public keys were configured on the destination systems to authorise SSH access.


This allows SSH authentication without transmitting account passwords during normal key-based login.


### SSH Agent Configuration


SSH agents were configured to manage the passphrase-protected private keys.


On Debian, the SSH agent was used to load the key for a limited period of 24 hours.


On Windows, the OpenSSH Authentication Agent service was configured and the relevant private key was loaded.


This reduces repeated passphrase prompts while retaining protection for the private key files.


### Tailscale Connectivity


Tailscale was installed and configured on both computers.


It provides private connectivity between the devices, including when they are connected to different networks.


SSH connections can use the devices' Tailscale addresses without requiring direct exposure of the SSH service to the public internet.


Tailscale provides network connectivity, while OpenSSH provides the encrypted remote administration session and SSH authentication.


### SSH Connection Aliases


SSH client configuration files were used to simplify remote connections.


| Source | Destination | Command |

|--------|-------------|---------|

| Debian | Windows UM890 Pro | `ssh um890` |

| Windows UM890 Pro | Debian Dell Latitude | `ssh dell` |


These aliases eliminate the need to repeatedly enter the destination address and username.


### Security Considerations


The project incorporated several security measures:


- Ed25519 SSH key authentication.

- Passphrase-protected private keys.

- SSH agent management.

- Firewall configuration.

- Private connectivity through Tailscale.

- Separate public and private SSH key handling.

- No private keys, passwords, or passphrases stored in the GitHub repository.


### Final Connectivity Result


Bidirectional SSH connectivity was successfully established.


The Debian laptop can remotely access the Windows UM890 Pro using:


`ssh um890`


The Windows UM890 Pro can remotely access the Debian laptop using:


`ssh dell`


Both connections were tested successfully over Tailscale, including remote access outside the home network.


## Troubleshooting and Problem Resolution


During Project Penguin Bridge, several configuration and authentication challenges provided opportunities to develop practical troubleshooting skills.


### 1. SSH Username Configuration


**Problem:**


An SSH connection from Windows to Debian initially failed because the SSH client configuration specified an incorrect username.


The Windows SSH alias used `Kel` instead of the Debian account username `kel`.


**Investigation:**


The SSH client configuration was reviewed to identify differences between the configured username and the actual Linux account.


**Resolution:**


The SSH configuration was corrected to use the lowercase Debian username.


**Lesson Learned:**


Linux usernames are case-sensitive. SSH client configurations must specify the correct remote account.


### 2. SSH Key Authentication


**Challenge:**


Establishing bidirectional SSH key authentication required configuring separate client and server components on Windows and Debian.


**Approach:**


- Generated Ed25519 SSH key pairs.

- Configured public-key authorisation on the destination systems.

- Protected private keys using passphrases.

- Configured SSH agents.

- Tested authentication in both directions.


**Result:**


Both computers successfully established SSH sessions using key-based authentication.


**Lesson Learned:**


SSH authentication depends on correctly configuring the client, server, authorised public keys, and private-key management.


### 3. Cross-Platform SSH Configuration


**Challenge:**


Windows and Debian use different system administration tools and service management methods.


**Approach:**


- Configured OpenSSH on both operating systems.

- Verified the required SSH services.

- Reviewed firewall configuration.

- Tested remote connectivity.

- Created SSH aliases to simplify connections.


**Result:**


Bidirectional SSH administration was successfully established.


**Lesson Learned:**


Understanding operating-system differences is important when troubleshooting cross-platform network services.


### 4. Remote Connectivity with Tailscale


**Challenge:**


The laboratory required SSH access when the computers were connected to different networks.


**Approach:**


Tailscale was configured on both devices to provide private network connectivity.


SSH was then used over the Tailscale connection.


**Result:**


Remote SSH access was successfully tested outside the home network.


**Lesson Learned:**


Network reachability and SSH authentication are separate requirements. Both must work for a remote session to succeed.


---


## Final Verification


The completed configuration supports secure bidirectional remote administration.


| Test | Result |

|------|--------|

| Debian to Windows SSH | Successful |

| Windows to Debian SSH | Successful |

| Ed25519 key authentication | Successful |

| SSH agent configuration | Successful |

| Tailscale remote connectivity | Successful |

| SSH aliases | Successful |


### Verification Commands


From Debian:

```bash

ssh um890

```
From Windows:

```bash

ssh dell

```
Both commands successfully establish remote SSH sessions using the configured connection aliases.

Lessons Learned
Project Penguin Bridge provided practical experience with:
• Debian Linux installation and administration.
• Linux command-line operations.
• Package and service management.
• Network connectivity troubleshooting.
• Firewall configuration.
• OpenSSH client and server administration.
• Ed25519 SSH key authentication.
• SSH agent configuration.
• Cross-platform remote administration.
• Tailscale networking.
• Git version control and technical documentation.
The project reinforced the importance of systematic troubleshooting, accurate configuration, and verifying each component independently.
Future Development
Phase 2 will expand the Linux networking laboratory through practical exercises covering:
1. Network interfaces and IPv4 addressing.
2. Subnet masks and default gateways.
3. Linux routing tables.
4. DNS resolution and troubleshooting.
5. Packet capture and protocol analysis.
6. Firewall inspection and configuration.
7. Linux network services.
8. Virtual networking and network namespaces.
These exercises will complement ongoing CCNA studies and provide further practical experience relevant to network operations and engineering roles.


