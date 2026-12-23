# Day 17 – Linux User Permissions & Ownership

## 1. Introduction

Linux is a multi-user operating system where different users can access files and directories.

File ownership and permissions help control who can access, modify or manage files. They play an important role in maintaining system security.

## 2. Basic Concepts

- **File Owner:** The user who owns a particular file or directory.
- **Group Ownership:** The group associated with a file or directory.
- **Permissions:** Rules that define access to files and directories.
- **UID (User ID):** A unique identification number assigned to a user.
- **GID (Group ID):** A unique identification number assigned to a group.
- **Root User:** The administrator account with elevated system privileges.
- **Ownership:** Defines which user and group own a file or directory.

## 3. Commands Practised

| Command | Description |
|---|---|
| `ls -l` | Displays file ownership and permissions. |
| `stat filename` | Shows detailed file information. |
| `chown` | Changes file ownership. |
| `chgrp` | Changes group ownership. |
| `id` | Displays user and group IDs. |
| `groups` | Displays groups associated with the current user. |
| `whoami` | Displays the current username. |

## 4. What I Learned

- Understood Linux file ownership.
- Learned the difference between user and group ownership.
- Explored UID and GID concepts.
- Learned commands used to check ownership.
- Understood how ownership management supports Linux security.
- Explored the relationship between file permissions and ownership.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
