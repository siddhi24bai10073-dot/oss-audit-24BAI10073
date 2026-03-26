# Open Source Audit Project

## Student Details

Name: Siddhi Dixit
Roll Number: 24BAI10073
Course: Open Source Software

---

## Selected Software

Software: Python (python3)

Python is an open-source programming language designed to be simple and easy to understand. It is widely used for scripting, automation, web development, and data-related applications. Python is maintained by a large global community and distributed under the Python Software Foundation (PSF) License.

---

## About the Project

This project focuses on analyzing Python as an open-source software and understanding how it works in a Linux environment. The aim is to study both theoretical and practical aspects of open-source systems.

The project includes:

* A detailed report (submitted separately)
* Five shell scripts demonstrating Linux and scripting concepts

---

## Shell Scripts

### 1. system_identity_report.sh

This script displays basic system information such as:

* Linux distribution
* Kernel version
* Current user
* System uptime
* Date and time

It uses commands like uname, whoami, uptime, and date.

---

### 2. foss_package_inspector.sh

This script checks whether Python is installed on the system.

It:

* verifies installation using dpkg
* shows version and basic details
* prints a short note about Python

---

### 3. disk_permission_auditor.sh

This script analyzes important directories such as /etc, /home, /var/log, etc.

It displays:

* permissions
* owner and group
* size of directories

It also checks the Python binary path.

---

### 4. log_file_analyzer.sh

This script reads a log file and counts how many times a keyword appears.

* default keyword: error
* also prints last 5 matching lines

---

### 5. manifesto_generator.sh

This script takes user input and generates a simple text file containing a short open-source statement.

---

## How to Run

Open terminal in Linux or WSL.

Make scripts executable:
chmod +x *.sh

Run scripts:

./system_identity_report.sh
./foss_package_inspector.sh
./disk_permission_auditor.sh

For log analyzer:
./log_file_analyzer.sh /var/log/syslog error

Run manifesto generator:
./manifesto_generator.sh

---

## Requirements

* Linux environment or WSL
* Python installed

To install Python:
sudo apt update
sudo apt install python3

---

## Files in Repository

* system_identity_report.sh
* foss_package_inspector.sh
* disk_permission_auditor.sh
* log_file_analyzer.sh
* manifesto_generator.sh
* README.md

---

## What I Learned

* Basic Linux commands
* Shell scripting concepts
* File permissions and system structure
* Working with open-source tools
* Practical use of Python in Linux

---

## Conclusion

Python is a simple and powerful open-source language. This project helped in understanding how open-source software works in real systems and provided hands-on experience with Linux and scripting.

---
