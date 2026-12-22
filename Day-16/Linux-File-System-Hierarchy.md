# Day 16 – Linux File System Hierarchy

## 1. Introduction

Linux uses a hierarchical file system structure to organize files and directories. All files and directories start from a common location called the root directory (`/`).

Each directory has a specific purpose, such as storing system files, user data, configuration files and temporary files.

Understanding the Linux file system hierarchy helps users navigate and manage the operating system efficiently.

## 2. Basic Concepts

- **Root Directory (`/`):** The main directory from which all other directories start.
- **Home Directory (`/home`):** Stores personal files and directories of regular users.
- **Root User Directory (`/root`):** Home directory of the root user.
- **System Configuration (`/etc`):** Stores system-wide configuration files.
- **Binary Directories (`/bin` and `/sbin`):** Contain essential command-line programs and system utilities.
- **Variable Data (`/var`):** Stores frequently changing data such as logs and cache files.
- **Temporary Directory (`/tmp`):** Stores temporary files.
- **Device Directory (`/dev`):** Contains files representing devices.
- **Mount Directory (`/mnt`):** Used for temporarily mounting file systems.

## 3. Important Linux Directories

| Directory | Description |
|---|---|
| `/` | Root of the entire file system. |
| `/home` | Contains regular users' home directories. |
| `/root` | Home directory of the root user. |
| `/etc` | Contains system configuration files. |
| `/bin` | Contains essential user commands. |
| `/sbin` | Contains system administration utilities. |
| `/var` | Stores variable data such as logs. |
| `/tmp` | Stores temporary files. |
| `/dev` | Contains device files. |
| `/mnt` | Used for mounting file systems. |
| `/usr` | Contains user applications and shared resources. |
| `/opt` | Stores optional software packages. |

## 4. Commands Practised

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls /` | Lists directories in the root directory. |
| `cd /home` | Navigates to the home directory location. |
| `ls -la` | Displays all files, including hidden files. |
| `tree /` | Displays the directory structure in a tree format. |
| `find /home -type d` | Finds directories inside `/home`. |

## 5. What I Learned

- Understood the hierarchical structure of Linux.
- Learned about the root directory.
- Explored important Linux system directories.
- Understood where configuration files and user data are stored.
- Learned commands used to navigate the file system.
- Explored the purpose of different system directories.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
