# AI-Powered IOC Analysis & Incident Investigation

**Project Date:** December 2026  
**Project Type:** SOC Analyst Hands-On Lab  
**Environment:** Kali Linux

## Project Overview

This project demonstrates an AI-assisted Security Operations
Center (SOC) investigation using simulated Linux authentication
and system logs.

The investigation focused on identifying suspicious activity,
extracting Indicators of Compromise (IOCs), mapping behaviors
to MITRE ATT&CK, and validating AI-generated findings against
original log evidence.

## Objectives

- Analyze Linux authentication and system logs.
- Identify suspicious SSH authentication activity.
- Investigate privileged commands and scheduled tasks.
- Extract and validate candidate IOCs.
- Map relevant behaviors to MITRE ATT&CK.
- Detect inaccurate AI-generated security findings.
- Preserve evidence using SHA-256 hashing.

## Tools and Technologies

- Kali Linux
- Linux Command Line
- ChatGPT
- MITRE ATT&CK
- grep and sed
- SSH and Cron
- SHA-256
- TAR/Gzip

## Investigation Results

| Metric | Result |
|---|---|
| Log entries analyzed | 18 |
| Failed SSH authentication records | 6 |
| Successful SSH password logins | 1 |
| Candidate IOCs documented | 5 |
| MITRE ATT&CK mappings evaluated | 5 |
| Investigation files hash-verified | 4 |

## Key Findings

### 1. Suspicious SSH Authentication

Identified repeated failed SSH authentication attempts
followed by a successful login from the same source IP.

### 2. Privileged Activity

Identified a sudo invocation targeting a root Bash shell
shortly after successful SSH authentication.

### 3. Suspicious Scheduled Execution

Investigated log entries referencing:

/tmp/.update.sh

The script appeared in cron and system execution records.

### 4. AI Output Validation

Identified an inaccurate hypothetical AI claim reporting
18 failed SSH authentication attempts.

Manual analysis established 6 recorded failures across
the two sample log files.

This demonstrated the importance of validating AI-generated
security findings against original evidence.

## MITRE ATT&CK Mapping

| Technique | Description | Assessment |
|---|---|---|
| T1110 | Brute Force | Possible |
| T1078 | Valid Accounts | Possible |
| T1059 | Command and Scripting Interpreter | Relevant behavior |
| T1053.003 | Cron | Scheduled execution observed |
| T1068 | Exploitation for Privilege Escalation | Not supported |

## Evidence Integrity

SHA-256 hashes were generated and verified for four
investigation files.

A compressed evidence archive was also created and
successfully validated.

To verify the published project files, run:

    sha256sum -c evidence/SHA256SUMS.txt

Run this command from the repository's root directory.

## Repository Contents

- logs/: Simulated authentication and system logs.
- reports/: Anomaly analysis and IOC investigation reports.
- evidence/: SHA-256 checksum manifest.
- README.md: Project documentation.

## Investigation Limitations

This project uses simulated security logs.

The findings demonstrate suspicious behaviors but do not
establish confirmed account compromise, malware infection,
or malicious persistence.

All IP addresses are documentation examples.

## Skills Demonstrated

- SOC Investigation
- Linux Log Analysis
- Incident Response
- IOC Extraction
- Security Event Correlation
- MITRE ATT&CK Mapping
- AI-Assisted Threat Analysis
- Digital Evidence Integrity

## Author

Waleed Saad Alkalla

Cybersecurity Enthusiast | Aspiring SOC Analyst
