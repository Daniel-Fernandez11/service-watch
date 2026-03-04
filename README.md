# ServiceWatch

ServiceWatch is a Bash script that monitors systemd services on a Linux system and reports if they are running.

The script verifies that a service exists, checks its current status, and logs an entry only when a service is not running. It supports checking multiple services in a single execution and can be run manually or scheduled using cron for continuous monitoring.

ServiceWatch is designed to be cron-safe, using absolute paths and a controlled execution environment.

# Purpose

In Linux systems, it is critical to ensure that essential services remain active.
ServiceWatch provides a simple and reliable way to monitor services automatically, detect failures, and keep a record of issues.

# Usage

./service-watch.sh service_name 

# Examples

./service-watch.sh ssh cron    ./service-watch.sh nginx docker

# Logs

When a service is detected as not running, an entry is written to:

~/service-watch.log

Each log entry includes a timestamp and the service name.

# Requirements

Bash shell, Linux system with systemd, cron (optional).

# Author

Jose Daniel Fernandez - GitHub: https://github.com/Daniel-Fernandez11
