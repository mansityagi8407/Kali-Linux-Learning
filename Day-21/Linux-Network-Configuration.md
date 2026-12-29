# Day 21 – Linux Network Configuration

## Introduction
Linux Network Configuration involves managing network interfaces, IP addresses, DNS settings, and network connectivity. It helps users understand how a Linux system connects and communicates with other devices.

## Basic Concepts

1. **Network Interface:** A component that connects a computer to a network.
2. **IP Address:** A unique address used to identify a device on a network.
3. **DNS:** Domain Name System converts domain names into IP addresses.
4. **Gateway:** A device that connects different networks.
5. **Network Configuration:** Settings used to establish and manage network connections.
6. **Loopback Address:** A special address used by a system to communicate with itself.

## Commands Practised

| Command | Description |
|---|---|
| `ip a` | Displays network interfaces and IP addresses. |
| `ip route` | Displays routing information. |
| `ip link` | Displays network interface status. |
| `hostname -I` | Displays assigned IP addresses. |
| `cat /etc/resolv.conf` | Displays DNS configuration. |
| `getent hosts google.com` | Checks hostname resolution. |
| `ping -c 4 google.com` | Tests network connectivity. |

## What I Learned

- Understanding network interfaces.
- Checking IP addresses and network status.
- Viewing routing information.
- Understanding DNS configuration.
- Testing hostname resolution and network connectivity.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
