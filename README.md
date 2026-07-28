# Linux Log File Analysis Using Bash

*A hands-on Linux lab completed as part of the Google Cybersecurity Professional Certificate.*

---

## Project Overview

This project demonstrates one of the most fundamental cybersecurity tasks: navigating the Linux file system to locate and inspect log files using Bash.

Log analysis is a critical skill for Security Operations Center (SOC) analysts, system administrators, and incident responders because system logs provide valuable evidence of user activity, system health, authentication events, and potential security incidents.

In this lab, I practiced navigating directories, locating a server log file, and displaying the first entries of the log using the `head` command.

---

## Learning Objectives

After completing this lab, I was able to:

- Navigate to a specific directory using an absolute path
- List files within a directory
- Locate a server log file
- Display the first lines of a log file
- Interpret different log severity levels
- Understand why log analysis is essential in cybersecurity

---

## Lab Environment

- Operating System: Linux
- Shell: Bash
- User: analyst
- Working Directory:

```bash
/home/analyst/logs
```

---

## Commands Used

### Step 1 — Navigate to the Logs Directory

```bash
cd /home/analyst/logs
```

This command changes the current working directory to the folder containing the server log.

---

### Step 2 — List the Directory Contents

```bash
ls
```

Output

```
server_logs.txt
```

The `ls` command confirms that the log file exists.

---

### Step 3 — Display the Beginning of the Log File

```bash
head server_logs.txt
```

Sample Output

```
2022-09-28 13:55:55 info     User logged on successfully
2022-09-28 13:56:22 error    The password is incorrect
2022-09-28 13:56:48 warning  The file storage is 75% full
2022-09-28 15:55:55 info     User logged on successfully
2022-09-28 15:56:22 error    The username is incorrect
2022-09-28 15:56:48 warning  The file storage is 90% full
2022-09-28 16:55:55 info     User navigated to settings page
2022-09-28 16:56:22 error    The password is incorrect
2022-09-28 16:56:48 warning  The current user's password expires in 15 days
2022-09-29 13:55:55 info     User logged on successfully
```

---

## Understanding the Log Entries

The log contains different message severity levels.

### INFO

Informational events that record normal user or system activity.

Examples:

- User logged on successfully
- User navigated to settings page

---

### WARNING

Potential issues that require attention but are not critical.

Examples:

- File storage reaching capacity
- Password expiration reminders

---

### ERROR

Events indicating failed operations or problems requiring investigation.

Examples:

- Incorrect password
- Invalid username

Monitoring error logs is a key responsibility of cybersecurity analysts because repeated authentication failures may indicate unauthorized access attempts.

---

## Skills Demonstrated

- Linux
- Bash Shell
- Command-Line Interface (CLI)
- Linux File Navigation
- Log File Inspection
- Basic Log Analysis
- Cybersecurity Fundamentals
- Security Monitoring

---

## Why This Matters in Cybersecurity

Security professionals spend a significant amount of time reviewing logs to identify:

- Failed login attempts
- Authentication issues
- Suspicious user activity
- Storage warnings
- System configuration changes
- Indicators of compromise (IOCs)

Mastering basic Linux commands is an essential first step toward performing effective security investigations.

---

## Screenshot

```markdown
[Linux Log Analysis Lab](https://imgur.com/Zcpt3VM)
```

---

## Key Takeaways

This lab strengthened my understanding of Linux file navigation and introduced me to one of the most important daily responsibilities of SOC analysts—reviewing and interpreting system log files.

As I continue progressing through the Google Cybersecurity Professional Certificate, I will build upon these foundational Linux skills with more advanced topics such as permissions management, process monitoring, incident response, and security investigations.

---

## Course

Google Cybersecurity Professional Certificate

Module: Linux Commands and Bash Navigation

---

## Author

**Constantine Edie**

Aspiring SOC Analyst | Cybersecurity Enthusiast | Linux Learner

GitHub:[ https://github.com/constantineedie26-star/Linux-Log-File-Analysis-Using-Bash/new/main?readme=1](https://github.com/constantineedie26-star/Linux-Log-File-Analysis-Using-Bash/tree/main)
