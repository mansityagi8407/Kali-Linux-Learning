# Day 06 - Linux User & Group Management

## Introduction
Linux is a multi-user operating system. It allows multiple users to access the system with different permissions. User and group management helps control access and maintain system security.

## Basic Concepts

- **User:** An account used to access and work on a Linux system.
- **Group:** A collection of users that helps manage permissions collectively.
- **Root User:** The administrator account with full system privileges.

## Commands Practised

| Command | Description |
|---|---|
| `id` | Displays the current user's ID, group ID and group information. |
| `groups` | Shows the groups to which the current user belongs. |
| `who` | Displays information about users currently logged into the system. |
| `users` | Shows the usernames of currently logged-in users. |

## Practical Examples

### 1. Check User Information
```bash
id
```
Displays the current user's UID (User ID), GID (Group ID) and group memberships.

### 2. Check Group Membership
```bash
groups
```
Displays the groups associated with the current user.

### 3. Check Logged-in Users
```bash
who
```
Shows information about active login sessions, such as username and login terminal.

### 4. Display Logged-in Usernames
```bash
users
```
Displays the usernames of users currently logged into the system.

## What I Learned

- Understanding Linux users and groups.
- Checking user IDs and group memberships.
- Identifying active login sessions.
- Learning how Linux manages multiple users.

**Practice Environment:** Kali Linux | Oracle VirtualBox
