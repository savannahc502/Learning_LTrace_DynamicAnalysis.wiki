# Raw vs. Behavioral LTrace Reports 
When the `ltrace-full` command is run, two out files are created: 
1. Raw Report
   - Contains the unprocessed trace data directly captured from the program’s execution.
   - Difficult to read. 
2. Behavioral Report
   - A processed and summarized version of the raw trace.
   - Highlights higher-level behaviors. 
   - Easier to read. 

Based on the test documented [here](https://github.com/savannahc502/Learning_LTrace_DynamicAnalysis/wiki/Setup-for-Dynamic-Analysis-with-a-Custom-Container) the two output files provided are: 
- [ltrace_raw_20251201_210549.txt](https://github.com/user-attachments/files/23865314/ltrace_raw_20251201_210549.txt)
- [ltrace_behavior_20251201_210549.txt](https://github.com/user-attachments/files/23865323/ltrace_behavior_20251201_210549.txt)

# Analyzing the Behavior Report using the Learning Guide
As a part of the assignment requirements, students were asked to read through [Learning Guide: Interpreting ltrace Malware Analysis Results](https://docs.google.com/document/d/1P3bxxeOQ_uXQkSjxM0-Cx_doPP5CgShHx9HJt_YWZoc/edit?tab=t.0#heading=h.stgmf7l3gt2) (this document can only be read when logged in with a Champlain College account). This analysis uses the content from the learning guide to provide some initial insights into the LTrace Behavioral report of the sample malware. 

## Executive Summary

<img width="726" height="207" alt="image" src="https://github.com/user-attachments/assets/febae54d-5e94-421d-9166-ac7fb0f7dc40" />

The report shows 1078 behavioral indicators, 1225 function calls, and 18 tactics employed, with 43 suspicious activities detected.

This numbers represent the distinct suspicious behaviors that were observed by LTrace when the malware was run in the container. It is a quick snapshot, and would be useful in the introductory section of a manually-written report. 

## Tactics Overview

<img width="684" height="356" alt="image" src="https://github.com/user-attachments/assets/a63d841e-e3e6-448f-8ff7-f8b9a47d3905" />

The malware employed tactics consistent with the MITRE ATT&CK framework:
* Discovery (20 indicators): Hostname, account, process, and network reconnaissance.
* Persistence (7 indicators): Cron jobs, `.bashrc` modification, and systemd service creation.
* Privilege Escalation (2 indicators): Attempts to read `/etc/shadow`.
* Defense Evasion (28 indicators): Heavy use of `/tmp` and `/var/tmp` directories.
* Execution (11 indicators): Bash shell execution, forked processes, and `chmod` for script execution.
* Credential Access (7 indicators): Reading `/etc/passwd` and `/etc/shadow`.
* Impact (1 indicator): Suspicious directory creation.
* GTFOBins SUID Exploitation (2 indicators): Permission manipulation on files.

This overview matches the Learning Guide’s emphasis on categorizing behaviors into tactics for clarity. The MITRE ATT&CK framework can be found [here](https://attack.mitre.org/), and categorizes "adversary tactics and techniques based on real-world observations." 

## Attack Chain Analysis
This section explains the sequence of tactics and techniques the malware used, showing how it moved from reconnaissance to persistence, execution, and credential access.

<img width="704" height="521" alt="image" src="https://github.com/user-attachments/assets/9c7eda92-f0a1-4534-80e6-ae5d8e92a069" />

> Does not picture entire section

* Discovery: Hostname discovery (`gethostname`), account discovery (`/etc/passwd`), process discovery (`ps aux`), and password file access (`/etc/shadow`).
* Persistence: `.bashrc` modification, cron job creation, and systemd service creation.
* Privilege Escalation: Attempts to read `/etc/shadow`, requiring root privileges.
* Defense Evasion: 28 operations in `/tmp` and `/var/tmp`, including file deletion.
* Execution: Bash shell execution, forked processes, and `chmod` to make scripts executable.
* Credential Access: Reading `/etc/passwd` and `/etc/shadow` for account and password data.

## Suspicious Activities 
This section highlights specific red flags detected in the report, with counts and evidence of suspicious behavior.

<img width="574" height="672" alt="image" src="https://github.com/user-attachments/assets/7fa9c9c1-455f-4eb9-9cb6-a2582f5e0da9" />

* Temp directory access (25 occurrences): Classic evasion technique.
* System config access (7 occurrences): Reading `/etc/passwd` and `/etc/shadow`.
* Shell script creation (3 occurrences): `/tmp/test_script.sh` made executable.
* Service file creation (2 occurrences): `/tmp/test.service` for persistence.
* Cron job persistence (2 occurrences): Scheduled execution at reboot.
* Var temp directory access (3 occurrences): Use of `/var/tmp/cache.dat`.
* Password reference (1 occurrence): String operation flagged as password-related.

## Detailed Behavioral Analysis 
This section provides a deeper look at function calls and operations, interpreting them in context to show how they support malicious tactics.

<img width="648" height="643" alt="image" src="https://github.com/user-attachments/assets/18e40a88-dd11-4f57-9044-b0493ac8e736" />

> Does not picture entire section

* File Operations: fopen(), fwrite(), chmod() sequences demonstrate creation of executable scripts and persistence files.
* Process Operations: fork() and system() calls show process spawning and command execution.
* Network Operations: socket() and bind() indicate potential backdoor setup.
* String Operations: Extensive use of strcmp(), strcpy(), and strlen() for reconnaissance and command preparation.
* Directory Operations: Creation and deletion of `/tmp/test_dir`.
* Time Operations: strftime() and sleep() calls suggest timing control.
* Crypto Operations: SHA hash references tied to `/etc/shadow` access.
* Memory Operations: malloc(), calloc(), and free() consistent with dynamic payload handling.

## File Operations
This section lists file system changes made by the malware, including created, modified, deleted, and renamed files.

<img width="443" height="528" alt="image" src="https://github.com/user-attachments/assets/3d776e71-f70a-4691-9f32-7e236d945519" />

> Does not picture entire section

<img width="743" height="435" alt="image" src="https://github.com/user-attachments/assets/1d4bb578-566f-429f-8584-d2c8f88397d7" />


* Created: `/tmp/test_dir`, `/tmp/test_script.sh`, `/tmp/.bashrc_test`, `/tmp/test.service`, `/tmp/crontab_test`.
* Modified/Written: `/etc/passwd`, `/etc/shadow`, `/var/tmp/cache.dat`.
* Made Executable: `/tmp/test_script.sh`.
* Deleted: `/tmp/temp_data.dat`, `/var/tmp/cache.dat`.
* Renamed: `/tmp/test_file.txt` → `/tmp/test_renamed.txt`.

## Indicators of Compromise (IoCs)  
This section identifies artifacts left behind by the malware that can be searched for on other systems to detect infection.

<img width="741" height="308" alt="image" src="https://github.com/user-attachments/assets/47394851-38da-4836-a764-1463859e252e" />

**File System IoCs**
* `/etc/passwd`
* `/etc/shadow`
* `/tmp/test_script.sh`
* `/tmp/.bashrc_test`
* `/tmp/test.service`
* `/tmp/crontab_test`
* `/var/tmp/cache.dat`

**Process IoCs**
* Suspicious execution of scripts from `/tmp`.
* Forked processes with shell execution.

**Command IoCs**
* `ps aux | head -5` (process discovery).
* `/bin/bash` execution.

