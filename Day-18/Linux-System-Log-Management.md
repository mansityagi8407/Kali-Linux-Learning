# Day 18 – Linux System Log Management

## Introduction
Linux system logs contain information about system activities, errors, warnings, and important events. These logs help administrators monitor system performance and troubleshoot problems.

## Basic Concepts

1. **System Logs:** Records of system activities.
2. **Error Logs:** Information about system errors.
3. **Authentication Logs:** Records related to login and authentication.
4. **Log Files:** Files where system events are stored.
5. **Journal:** A logging system managed by systemd.

## Commands Practised

| Command | Description |
|---|---|
| `ls /var/log` | Lists available log files and directories. |
| `cat filename` | Displays file content. |
| `less filename` | Reads file content page by page. |
| `tail filename` | Displays the last 10 lines. |
| `tail -f filename` | Monitors new log entries. |
| `grep "error" filename` | Searches for the word "error". |
| `journalctl` | Displays system journal logs. |
| `journalctl -n 20` | Displays the latest 20 journal entries. |
| `journalctl --since today` | Displays journal entries since today. |

## What I Learned

- Understanding Linux system logs.
- Reading and searching log files.
- Identifying system errors and warnings.
- Using `journalctl` to view system events.
- Understanding the role of logs in troubleshooting.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
