# Day 24 – SSH Key-Based Authentication

## Introduction
SSH Key-Based Authentication is a secure method of accessing remote systems using a pair of cryptographic keys instead of relying only on passwords. It provides secure authentication between an SSH client and server.

## Basic Concepts

1. **Public Key:** A key that can be shared with an authorized remote server.
2. **Private Key:** A secret key that must be kept secure by the user.
3. **Key Pair:** A combination of public and private keys.
4. **Authorized Keys:** A file on the SSH server that stores trusted public keys.
5. **SSH Agent:** A program that manages private keys for SSH authentication.
6. **Passphrase:** An additional protection used to secure a private key.
7. **Key Authentication:** A process that verifies identity using cryptographic keys.

## Commands Practised

| Command | Description |
|---|---|
| `ssh-add` | Adds a private key to the SSH agent. |
| `ssh-add -l` | Lists fingerprints of keys managed by the SSH agent. |
| `ssh-add -L` | Displays public keys managed by the SSH agent. |
| `ssh-copy-id user@hostname` | Copies a public key to an authorized remote account. |
| `ssh -i ~/.ssh/id_ed25519 user@hostname` | Connects using a specified private key. |
| `ls -la ~/.ssh` | Displays SSH directory contents. |

## What I Learned

- Understanding SSH key-based authentication.
- Learning the difference between public and private keys.
- Understanding the role of authorized_keys.
- Learning about SSH agents.
- Understanding passphrase protection.
- Exploring secure remote authentication.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
