# Day 22 – Linux Firewall Management

## Introduction
A firewall is a security system that monitors and controls incoming and outgoing network traffic based on predefined security rules. Linux provides firewall management tools to inspect and manage network traffic.

## Basic Concepts

1. **Firewall:** A security mechanism that controls network traffic.
2. **Incoming Traffic:** Network data received by a system.
3. **Outgoing Traffic:** Network data sent from a system.
4. **Firewall Rules:** Instructions that determine which network traffic is allowed or blocked.
5. **UFW:** Uncomplicated Firewall, a tool used to manage firewall rules.
6. **Port:** A communication endpoint used by network services.
7. **Packet Filtering:** Examining network packets to decide whether to allow or block them.

## Commands Practised

| Command | Description |
|---|---|
| `sudo ufw status` | Displays firewall status. |
| `sudo ufw status verbose` | Displays detailed firewall information. |
| `sudo ufw version` | Displays the UFW version. |
| `sudo iptables -L` | Displays existing firewall rules. |
| `sudo iptables -S` | Displays firewall rules in command format. |
| `sudo nft list ruleset` | Displays the nftables firewall ruleset. |

## What I Learned

- Understanding the purpose of a firewall.
- Learning about incoming and outgoing traffic.
- Understanding firewall rules and packet filtering.
- Checking firewall status using UFW.
- Exploring Linux firewall management tools.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
