# Day 23 – Linux SSH (Secure Shell)

## Introduction
SSH (Secure Shell) is a network protocol used to establish a secure connection between two computers over an unsecured network. It allows users to access and manage remote systems securely.

## Basic Concepts

1. **SSH:** A protocol used for secure remote communication.
2. **SSH Client:** A program used to connect to a remote system.
3. **SSH Server:** A service that accepts secure remote connections.
4. **Remote Access:** Accessing and managing another computer over a network.
5. **SSH Key:** A cryptographic key used for secure authentication.
6. **Port 22:** The default port used by SSH.
7. **Authentication:** The process of verifying a user's identity.

## Commands Practised

| Command | Description |
|---|---|
| `ssh -V` | Displays the SSH version. |
| `which ssh` | Displays the location of the SSH command. |
| `systemctl status ssh` | Checks the SSH service status. |
| `ssh user@hostname` | Connects to a remote system using SSH. |
| `ssh-keygen` | Generates SSH key pairs. |
| `ls -la ~/.ssh` | Displays SSH directory contents. |
| `ssh-keygen -l -f ~/.ssh/id_ed25519.pub` | Displays the SSH public key fingerprint. |

## What I Learned

- Understanding the SSH protocol.
- Learning about SSH clients and servers.
- Understanding secure remote access.
- Learning about SSH authentication.
- Understanding SSH key pairs and fingerprints.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
