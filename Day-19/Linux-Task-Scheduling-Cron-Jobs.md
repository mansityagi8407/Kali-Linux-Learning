# Day 19 – Linux Task Scheduling (Cron Jobs)

## Introduction
Linux provides a task scheduling system called Cron. It allows users to execute commands and scripts automatically at specified times or intervals.

## Basic Concepts

1. **Cron:** A time-based job scheduler in Linux.
2. **Cron Job:** A task scheduled to run automatically.
3. **Crontab:** A file used to manage scheduled tasks.
4. **Cron Daemon:** A background service responsible for executing scheduled jobs.
5. **Schedule Expression:** Defines when a cron job should run.

## Commands Practised

| Command | Description |
|---|---|
| `crontab -l` | Displays scheduled cron jobs. |
| `crontab -e` | Opens the crontab editor to create or edit jobs. |
| `date` | Displays the current date and time. |
| `systemctl status cron` | Checks the status of the cron service. |

### Cron Schedule Format

A cron schedule contains five fields:

`* * * * *`

- Minute
- Hour
- Day of Month
- Month
- Day of Week

## What I Learned

- Understanding Linux task scheduling.
- Learning the purpose of cron jobs.
- Viewing scheduled tasks using crontab.
- Editing scheduled tasks.
- Understanding the five-field cron schedule format.


**Environment:** Kali Linux | Oracle VirtualBox | Linux Terminal
